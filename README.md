# ahmed-infra: Enterprise Linux Administration Lab on AWS

An enterprise-style Linux environment on AWS for a fictional company called
**ahmed**, built and run the way a Linux administrator would run a real one:
central identity, access control, a team VPN, internet policy, file services,
central logging, audit, CIS compliance, patching, backups and failure drills.
Six **RHEL 10** servers in a private VPC, built with **Terraform**, configured
with **Ansible**, with **FreeIPA** for identity, **WireGuard** (inside TLS with
**wstunnel**) for remote access, **NFS**, **Squid**, **rsyslog over TLS**,
**auditd** and **OpenSCAP**. Everything is code: the lab is destroyed after
every session and rebuilt from Git in about an hour.

---

## Table of Contents
1. [Overview](#overview)
2. [Quick Start](#quick-start)
3. [Architecture](#architecture)
4. [Prerequisites](#prerequisites)
5. [Terraform: Infrastructure](#terraform-infrastructure)
6. [Ansible: Configuration](#ansible-configuration)
7. [Secrets](#secrets)
8. [Identity: FreeIPA](#identity-freeipa)
9. [Remote Access: WireGuard VPN](#remote-access-wireguard-vpn)
10. [Internet Policy: Squid](#internet-policy-squid)
11. [File Services and Storage](#file-services-and-storage)
12. [Central Logs and Audit](#central-logs-and-audit)
13. [Hardening and Compliance](#hardening-and-compliance)
14. [Patching](#patching)
15. [Backups and Drills](#backups-and-drills)
16. [System Verification & End-to-End Testing](#system-verification--end-to-end-testing)
17. [Teardown](#teardown)
18. [Real-World Troubleshooting & Solutions](#real-world-troubleshooting--solutions)
19. [Repository Layout](#repository-layout)
20. [Documentation](#documentation)
21. [Status](#status)

---

## Overview

| Area | How |
|---|---|
| Infrastructure | Terraform in three layers with separate state: the state bucket, a persistent layer (Vault password, backup bucket) and the lab layer, destroyed every session. |
| Configuration | Ansible from a control node (`control01`) with the AWS dynamic inventory; `site.yml` configures every host in order. |
| Identity | FreeIPA on `idm01`: users, team groups, login rules (HBAC), sudo rules, SSH keys, DNS and certificates. Every host is enrolled. |
| Remote access | WireGuard VPN on `gw01`, carried inside TLS on TCP 443 by wstunnel. Each team's VPN range reaches only what its policy allows. |
| Network policy | Private subnets, default-deny security groups per role, every allowed flow declared in code; firewalld on `gw01` as a second layer. |
| Internet policy | Workstations have no direct internet. Squid on `util01`: HTTPS only, filtered by domain, one policy per team, enforced per user. |
| File services | NFSv4 home directories and team shares from `util01`, automount maps in FreeIPA, XFS user and team quotas, default ACLs. |
| Logs and audit | Every host sends its logs and audit records to `util01` over TLS, authenticated by its FreeIPA certificate. |
| Compliance | OpenSCAP CIS Level 1 on every host: **100%**, every rule not met a documented exception. |
| Patching | Monthly cycle in rings (canary first, identity server last) with health gates; urgent security-only cycle. |
| Backups and drills | `util01` data to a versioned S3 bucket; scripted restore and incident drills, measured against targets. |
| Verification | `scripts/test-lab.sh`: **160 checks**, including logging in as each user and proving what is refused. |

| Host | Subnet | Private IP | Type | Role |
|---|---|---|---|---|
| `gw01` | public | 10.0.0.10 | t3.small | VPN gateway (WireGuard + wstunnel); the only host with a public address |
| `control01` | infra | 10.0.1.10 | t3.small | Ansible control node; admin only |
| `idm01` | infra | 10.0.1.11 | c7i-flex.large | FreeIPA: LDAP, Kerberos, DNS, CA |
| `util01` | infra | 10.0.1.12 | t3.small | Squid, NFS homes and team shares, central logs and audit, backups |
| `ws-dev01` | workstation | 10.0.2.10 | t3.small | Dev team (and contractors) workstation |
| `ws-ops01` | workstation | 10.0.2.11 | t3.small | Ops and DBA workstation |

Where: `terraform/variables.tf` (`hosts`). Teams, access rules and the checklist
for adding a team: [docs/architecture/org-structure.md](docs/architecture/org-structure.md).

---

## Quick Start

These steps assume the state bucket and the persistent layer already exist
(see [Terraform](#terraform-infrastructure) for a fork).

1. **Configure the lab layer**
   ```bash
   cp terraform/terraform.tfvars.example terraform/terraform.tfvars   # gitignored; lab.sh requires it
   ```
   — [details](#terraform-infrastructure)

2. **Build, configure and test everything** (about an hour from nothing)
   ```bash
   eval "$(ssh-agent)"
   scripts/lab.sh up
   ```
   — [details](#ansible-configuration)

3. **Connect to the VPN**
   ```bash
   scripts/vpn-client.sh refresh   # writes /etc/wireguard/ahmed.conf; needs sudo
   scripts/vpn-client.sh connect
   ssh control01-vpn               # admin entry (break-glass: ssh control01)
   ```
   — [details](#remote-access-wireguard-vpn)

4. **Verify**
   ```bash
   scripts/lab.sh verify           # expect 160/160; --full adds an idempotency run
   ```
   — [details](#system-verification--end-to-end-testing)

---

## Architecture

![Infrastructure](docs/images/architecture.svg)

One VPC (10.0.0.0/16) in us-east-1a. Only `gw01` is public, and the only
internet-facing port is TCP 443 on it. Private hosts reach the internet
through a NAT gateway (HTTPS only); workstations reach it only through Squid.

**Three ways in, each with one purpose:**
- **Employees:** VPN through `gw01`, limited per team.
- **Admin (break-glass):** EC2 Instance Connect Endpoint to `control01`; needs AWS credentials, no SSH port is public.
- **Automation:** Ansible from `control01` over private IPs, as a local `ansible` account.

![Login flow](docs/images/login-flow.svg)

The network checks the **device** (WireGuard key, VPN address, team); FreeIPA
checks the **person** (SSH key, HBAC, sudo). Replies return through the AWS route
`10.8.0.0/16 → gw01`; there is no NAT on the VPN, so servers log each user's real
VPN address.

---

## Prerequisites

| Tool | Version |
|---|---|
| Terraform | `~> 1.11` (AWS provider `~> 6.0`) |
| AWS CLI v2 | for `aws ec2-instance-connect open-tunnel` (break-glass SSH) |
| OpenSSH | with `ssh-agent` (bootstrap key forwarding) |
| WireGuard tools | `wg`, `wg-quick` on the laptop |
| wstunnel | 11.1.0 on the laptop (same version as `gw01`) |

**Access needed:**
- AWS credentials allowed to create VPC, EC2, IAM, S3 and SSM resources in us-east-1.
- The bootstrap SSH key on the laptop (`LAB_SSH_KEY`, default `~/.ssh/ivolve.pem`); its public half is imported by Terraform (`ssh_public_key_path`).
- A WireGuard key pair for your laptop, with the public key listed in `ansible/inventory/group_vars/role_gateway/main.yml` ([runbook](docs/runbooks/vpn-client.md)).

Ansible itself runs only on `control01`, in a venv that `scripts/control01-setup.sh`
creates (`ansible-core` 2.18; collections pinned in `ansible/requirements.yml`).

---

## Terraform: Infrastructure

Terraform builds everything AWS knows about; Ansible configures everything
inside the OS ([D-003](Decisions.md)).

**Three layers, each with its own state** ([D-042](Decisions.md)):

| Layer | Path | Holds | Lifetime |
|---|---|---|---|
| bootstrap | `terraform/bootstrap/` | The S3 state bucket (versioned, TLS-only), adopted with `import` | Permanent, `prevent_destroy` |
| persistent | `terraform/persistent/` | Ansible Vault password in SSM; versioned S3 backup bucket | Permanent, `prevent_destroy` |
| lab | `terraform/` | VPC, subnets, NAT, security groups, hosts, disks, IAM, Instance Connect, VPN route | Destroyed every session |

`terraform destroy` on the lab cannot see the persistent resources, so a
teardown can never delete backups or secrets. State is in S3 with native
locking (`use_lockfile`).

**Modules** (`terraform/modules/`):
- **network** —> VPC, public and private subnets, NAT gateway, route tables, subnet CIDR reservations for fixed host IPs ([D-062](Decisions.md))
- **security-groups** —> one security group per role, default deny; rules from `flows` (SG to SG), `cidr_ingress` and `cidr_egress`
- **ec2-instance** —> an instance with an encrypted gp3 root disk, IMDSv2 required, extra encrypted volumes and their attachments

**Hosts as data:** every server is one entry in the `hosts` map in
`terraform/variables.tf` (role, subnet, IP, type, team, disks). Validations
reject unknown roles, duplicate IPs, an IP outside its subnet's reserved block,
a root disk under 10 GiB, and anything but exactly one control node.

**All network policy in one file:** `terraform/network-policy.tf` declares
every allowed flow.

**Forking:** the state bucket name `ahmed-statefile` is set in the three
`versions.tf` backends; `terraform/bootstrap/versions.tf` explains how to create
the bucket with local state first. The Vault files in Git are encrypted with this
project's password, so a fork must create its own (see [Secrets](#secrets)).

### Commands
```bash
terraform -chdir=terraform init
terraform -chdir=terraform plan
terraform -chdir=terraform test                          # mocked-provider tests (D-045)
terraform -chdir=terraform/modules/network test
terraform -chdir=terraform/modules/security-groups test
```
`scripts/lab.sh up` runs the lab layer's apply for you.

---

## Ansible: Configuration

Ansible runs only on `control01` ([D-028](Decisions.md)): changes are pushed to
Git from the laptop and pulled on `control01`.

- **Dynamic inventory** (`ansible/inventory/aws_ec2.yml`, [D-029](Decisions.md)): running instances tagged `Project=ahmed-infra`, named by their `Name` tag and grouped by tags (`role_gateway`, `role_util`, `team_ops`, ...).
- **Pinned runtime** ([D-030](Decisions.md)): `ansible/requirements.txt` and `ansible/requirements.yml`.
- **Automation account** ([D-027](Decisions.md)): `playbooks/bootstrap.yml` runs once, as `ec2-user` with the laptop key forwarded by `ssh-agent`, and creates a local `ansible` user (key-only, passwordless sudo) that trusts only `control01`'s own key. Local, not FreeIPA, so automation works before FreeIPA exists and when it is down.

**`playbooks/site.yml`, in order** (the order matters, see INC-004):
1. Patch `util01`, then its baseline and Squid, so workstations can install packages through it.
2. Patch every other host to the same level.
3. `base` on every host: chrony, SELinux enforcing, firewalld, SSH hardening, banners, pinned infrastructure names.
4. FreeIPA: server, clients, identity data (`playbooks/idm.yml`).
5. `util01` services: storage, log server, NFS server, team shares.
6. Every host: log forwarding over TLS, then audit rules.
7. Workstations: NFS client (autofs) and proxy client.
8. `gw01`: WireGuard, wstunnel, per-team firewall policy.
9. CIS hardening on every host.

**Data, not code:** day-to-day changes are made in `ansible/inventory/group_vars/`:

| What | File |
|---|---|
| Users, groups, HBAC, sudo | `role_idm/identity.yml` |
| VPN peers and team policy | `role_gateway/main.yml` |
| Web policy (domain lists) | `role_util/web_policy.yml` |
| Quotas and team shares | `role_util/storage.yml` |
| Compliance minimum scores | `all.yml` |

### Commands
```bash
scripts/lab.sh resume                    # rerun configuration and tests on existing hosts
# on control01, from ~/ahmed-infra/ansible:
ansible-playbook playbooks/site.yml
ansible-playbook playbooks/idm.yml       # identity only
```

---

## Secrets

- **Ansible Vault** files in Git, encrypted: `role_idm/vault.yml` (IPA passwords), `role_gateway/vault.yml` (`gw01`'s WireGuard private key), and the test keys in `ansible/tests/`.
- **The Vault password** is generated by Terraform in the persistent layer and written to SSM Parameter Store through a write-only argument, so it never appears in plan output or state. `control01` reads it at run time through its instance role (`ansible/scripts/vault-password.py`, [D-043](Decisions.md)).
- **FreeIPA clients** enroll with one-time passwords; the admin password never leaves `idm01` ([D-049](Decisions.md)).
- **Private keys never leave the machine that made them**: the laptop's bootstrap and WireGuard keys, and `control01`'s Ansible key.

---

## Identity: FreeIPA

FreeIPA on `idm01` is the single source of users, groups, login rules and sudo
rules ([D-006](Decisions.md), [D-046 to D-051](Decisions.md)). It is one LDAP
directory with Kerberos, DNS and a CA around it; every other host is enrolled
and asks it through SSSD.

| Component | Job here |
|---|---|
| 389 Directory Server (LDAP) | Users with fixed UIDs and SSH keys, groups, host groups, HBAC and sudo rules, automount maps |
| Kerberos KDC (realm `AHMED.INTERNAL`) | Host identity: each host's keytab authenticates SSSD, DNS updates and certificate requests |
| BIND DNS (`ahmed.internal`) | Host, reverse and SSHFP records; other names forwarded to the VPC resolver |
| Dogtag CA + certmonger | Host certificates for rsyslog TLS, renewed automatically |
| SSSD (every client) | Answers `id`, SSH keys, HBAC, sudo and automount for the OS; caches for outages |

**Choices:**
- No default `allow_all` rule: users log in only where an HBAC rule allows it.
- Fixed ID range and explicit UID/GID for every user and group ([D-060](Decisions.md)), so NFS ownership and backups survive an IPA rebuild.
- Rebuilt from code every session; nothing is changed by hand ([D-048](Decisions.md)).
- Infrastructure names pinned in `/etc/hosts` ([D-068](Decisions.md)), because IPA DNS is a single point of failure (DRILL-001).

Where: `ansible/playbooks/idm.yml`, `ansible/inventory/group_vars/role_idm/`.
Runbook: [docs/runbooks/freeipa.md](docs/runbooks/freeipa.md).

### Verify
```bash
# on idm01
ipactl status                                   # every service RUNNING
ipa hbactest --user=sara --host=ws-dev01.ahmed.internal --service=sshd   # expect: denied
# on any client
id sara
sudo -l -U sara
```

---

## Remote Access: WireGuard VPN

Employees reach the private network only through WireGuard on `gw01`
([D-023](Decisions.md), [D-024](Decisions.md)). Each laptop has its own key and
one fixed address in its team's range; routing is without NAT.

| VPN range | Team | May reach |
|---|---|---|
| 10.8.0.0/24 | admin | `control01`, both workstations, IPA web UI, SSH to `gw01` |
| 10.8.1.0/24 | dev | `ws-dev01` |
| 10.8.2.0/24 | ops | `ws-ops01`, `idm01`, `util01` |

**WireGuard inside TLS** ([D-040](Decisions.md)): WireGuard's UDP traffic was
dropped on the admin's network (INC-001), so wstunnel carries it inside TLS on
TCP 443. TLS is camouflage only; WireGuard provides the encryption and
authentication. UDP 51820 is closed to the internet.

**Team limits are enforced twice** ([D-052](Decisions.md)):
1. **firewalld on `gw01`:** the tunnel interface sits in a zone that drops by default; each team range gets its own zone (`vpn-dev`, `vpn-ops`, `vpn-admin`) and a forwarding policy listing exact host:port pairs, rejecting the rest.
2. **AWS security groups:** the same boundary at each host (for example, `workstation-ops` accepts SSH only from the ops and admin ranges).

WireGuard itself locks each key to its one address, so the source address
reliably identifies the team.

Where: peers and policy in `ansible/inventory/group_vars/role_gateway/main.yml`,
role `ansible/roles/wireguard_gateway/`, AWS side in `terraform/network-policy.tf`
and `terraform/vpn.tf`. Runbook: [docs/runbooks/vpn-client.md](docs/runbooks/vpn-client.md).

### Commands
```bash
scripts/vpn-client.sh connect | status | disconnect
# on gw01
sudo wg show wg0
sudo firewall-cmd --get-active-zones; sudo firewall-cmd --get-active-policies
```

---

## Internet Policy: Squid

Workstations have no direct internet ([D-057](Decisions.md)): their security
groups allow outbound traffic only to `idm01`, SSH from `control01`, and Squid
on `util01`. Squid allows HTTPS (`CONNECT` to 443) only, filters by domain, and
does not intercept TLS.

| Port | Policy | Teams | Allows |
|---|---|---|---|
| 3128 | standard | dev, ops, security | All HTTPS except social media and streaming |
| 3129 | allowlist | dba, contractors | Only package repositories, GitHub and documentation domains |

Per-user enforcement: a login script sets `https_proxy` to the user's team
port, and an nftables rule on each workstation rejects the standard port for
allow-list users by socket UID.

Where: `ansible/roles/web_proxy/`, `ansible/roles/proxy_client/`, lists in
`ansible/inventory/group_vars/role_util/web_policy.yml`.

---

## File Services and Storage

Workstations hold no user data ([D-061](Decisions.md)); homes and team shares
live on `util01` and are mounted over NFS at login.

| Logical volume | Size | Mount | Quota | Seen on workstations as |
|---|---|---|---|---|
| `lv_home` | 12 GB | `/export/home` | per user: 1 GB soft / 1.5 GB hard | `/users/<name>` |
| `lv_teams` | 8 GB | `/export/teams` | per team: 2 GB (contractors 1 GB, company 4 GB) | `/teams/<team>` |
| `lv_logs` | 6 GB | `/srv/logs` | none; a space guard keeps it under 85% | `util01` only |

- `vg_data` spans two EBS data disks (20 GB + 10 GB); volumes grow online with `lvextend --resizefs`.
- NFSv4 only, `root_squash`, exported to the two workstations only ([D-058](Decisions.md)); automount maps in FreeIPA.
- Team directories are setgid with default ACLs, so new files stay team-writable.

Where: `ansible/roles/util_storage/`, `nfs_server/`, `nfs_client/`, `team_shares/`;
data in `role_util/storage.yml`. Runbook: [docs/runbooks/storage.md](docs/runbooks/storage.md).

---

## Central Logs and Audit

- **rsyslog over TLS** ([D-059](Decisions.md)): every host sends to `util01` on TCP 6514 with its own certificate from the FreeIPA CA; `util01` accepts only IPA-certified senders. A disk queue holds messages while `util01` is down. Stored as `/srv/logs/<host>/<program>.log`, readable by the `security` group.
- **auditd** ([D-063](Decisions.md)): a small keyed rule set (identity files, sudoers, SSH, IPA client config, time, modules, and every command a real user runs as root), sent through the same TLS path. The security team searches it with `ausearch` and `aureport`; an hourly timer writes a per-host summary.

Where: `ansible/roles/log_forwarder/`, `log_server/`, `audit/`.

---

## Hardening and Compliance

Every host is scanned with OpenSCAP against **CIS Level 1** (`cis_server_l1`,
`cis_workstation_l1`) and scores **100%** ([D-064](Decisions.md)).

- Fixes live in this repo's roles (`hardening`, `base`, `audit`), never in generated remediation.
- Deliberate exceptions go in a tailoring file, each with its reason.
- Each role has a minimum score that only rises; a test fails if a host drops below it.

| Batch | Score |
|---|---|
| Baseline, no fixes | 70–74% |
| 1 | 92–93% |
| 2 (network, SSH) | 95.6–96.2% |
| 3 (PAM, sudo) | 97.9–98.5% |
| 4 (crypto policy, AIDE) | 100% |

Where: `ansible/roles/hardening/`, `ansible/roles/compliance/`, `ansible/playbooks/compliance.yml`.
Results on `util01`: `/srv/logs/reports/openscap/`.

### Commands
```bash
scripts/lab.sh compliance
```

---

## Patching

A monthly cycle in rings ([D-065](Decisions.md)): `ws-dev01` (canary), then the
other workstations and `util01`, then `gw01` and `idm01`, then `control01`. A
health gate after each ring (IPA, SSSD, `util01` services, VPN) stops the cycle
on failure. Every run is recorded; rollback is `dnf history undo` or the
previous kernel.

Where: `ansible/playbooks/patch-cycle.yml`, `patch-gate.yml`. Runbook:
[docs/runbooks/patching.md](docs/runbooks/patching.md).

### Commands
```bash
scripts/lab.sh patch              # full cycle, then the tests
scripts/lab.sh patch --security   # security errata only
```

---

## Backups and Drills

`util01` backs up homes, team shares and logs with `tar` to a versioned S3
bucket daily and before every `lab.sh down`; on rebuild, Ansible restores the
latest backup ([D-056](Decisions.md)).

| Drill | What it breaks | Result |
|---|---|---|
| [DRILL-001](docs/drills/DRILL-001-idm-outage.md) | Every FreeIPA service | Cached logins kept working; IPA DNS found to be a single point of failure, fixed by D-068 and rerun |
| [DRILL-002](docs/drills/DRILL-002-logs-disk-full.md) | `util01`'s log volume filled | Messages lost while full; mitigated by a space guard |
| [DRILL-003](docs/drills/DRILL-003-package-rollback.md) | Package downgrade on the canary | Pass |
| [DRILL-004](docs/drills/DRILL-004-restore.md) | One file, then all data, from S3 | Pass: single file 1 s (target 5 min), all data 2 s (target 15 min), RPO 649 s (target 24 h) |

### Commands
```bash
scripts/lab.sh drill restore            # also: idm-outage, logs-disk-full, package-rollback
```

---

## System Verification & End-to-End Testing

`scripts/test-lab.sh` runs from `control01` and logs in as real users. It
checks, in order: inventory and access, default-deny network policy, baseline,
patch level, the VPN gateway, `util01` storage and backups, time and FreeIPA,
logins and sudo per team, central logs, audit, crypto policy and AIDE, CIS
scores, the restore drill, NFS homes, quotas and team shares, web access per
user, and the per-team VPN policy through synthetic peers for each team
([D-055](Decisions.md)).

It proves what is refused as well as what is allowed: a dev user cannot log
into `ws-ops01`, a contractor cannot use the standard proxy, the dev VPN range
cannot reach `ws-ops01`, and every server offers SSH public keys and nothing else.

```bash
scripts/lab.sh verify          # last result: 160/160 (2026-11-03)
scripts/lab.sh verify --full   # adds a site.yml run that must change nothing
```

---

## Teardown

```bash
scripts/lab.sh down            # disconnects the VPN, backs up util01 to S3, destroys the lab layer
scripts/lab.sh status          # confirm nothing is left running
```

While the lab runs, it costs money for the six instances, the NAT gateway, the
Elastic IP and the EBS volumes. After `down`, only the persistent and bootstrap
layers remain (S3 buckets and one SSM parameter). If a build is interrupted,
let the apply finish before destroying; an interrupted apply once left an
orphaned Instance Connect Endpoint that blocked the destroy.

---

## Real-World Troubleshooting & Solutions

**1. VPN handshake never completed** ([INC-001](docs/incident-reports/INC-001-vpn-handshake-dropped.md))
- **Symptom:** tunnel up, ping to `control01` failing, 0 B received on the laptop.
- **Diagnosis:** captures on both ends showed `gw01` received and answered every handshake, but no reply arrived; plain UDP on the same port and path made the round trip.
- **Fix:** WireGuard inside TLS on TCP 443 with wstunnel ([D-040](Decisions.md)).

**2. SSH offered password logins on every host** ([INC-007](docs/incident-reports/INC-007-ssh-keyboard-interactive-enabled.md))
- **Symptom:** `sshd -T` showed `kbdinteractiveauthentication yes` although the hardening drop-in set `no`.
- **Diagnosis:** sshd keeps the **first** value it reads; IPA's drop-in was read before ours.
- **Fix:** the drop-in is now `01-ahmed-hardening.conf`; a test checks which methods each server actually offers.

**3. Fresh build hung on the workstations' first dnf task** ([INC-004](docs/incident-reports/INC-004-fresh-build-workstation-dnf-hang.md))
- **Symptom:** `lab.sh up` stopped making progress in `patch.yml` on `ws-dev01`.
- **Diagnosis:** workstations reach the web only through Squid, and Squid did not exist yet.
- **Fix:** `site.yml` builds `util01` and Squid first, and gives workstations their dnf proxy before patching.

**4. `InvalidIPAddress.InUse` for control01** ([INC-006](docs/incident-reports/INC-006-control01-ip-taken-by-eice.md))
- **Symptom:** `terraform apply` failed creating `control01`.
- **Diagnosis:** the Instance Connect Endpoint, created earlier in the same apply, was given 10.0.1.10 by AWS.
- **Fix:** an explicit subnet CIDR reservation for fixed host IPs ([D-062](Decisions.md)).

**5. firewalld "not running" on a fresh host** ([INC-003](docs/incident-reports/INC-003-firewalld-not-ready.md))
- **Symptom:** the base role failed one task after starting firewalld.
- **Diagnosis:** a `Type=dbus` service is marked started before it has loaded its configuration.
- **Fix:** the base role waits for `firewall-cmd --state` before configuring it.

**6. Long Ansible run froze through the Instance Connect tunnel** ([INC-002](docs/incident-reports/INC-002-site-run-froze.md))
- **Symptom:** no output for over 30 minutes; a rerun succeeded.
- **Diagnosis:** cause not proven; a stalled long-lived tunnel session is the strongest candidate.
- **Fix:** long runs start detached on `control01` and are polled (`run_on_control01` in `scripts/lib/configure.sh`).

**7. Leaked IAM key used for Amazon Bedrock** ([INC-005](docs/incident-reports/INC-005-leaked-iam-key-bedrock.md))
- **Symptom:** an AWS Marketplace email about a model agreement nobody accepted.
- **Diagnosis:** CloudTrail showed another IAM user's long-term admin key used from an unknown machine.
- **Fix:** key blocked, extra users removed, one IAM user with MFA and a rotated key.

**Smaller lessons:**

| Problem | Cause | Fix in code |
|---|---|---|
| IPA roles silently skipped | The AWS inventory defines a `state` host variable | Pass `state: present` to the roles |
| Client enrollment failed with an empty `ca.crt` | Server given by short name; IPA's web server redirected it | Full hostnames; remove an empty `ca.crt` before retrying |
| `sudo -l` showed no rules | SSSD cached an empty rule set | Reset the SSSD cache when the identity data changes |
| Restored files had the wrong owners | IPA reinstall changed numeric IDs | Backups by name; fixed IDs (D-060) |
| Backup failed on NFS files | `.nfsXXXX` silly-rename files locked | Exclude `.nfs*` |
| Re-enrolling a replaced host failed | IPA refuses an OTP for an enrolled host | Release the old entry first |
| CIS rules failed although the effective setting was right | The scanner reads every config file as text | Make every file agree |

---

## Repository Layout

| Path | Contents |
|---|---|
| `terraform/` | The lab layer: `network-policy.tf` (all security groups), `variables.tf` (`hosts`), `hosts.tf`, `iam.tf`, `access.tf`, `vpn.tf`, `tests/` |
| `terraform/modules/` | `network`, `security-groups`, `ec2-instance` |
| `terraform/persistent/` | Vault password in SSM, S3 backup bucket |
| `terraform/bootstrap/` | The S3 state bucket |
| `ansible/playbooks/` | `site.yml`, `bootstrap.yml`, `idm.yml`, `compliance.yml`, `patch-cycle.yml`, `drills/` |
| `ansible/roles/` | One role per concern (base, hardening, audit, FreeIPA, storage, NFS, proxy, logs, VPN, compliance) |
| `ansible/inventory/` | Dynamic inventory and the data in `group_vars/` |
| `scripts/` | `lab.sh` and `lib/`, `test-lab.sh`, `vpn-client.sh`, `control01-setup.sh` |
| `docs/` | Architecture, runbooks, incident reports, drills, images, the guide |
| `Decisions.md` | D-001 to D-069 |

---

## Documentation

- [Decisions.md](Decisions.md): every design choice (D-001 to D-069), with the alternatives considered and why.
- [docs/guide/ahmed-infra-guide.pdf](docs/guide/ahmed-infra-guide.pdf): the complete guide (52 pages): tools, architecture, every file, role and decision, operations, interview preparation. Source in `docs/guide/src/`, rebuilt with `python3 docs/guide/build.py`.
- [docs/architecture/](docs/architecture/): org structure and access policy; FreeIPA options.
- [docs/runbooks/](docs/runbooks/): VPN client, FreeIPA, storage, patching.
- [docs/incident-reports/](docs/incident-reports/): INC-001 to INC-007.
- [docs/drills/](docs/drills/): DRILL-001 to DRILL-004.

---

## Status

As of 2026-11-03:
- **Done:** network and access, Ansible Vault, FreeIPA, per-team VPN policy, `util01` services (proxy, NFS, logs, backups), storage quotas and team shares, audit, CIS Level 1 at 100%, patching in rings, restore and incident drills. Last `lab.sh verify`: 160/160.
- **Next:** an application tier (`app01`, 10.0.3.10), which also activates the dev and DBA sudo rules.
- **Known limitations:** a single FreeIPA server (no replica); NFS `sec=sys` trusts the workstation's user IDs; VPN laptops do not use IPA DNS; no alerting yet.
