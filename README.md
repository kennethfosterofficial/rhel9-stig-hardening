# RHEL 9 DISA STIG Hardening — Home Lab

Hardening a Red Hat Enterprise Linux 9.8 server to the **DISA RHEL 9 STIG (V2R10)** by hand, finding by finding, while keeping its live services (DNS, VPN, containers) running.

**Result: 43% → 97% compliance** (STIG Viewer), with every remaining finding documented and given a remediation plan.

| | Start (Nov 4, 2026) | Finish (Dec 4, 2026) |
|---|---|---|
| STIG Viewer score | 43.4% | **97%** |
| Not a Finding / Open / N/A / Not Reviewed | — | 427 / 12 / 6 / 0 |

<img src="stig-viewer-chart.svg" alt="STIG Viewer final results: 427 Not a Finding, 12 Open, 6 Not Applicable" width="300">

See [Remaining open findings](#remaining-open-findings) for the 12 that are still open and why.

---

## Environment

- **Host:** Dell PowerEdge R630 running VMware ESXi 8.0
- **Target:** RHEL 9.8 VM with GNOME. It runs these live services:
  - Pi-hole and Unbound (recursive DNS with DNSSEC), as rootless Podman containers under systemd Quadlets
  - nginx, also as rootless Podman containers
  - WireGuard VPN
- **Log server:** RHEL 10 VM receiving syslog over TLS
- **Tools:** OpenSCAP (`oscap`, SCAP Security Guide, custom tailoring), DISA STIG Viewer 3, Nessus Essentials, Git

## Approach

1. **Baseline scan** with OpenSCAP (`stig_gui` profile) and import into STIG Viewer.
2. **CAT I first**, then CAT II batches grouped by subsystem, then CAT III.
3. For each finding:
   - read DISA's Check and Fix Text
   - apply the fix
   - verify with DISA's own check command
   - rescan
   - log it in `log.md`
4. **Risky changes** (account lockout, confined sudo, firewall drop zone) were done with a VM snapshot and a tested root break-glass login.
5. **Where OpenSCAP and DISA disagree,** DISA's Check Text decides, and the conflict is documented.
6. **Final pass:** every Not Reviewed and manual finding verified by hand, with a comment.

## What was implemented

| Area | Highlights |
|---|---|
| **Boot / kernel** | GRUB password with a non-default superuser; kernel args (`audit=1`, `audit_backlog_limit=8192`, `pti=on`, `vsyscall=none`, `page_poison=1`, `init_on_free=1`); 28 sysctl settings; unneeded kernel modules blocked; Ctrl-Alt-Del disabled |
| **Authentication** | Custom authselect profile (`custom/stig`); faillock (3 attempts, admin unlock, root included); pwquality (15+ characters, 4 character classes); SHA-512 hashing with 100,000 rounds; password aging; null passwords disabled |
| **Privilege** | `su` restricted to wheel; sudo re-authentication every time; **confined sudo**: admin mapped to SELinux `staff_u`, so sudo switches to `sysadm_r` / `sysadm_t` |
| **Audit** | ~80 audit rules (privileged commands, permission changes, deletions, module loads, identity files, cron); `--loginuid-immutable`; **immutable rules (`-e 2`)**; auditd disk-space actions |
| **Logging** | **Off-host logging over mutual TLS**: rsyslog forwards to a RHEL 10 receiver on 6514/tcp; private CA built with openssl; x509 name-based peer authentication; disk-assisted queue |
| **Network** | firewalld **drop zone** (deny-all, allow-by-exception) with source-restricted rich rules; ICMP timestamp blocked; SSH hardened (17 settings, DoD banner) |
| **Storage** | Live migration of `/tmp`, `/var/tmp`, `/var/log`, `/var/log/audit` to dedicated LVM volumes on a new disk, mounted `nodev,nosuid,noexec`; `/dev/shm`, `/boot`, `/home` mount options |
| **Crypto** | System crypto policy `FIPS:NO-SHA1`; SSH ciphers and MACs via policy; DoD Root CA 3 installed as the SSSD trust anchor (hashes verified) |
| **Integrity** | AIDE with SHA-512, ACLs and xattrs, audit tools watched, daily check mailed to the admin |
| **Services** | fapolicyd and USBGuard installed; chrony locked to a NIST server, no serve/command ports; core dumps disabled; kdump and debug-shell masked; security patches applied |
| **Desktop** | GNOME screen lock, blank screensaver, login banner, no user list, settings locked with dconf |

## Remaining open findings

| Finding | Why it's open | Plan |
|---|---|---|
| FIPS mode | Can only be enabled at install | Kickstart rebuild with `fips=1` |
| Crypto back-ends not symlinks | Side effect of the subpolicy without FIPS mode | Fixed by FIPS at install |
| Disk encryption (LUKS) | Install-time only | Kickstart rebuild |
| Separate `/var` | Not practical to move live | Kickstart partition layout |
| SSSD certmap / OCSP / smart card (3) | No PKI or CAC domain in the lab | IdM (FreeIPA) build |
| fapolicyd enforcing | Enforcing blocks rootless container runtimes; left permissive | Tested allow-list on rebuild |
| `noexec` on `/home` | Rootless Podman storage lives under `/home` | Move container storage on rebuild |
| tuned installed | On RHEL 9.8, GNOME depends on tuned-ppd; removing it removes the desktop | Headless rebuild |
| Files without a valid owner / group (2) | Rootless Podman subordinate UIDs/GIDs, by design | Documented exception |

Documented exceptions marked **Not a Finding** only where DISA's Check Text allows documentation:
- user namespaces (rootless Podman)
- audit failure action `-f 1` (availability: this host serves DNS and VPN)
- the GUI as an operational requirement

## Lessons learned

- **OpenSCAP is not the STIG.** Dozens of OpenSCAP "failures" passed DISA's own Check Text commands, and some findings OpenSCAP skipped or marked N/A still applied under DISA. Every result was verified against the Check Text.
- **STIG Viewer imports reset manual work.** Statuses for manual and conflicting findings were set once, after the final import.
- **`sed -i` on authselect-managed PAM files breaks authselect.** It replaces the symlinks with regular files. The fix was a custom authselect profile.
- **Order matters for confined sudo.** Map the user to `staff_u` *before* adding the `sysadm_r` sudo rule, or sudo breaks immediately. Also confirm root has a working password first: it was locked, so the break-glass plan didn't actually work until that was fixed.
- **Package removals can cascade.** Removing `tuned` uninstalled GNOME (recovered with `dnf history undo`). Run removals over SSH and read the dependency list first.
- **SELinux labels follow files.** Certificates moved from a home folder kept `user_home_t` until `restorecon`; a new path needs `semanage fcontext` first.

## Repository layout

```
README.md                     this summary
log.md                        dated change log: what, why, fix, verification for each finding or batch
rhel9-homelab-checklist.cklb  final STIG Viewer checklist (sanitized; opens in STIG Viewer 3)
stig-viewer-chart.svg         final results chart
```

## Next

- Kickstart + Ansible rebuild to close the install-time findings (FIPS, LUKS, partitions)
- RHEL 10 STIG, automated with Ansible
- Windows 10 / Server 2022 STIGs
