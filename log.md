# RHEL 9.8 STIG Hardening Log

Baseline (11/4/2026): 43.4% — 163 pass, 277 fail

CAT I: 13 | CAT II: 240 | CAT III: 20

Profile: stig_gui

## V-258031 / V-258032 – Disable Ctrl-Alt-Del in GNOME3 (CAT I)

Date: 11/4/2026

Why: By default, pressing Ctrl-Alt-Del in GNOME reboots the system. An accidental or unauthorized press could take the system down.

Fix:

- Created /etc/dconf/db/local.d/00-security-settings with:

  [org/gnome/settings-daemon/plugins/media-keys]

  logout=['']

- Created /etc/dconf/db/local.d/locks/00-security-settings-lock with:

  /org/gnome/settings-daemon/plugins/media-keys/logout

- Ran: sudo dconf update

Verify: cat shows both files are correct; gsettings get org.gnome.settings-daemon.plugins.media-keys logout returns ['']

Notes: dconf = GNOME settings database. local.d holds editable files, locks/ prevents users from changing them, dconf update compiles the changes.

## Rescan – 11/4/2026 13:52

Score: 43.56% (was 43.4%) — 164 pass, 276 fail

CAT I: 12 (was 13)

## V-258230 – FIPS mode (CAT I) – OPEN / EXCEPTION

Why open: FIPS can only be enabled at install time. Not fixable on this system.

Evidence: cat /proc/sys/crypto/fips_enabled returned 0

Plan: Reinstall with fips=1 in a future rebuild.

## V-258134 – Install AIDE and Initialize Database (CAT II)

Date: 11/4/2026

Why: AIDE detects unauthorized changes to system files. It needs a known-good baseline to compare against.

Fix:

- sudo dnf install aide

- sudo aide --init (builds snapshot: /var/lib/aide/aide.db.new.gz)

- sudo cp /var/lib/aide/aide.db.new.gz /var/lib/aide/aide.db.gz (sets it as baseline)

Verify:

- sudo dnf list installed aide → aide 0.19.2-5.el9_8.1 installed

- sudo find / -name aide.conf → /etc/aide.conf

- sudo aide --check → 143,551 entries, 2 changed

Notes:

- The 2 changes were /etc/cups/subscriptions.conf and its .O backup: CUPS (printing service) rotating its own file. Benign.

- OpenSCAP splits this into 2 rules (Install AIDE, Build and Test AIDE Database). DISA covers both under V-258134.

- DISA Check Text mentions ACLs in its first line, but its steps only check install and config location. ACL checking is a separate rule.

## V-257785 – Disable Ctrl-Alt-Del Reboot Activation (CAT I)

Date: 11/5/2026

Why: systemd reboots the system when Ctrl-Alt-Del is pressed at the console. An accidental or unauthorized press could take the system down.

Fix:

- DISA fix (sudo systemctl mask ctrl-alt-del.target) failed: /etc/systemd/system/ctrl-alt-del.target already existed as a symlink to reboot.target, and systemctl won't overwrite existing files in /etc/systemd/system/.

- Used the alternate method from the rule Description:

  sudo ln -sf /dev/null /etc/systemd/system/ctrl-alt-del.target

  sudo systemctl daemon-reload

Verify: sudo systemctl status ctrl-alt-del.target → Loaded: masked, Active: inactive (dead)

Notes: Masking = pointing the unit at /dev/null so it does nothing. /etc/systemd/system/ is the admin override area and takes priority over /usr/lib/systemd/system/ (vendor defaults).

## V-257784 – The systemd Ctrl-Alt-Delete burst key sequence in RHEL 9 must be disabled. (CAT 1)

Date:11/5/2026

Why: Even with ctrl-alt-del.target masked, pressing Ctrl-Alt-Delete more than 7 times within 2 seconds triggers systemd's burst action, which defaults to a forced reboot. An accidental or unauthorized key mash could take the system down.

Fix:

- Created drop-in file /etc/systemd/system.conf.d/55-CtrlAltDel-BurstAction.conf containing:

  [Manager]

  CtrlAltDelBurstAction=none

- Ran: sudo systemctl daemon-reload

Verify: sudo grep -iR CtrlAltDelBurstAction /etc/systemd/system* → shows CtrlAltDelBurstAction=none in the drop-in file

Notes:

- Drop-in files in system.conf.d/ override the main system.conf without editing it, and survive package updates.

- The editor opened was vim, not nano. Saved with Esc → :wq → Enter.

## Rescan – 11/5/2026 11:54

Score: 43.83% (was 43.56%) — CAT I: 9 (was 12)

## Tailoring – V-258230 (FIPS)

Excluded the FIPS rule from OpenSCAP scans using a tailoring file (tailoring.xml, profile stig_gui_lab), since it can't pass without a reinstall. Still tracked as Open in STIG Viewer. Scans now run via scan.sh.

Note: STIG Viewer imports reset V-258230 to Not Reviewed. Recheck it after each import.

## V-258018 – Disable GDM Automatic Login (CAT I)

Date: 11/5/2026

Why: Automatic login skips authentication at the console, so anyone with physical access gets a logged-in session.

Fix: In /etc/gdm/custom.conf under [daemon], removed the # from AutomaticLoginEnable=false (vim: x to delete, :wq to save).

Verify: sudo grep -i automaticlogin /etc/gdm/custom.conf → AutomaticLoginEnable=false

## V-258241 – System crypto policy: FIPS hashes, no SHA1 (CAT I)

Date: 11/5/2026

Why: Weak algorithms like SHA1 undermine encryption and signatures system-wide.

Fix:

- sudo update-crypto-policies --set FIPS → hash line fixed, but hash@rpm still allowed SHA1

- STIG.pmod (expected by OpenSCAP) not available; crypto-policies already latest

- Applied Red Hat's NO-SHA1 module: sudo update-crypto-policies --set FIPS:NO-SHA1, then reboot

Verify: --show → FIPS:NO-SHA1; CURRENT.pol grep shows no SHA1; dnf check-update works; SSH from PC works

Notes: This is the crypto POLICY (allowed algorithms), not kernel FIPS mode (V-258230, still an exception). OpenSCAP may still flag "Implement STIG Sub Crypto Policy" since it expects FIPS:STIG.

## V-257879 – Local disk partitions must be encrypted (CAT I) – OPEN / EXCEPTION

Date: 11/5/2026

Why open: Disk encryption (LUKS) is configured at install time. Not practical to retrofit without wiping the disk.

Evidence: sudo lsblk --tree → no "crypt" layer between sda3 and the LVM volumes (rhel-root, rhel-swap, rhel-home)

Plan: Enable LUKS encryption during the planned rebuild.

## V-258029 / V-258030 – Disable GNOME login screen restart/shutdown buttons (CAT I)

Date: 11/5/2026

Why: Anyone at the console could restart or shut down the system from the login screen without logging in.

Fix:

- Created /etc/dconf/db/distro.d/00-security-settings: [org/gnome/login-screen] disable-restart-buttons=true

- Created /etc/dconf/db/distro.d/locks/00-security-settings-lock: /org/gnome/login-screen/disable-restart-buttons

- sudo dconf update

Verify: gsettings get → true; gsettings writable → false (locked)

Notes:

- Created the lock before the setting at first, which locked the key at its default (false) and blocked gsettings set. Adding the settings file fixed it. The setting and the lock must go together.

- DISA's Fix Text uses gsettings set (per-user only). System-level dconf files make it apply to everyone and the login screen.

## V-257984 – SSH must not allow empty passwords (CAT I)

Date: 11/5/2026

Why: If an account has an empty password, SSH could let someone log in remotely with no password at all.

Fix:

- sudo vim /etc/ssh/sshd_config → set PermitEmptyPasswords no

- sudo sshd -t (config test, no errors)

- sudo systemctl restart sshd

Verify: DISA check (sshd -dd ... | xargs grep -iH permitemptypasswords) → /etc/ssh/sshd_config:PermitEmptyPasswords no

Notes:

- sshd uses the FIRST value it finds, and drop-ins in /etc/ssh/sshd_config.d/ load before the main file.

## V-257787 – GRUB boot loader password (CAT I)

Date: 11/5/2026

Why: Without it, anyone at the console can edit boot entries and bypass security (e.g. boot into single-user mode).

Fix: sudo grub2-setpassword

Verify: sudo grep -iw GRUB2_PASSWORD /boot/grub2/user.cfg → grub.pbkdf2.sha512 hash present

## V-257789 – GRUB superuser non-default name (CAT I)

Date: 11/5/2026

Why: The default superuser name "root" is easily guessable.

Fix: Changed "root" to a unique name in /etc/grub.d/01_users (superusers and password_pbkdf2 lines), then sudo grub2-mkconfig -o /boot/grub2/grub.cfg

Verify: sudo grep -iw password_pbkdf2 /boot/grub2/grub.cfg → password_pbkdf2 <placeholder> ${GRUB2_PASSWORD}

## V-258094 – Disable null passwords (CAT I)

Date: 11/5/2026

Why: "nullok" in PAM let accounts with empty passwords log in.

Fix: sudo authselect enable-feature without-nullok (removes nullok from /etc/pam.d/system-auth and password-auth)

Verify: sudo grep -i nullok /etc/pam.d/system-auth /etc/pam.d/password-auth → no output; SSH login still works

## V-257821 – GPG signature check for locally installed packages (CAT I)

Date: 11/5/2026

Why: Verifying a package's signature before installing it confirms it hasn't been tampered with and comes from a trusted source.

Fix: Added localpkg_gpgcheck=1 under [main] in /etc/dnf/dnf.conf

Verify: sudo grep localpkg_gpgcheck /etc/dnf/dnf.conf → localpkg_gpgcheck=1

## GRUB scanner conflict + superuser rename – 11/5/2026

OpenSCAP "Set Boot Loader Password in grub2" still failing after V-257787 / V-257789 fixes. OVAL showed 3 tests:

- Password in /boot/grub2/user.cfg → pass (this is what DISA V-257787 checks)

- Password hash inline in grub.cfg → fail. RHEL stores the hash in user.cfg and grub.cfg references ${GRUB2_PASSWORD}. Scanner vs. DISA conflict; DISA check passes. Left as-is.

- Superuser defined in grub.cfg → fail. OpenSCAP pattern only allows letters/underscores in the name; mine had numbers.

Fix: Renamed GRUB superuser to letters only in /etc/grub.d/01_users (both lines), then sudo grub2-mkconfig -o /boot/grub2/grub.cfg

## V-279936 – Audit cron executions (CAT II)

Date: 11/12/2026

Why: Cron runs jobs automatically with no one watching, a common place to hide persistence. These rules log every program cron launches as root or for a user.

Fix: Added 4 cron_exec rules (b32/b64) to /etc/audit/rules.d/audit.rules, then sudo augenrules --load

Verify: sudo auditctl -l | grep crond_t → 4 cron_exec rules

## Audit rules batch (CAT II)

Date: 11/12/2026

Why: Audit records of privileged commands, permission/ownership changes, deletions, failed file access and kernel module loads are needed to investigate an incident and identify who did it.

Fix: Added 56 rules from DISA Fix Text to /etc/audit/rules.d/audit.rules, then sudo augenrules --load. Checked all rule paths exist first (sudo grep -o 'path=[^ ]*' ... | xargs ls -l).

Verify: sudo auditctl -l | wc -l → 60 rules loaded. Scan: 236 pass / 203 fail (was 179 / 260).

Exception: postqueue/postdrop rules not added; Postfix not installed, files don't exist. Left Open.

## Audit file watches (CAT II)

Date: 11/12/2026

Why: Changes to account files, sudo config and login records can mean an attacker adding accounts, granting themselves sudo, or covering tracks.

Fix: Added 16 watch rules (b32/b64, perm=wa) for /etc/passwd, shadow, group, gshadow, security/opasswd, sudoers, sudoers.d and /var/log/lastlog to /etc/audit/rules.d/audit.rules; sudo augenrules --load

Verify: sudo auditctl -l | wc -l → 76

Exception: faillock (V-258224) left Open; /var/log/faillock doesn't exist until the PAM faillock settings are applied.

## CAT I SSH and crypto checks (verified)

Date: 11/13/2026

Verified, no change needed: SSH client and server MACs and ciphers (set by crypto policy FIPS:NO-SHA1); no user SSH private keys on the system.

Exception: V-258236 (crypto policy not overridden) Open. update-crypto-policies --check passes, but the FIPS:NO-SHA1 subpolicy generates back-end files instead of symlinks to /usr/share/crypto-policies/FIPS/. Resolve on rebuild with FIPS mode at install.

## SSH server settings (CAT II)

Date: 11/13/2026

Why: Harden the SSH server: no root login, no host-based or Kerberos/GSSAPI auth, no X11 forwarding, drop dead sessions after 10 minutes, rekey regularly, verbose logging, DoD login banner.

Fix: Created /etc/ssh/sshd_config.d/00-stig.conf with 17 settings (loads before 50-redhat.conf, so its values win). Commented out GSSAPIAuthentication yes in 50-redhat.conf (conflicting value; recheck after openssh updates). Changed host private keys from 0640 to 0600. Put DoD banner text in /etc/issue. Tested with sshd -t, restarted sshd, tested a new login.

Verify: sudo sshd -T showed all 17 values; stat -c "%a %n" /etc/ssh/*_key → 600; banner shows on SSH login.

Deferred: firewall deny-all (drop zone, V-257937) needs its own session; it changes DNS, VPN, SSH and Cockpit access.

## Kernel settings (sysctl) (CAT II)

Date: 11/17/2026

Why: Harden kernel network and memory behavior: ignore ICMP redirects and source routing, log martian packets, reverse path filtering, SYN cookies, no IPv6 router advertisements or forwarding, and restrict ptrace, BPF, kexec, perf, dmesg and core dumps.

Fix: Created /etc/sysctl.d/99-stig.conf with 28 settings (loads last, so it overrides Red Hat defaults in /usr/lib/sysctl.d for ptrace_scope, core_pattern and rp_filter). Loaded with sudo sysctl --system.

Verify: grep -v '^\s*$' /etc/sysctl.d/99-stig.conf | cut -d= -f1 | xargs sudo sysctl → all values match. DNS (dig), containers (podman ps) and forwarding check OK. Scan: 288 pass / 151 fail (was 260 / 179).

Decisions: IPv4 forwarding set to 0. WireGuard only reaches the server itself (AllowedIPs 10.8.0.0/24, 192.168.1.108/32), so it isn't needed. User namespaces left enabled (V-257816), required by rootless Podman; documented as an operational requirement.

Note: accept_ra = 0 means the server no longer picks up IPv6 addresses from the router; it's effectively IPv4-only.

## Password quality (CAT II)

Date: 11/18/2026

Why: Enforce strong passwords: 15+ characters, all 4 character types, no long repeats, no dictionary words, root included.

Fix: Added 12 settings to /etc/security/pwquality.conf (minlen, dcredit, ucredit, lcredit, ocredit, minclass, difok, maxrepeat, maxclassrepeat, dictcheck, enforce_for_root, retry). Applies on next password change.

Verify: grep -v '^\s*#' /etc/security/pwquality.conf showed all 12; pwscore rejected a weak test password. Scan: 301 pass / 138 fail (was 288 / 151).

Deferred: account lockout (faillock) gets its own session; unlock_time = 0 can lock out the only admin.

## GNOME settings (CAT II)

Date: 11/18/2026

Why: Lock the screen after 10 minutes idle, blank lock screen, DoD banner and no user list on the login screen, lock on smart card removal, no automount or autorun of removable media.

Fix: Added settings to /etc/dconf/db/local.d/00-security-settings (screensaver, session idle, smart card, media handling) and created /etc/dconf/db/local.d/01-banner-message (login screen banner, user list). Added locks to /etc/dconf/db/local.d/locks/00-security-settings-lock. Ran sudo dconf update.

Verify: gsettings get showed every value; gsettings writable showed locks in place. Scan: 308 pass / 131 fail (was 301 / 138).

Scanner conflict: blank screensaver, lock delay, user list, banner enable and banner text pass DISA's gsettings checks but still fail in OpenSCAP. Marked Not a Finding on DISA's check.

## auditd data retention (CAT II)

Date: 11/19/2026

Why: Make auditd warn before the audit log disk fills and act on disk errors, flush records regularly, and tag records with the hostname.

Fix: In /etc/audit/auditd.conf set space_left = 25%, space_left_action = email, admin_space_left = 5%, admin_space_left_action = single, disk_full_action = SYSLOG, disk_error_action = SYSLOG, freq = 100, name_format = hostname. Restarted with sudo service auditd restart. Changed /etc/audit/audit.rules and auditd.conf to 0600.

Verify: grep showed all 8 values; systemctl status auditd active (running); stat showed 600.

Decisions: SYSLOG instead of HALT for disk_full/disk_error (availability: server runs DNS and VPN). Audit logs share the root partition (30G free); dedicated partition planned for rebuild. space_left_action = email won't send until Postfix is installed.

## Kernel modules (CAT II)

Date: 11/19/2026

Why: Block kernel modules the server doesn't need (ATM, CAN, FireWire, SCTP, TIPC, Bluetooth, cramfs, USB storage), so they can't be loaded and used as an attack path.

Fix: Created /etc/modprobe.d/stig-modules.conf with "install <module> /bin/false" and "blacklist <module>" for all 8 (first named bluetooth.conf, renamed with mv). No reload needed; applies when a module tries to load.

Verify: grep -r <module> /etc/modprobe.d/ showed both lines for each; lsmod showed none loaded.

## Incident: tuned removal broke GNOME (11/20/2026)

What happened: dnf remove tuned also removed tuned-ppd and 50+ GNOME packages (gdm, gnome-shell, mutter) because GNOME depends on tuned-ppd on RHEL 9.8. Ran from the desktop terminal, so the removal killed itself mid-transaction. Happened twice (transactions 21 and 23).

Diagnosis: SSH still worked. dnf history info showed what was removed; journalctl -u gdm showed gdm failing on a missing library (libaccountsservice.so.0).

Fix: dnf history undo 21 and 23 reinstalled all packages; dnf check clean; systemctl enable gdm and set-default graphical.target; reboot.

Result: tuned kept as a documented exception (GUI is an operational requirement). Lesson: run package removals over SSH, read the dependency list before confirming, snapshot first.

## Packages, USBGuard, fapolicyd, security updates (CAT II)

Date: 11/20/2026

Why: Install required packages (mail for audit alerts, smart card support, audit plugins, crypto tools, USB control, application allow-listing), remove unneeded ones, disable non-Red Hat repos, apply security patches.

Fix: Installed postfix, s-nail, audispd-plugins, opensc, pcsc-lite, openssl-pkcs11, libreswan, rng-tools, nss-tools, gnutls-utils, usbguard, fapolicyd. Removed iprutils (previewed with --assumeno). USBGuard: generated policy from connected devices, enabled. fapolicyd: enabled in permissive mode (logs only). Disabled EPEL repos. Applied security updates with dnf update --security (146 upgraded, 6 installed, kernel 5.14.0-741.24.1); rebooted.

Verify: dnf list --installed / rpm -q for each package; usbguard list-devices all allow; dnf repolist shows only RHEL repos; rpm -Va hash check clean; podman ps and dig OK after reboot.

Verified, no change: cron logging, libuser crypt_style = sha512, firewalld installed, nfs-utils not installed, audit storage 30G free.

Decisions: tuned kept (GNOME depends on tuned-ppd; see incident). GUI kept (operational requirement). fail2ban from EPEL kept, EPEL disabled, updated manually. fapolicyd permissive until logs are reviewed.

## Chrony (CAT II)

Date: 11/23/2026

Why: Keep the clock synced to a trusted source so logs and authentication line up, and stop chrony from serving time or accepting remote commands.

Fix: In /etc/chrony.conf commented out "pool 2.rhel.pool.ntp.org iburst", added "server time.nist.gov iburst maxpoll 16", "port 0" and "cmdport 0". Restarted chronyd.

Verify: sudo chronyc sources shows only time-d-wwv.nist.gov, synced (^*). Scan: 4 of 5 chrony rules pass.

Open: chrony-wait Unix socket (low, scanner only).

## AIDE configuration (CAT II)

Date: 11/23/2026

Why: Make AIDE fingerprint files with SHA-512, include ACLs and extended attributes, watch the audit tools, and run daily with an emailed report.

Fix: In /etc/aide.conf added sha512, acl and xattrs to every rule group (NORMAL, EVERYTHING, CONTENT, DIR, PERMS, LOG, DATAONLY; DATAONLY sha256 changed to sha512). Added 6 audit tool lines (auditctl, auditd, ausearch, aureport, autrace, augenrules). Created /etc/cron.daily/aide (mode 0700): aide --check piped to mail for root. Enabled postfix.

Verify: grep sha512 / acl / xattrs / /usr/sbin/au in /etc/aide.conf; cat /etc/cron.daily/aide. Scan: audit tools, ACLs, xattrs pass.

Scanner conflicts: notification and FIPS hash rules still fail in OpenSCAP; DISA checks pass. Set at final import.

Note: sudo fails intermittently in the GNOME terminal (the 7 key drops); sudo work done over SSH.

## 2026-11-26 — CAT II: Leftovers + login.defs

### Leftovers batch
- kdump: disabled and masked (`kexec_load_disabled = 1` prevents it from working)
- debug-shell.service: masked
- Postfix: `smtpd_client_restrictions = permit_mynetworks,reject` (no open relay)
- `/etc/aliases`: `root: kfoster`, rebuilt with `newaliases`, verified with `postmap -q root`
- USBGuard: `AuditBackend=LinuxAudit` in `usbguard-daemon.conf`, service restarted
- cramfs: `install cramfs /bin/false` + `blacklist cramfs` in `/etc/modprobe.d/blacklist.conf`
- Audit: added postdrop privileged-command rule, `augenrules --load`, `audit.rules` back to 600
- Scan 2026-11-26_0936: 357 pass / 85 fail (74.16%)

### login.defs batch
- `PASS_MIN_DAYS 1`
- `PASS_MAX_DAYS 180`
- `UMASK 077`
- Scan 2026-11-26_1003: 359 pass / 83 fail (74.21%)

### Open items
- `FAIL_DELAY` still 3; needs 4
- `PASS_MAX_DAYS`: scanner expects 60; confirm against V2R10 Check Text
- Root mail forwarding: scanner fails, DISA `postmap -q` check passes
- AIDE notification + FIPS: still failing
- Existing-account aging (`chage`) not done

## 2026-11-27 — CAT II: Shell profile + account settings

### Shell profile
- `/etc/profile`: umask 002/022 → 077 (V-258075)
- `/etc/csh.cshrc`: umask 022 → 077 (V-258073; OpenSCAP marks N/A, DISA grep applies)
- `/etc/bashrc`: umask 022 → 077 (V-258072)
- `/etc/login.defs`: UMASK 077 verified (V-258074)

### Account settings
- Temporary accounts: none exist; only interactive account is kfoster (V-258047)
- `useradd -D -f 35`: INACTIVE=35 in `/etc/default/useradd` (V-258049)
- `systemd-coredump.socket` masked (V-257815)
- IPsec inactive, no connections; WireGuard wg0 documented as the only tunnel (V-257950)
- debug-shell.service masked, verified. STIG Viewer didn't pick up the scanner pass; set by hand (V-257786)
- `/etc/profile.d/tmout.sh`: `declare -xr TMOUT=900`
- `/etc/login.defs`: FAIL_DELAY 3 → 4

## 2026-11-27 — CAT II: Open findings pass

### Fixed
- PAM hashing rounds: `rounds=100000` on the pam_unix.so password line in `/etc/pam.d/password-auth` and `system-auth`
- `grubby --update-kernel=ALL --args=audit_backlog_limit=8192` (takes effect at next reboot)
- rsyslog: `auth.*;authpriv.*;daemon.*` → `/var/log/secure`, rsyslog restarted
- OpenSC: CAC driver set (`opensc-tool --set-conf-entry app:default:card_drivers:cac`), pcscd restarted
- `passwd -n 1 kfoster`: 24-hour minimum password age on the existing account
- `/etc/pam.d/su`: uncommented `auth required pam_wheel.so use_uid` (su limited to wheel)
- `/etc/sudoers.d/stig` (via visudo): `Defaults !targetpw`, `!rootpw`, `!runaspw`
- `/etc/security/limits.conf`: `* hard maxlogins 10`
- `/etc/NetworkManager/conf.d/dns.conf`: `[main] dns=default`, NetworkManager reloaded
- Init files set to 0740: kfoster and root `.bash*`, root `.cshrc`, `.tcshrc`

### Verified / documented
- Audit `-f 2`: availability exception (DNS/VPN server); `-f 1` kept, matches disk_full/disk_error SYSLOG
- Two nameservers in `resolv.conf` (router IPv4 + IPv6)
- Unowned files / files without a valid group: only rootless Podman storage and the `~/pihole` bind mount (subuid/subgid); exception, don't chown
- World-writable dirs: DISA check returns nothing
- Only interactive account is kfoster
- Root mail forwarding: `alias_maps = hash:/etc/aliases`, `postmap -q root` → kfoster
- chrony `cmdport 0` confirmed
- SSSD certmap / smart card: left Open, no PKI/CAC in lab

### Deferred
- faillock (8 findings), faillock audit rule, sudo `sysadm_r`, fapolicyd enforcing → risky session
- rsyslog off-load + TLS (V-258144/146/147/148) → log server project
- `-e 2` immutable audit rules → last

## 2026-11-28 — CAT II: Mount options, boot args, Not Reviewed pass

### Fixed
- `/etc/fstab`:
  - `/home`: `defaults,nodev,nosuid`
  - `/boot`: `defaults,nodev,nosuid`
  - `/boot/efi`: added `nosuid,nodev`
  - New `tmpfs /dev/shm tmpfs defaults,nodev,nosuid,noexec 0 0`
  - Verified with `findmnt --verify` and remounts; Podman containers and DNS tested after `nosuid` on `/home`
- Boot args via `grubby --update-kernel=ALL`: `vsyscall=none`, `page_poison=1`, `init_on_free=1` (+ `grub2-mkconfig`), `pti=on`, `audit=1`; persisted in `/etc/default/grub`. Reboot, verified with `/proc/cmdline`
- `/etc/systemd/logind.conf.d/stig.conf`: `StopIdleSessionSec=600`, `KillUserProcesses=no`
- `/etc/sudoers.d/stig`: `Defaults timestamp_timeout=0`
- `passwd -x 180 kfoster` (V2R10 confirms 180 days; scanner's 60 is a conflict)
- Core dumps: `* hard core 0` in `limits.conf`; `Storage=none`, `ProcessSizeMax=0` in `/etc/systemd/coredump.conf`
- `--loginuid-immutable` added to audit rules (also fixed `exitI` typo on lastlog b64 rule); `audit.rules` back to 600
- `rngd` enabled and running
- Security updates: `dnf update --security` (kernel 5.14.0-741.28.1, openssh, podman, rsync and others), reboot; no outstanding errata
- AIDE database rebuilt after update (150,343 entries)
- `/etc/tmpfiles.d/rootfiles.conf` override (644 → 600); root dotfiles were resetting to 644 at boot

### Tested and reverted
- SSSD `certificate_verification`: SSSD has no domain and won't start; reverted, documented as PKI exception

### Verified / documented
- Not Reviewed pass complete: OpenSSL crypto include, bind N/A, sha512, rescue/emergency sulogin, no user SSH private keys, PATH, system account shells, wireless N/A, gpgcheck (CAT I), autofs, nfs-utils, firewalld active, sticky bits
- Exceptions: `noexec /home` (rootless Podman), user namespaces, GUI target, SSSD/PKI (certmap, OCSP, pam_cert_auth)
- Open, rebuild: FIPS, LUKS, crypto back-ends, separate partitions

### Scores
- OpenSCAP 2026-11-28_1312: 390 pass / 52 fail (89.99%)
- STIG Viewer: 364 NaF / 46 Open / 19 N/A / 16 NR (88%)

## 2026-12-01 — Log server (rsyslog over TLS)

### RHEL 10 prep
- Network fix: VM adapter moved from "Internal Lab Port" to "VM Network" in ESXi; static IP 192.168.1.110/24 via nmcli (gateway .254, DNS .108)
- Pi-hole Local DNS record: rhel10-lab.kennethworld.lab → 192.168.1.110
- RHEL 9 firewall: rich rules for Pi-hole web UI (8081/tcp) from LAN and VPN only

### Log server (RHEL 10 receiver)
- Lab CA + host certs created with openssl in /etc/pki/rsyslog (RSA 3072; CN/SAN rhel10-lab.kennethworld.lab and rhel01.kennethworld.lab); restorecon to cert_t
- /etc/rsyslog.d/remote-receive.conf: imtcp on 6514, gtls, StreamDriver.Mode 1, x509/name, PermittedPeer rhel01.kennethworld.lab
- Remote logs stored per host/program in /var/log/remote/<host>/<program>.log
- Firewall: 6514/tcp from 192.168.1.108 only; plain 514 removed

### RHEL 9 (sender)
- Certs copied via Windows (RHEL 9 accepts SSH keys only), chown root, key 0600, restorecon
- /etc/rsyslog.d/forward.conf: omfwd to 192.168.1.110:6514, gtls, StreamDriverMode 1, x509/name, permitted peer rhel10-lab; linkedList queue + unlimited retry; legacy $ActionSendStreamDriverMode / AuthMode lines added for OpenSCAP
- Used IP target: RHEL 9 resolv.conf uses router DNS, which doesn't resolve kennethworld.lab
- Verified: test messages received over TLS, including queued messages sent while the receiver was down

### Findings closed
- V-258149, V-258148, V-258147, V-258146 → Not a Finding
- V-258144 (auth/authpriv/daemon logging, done 11/27) → Not a Finding

### Score
- OpenSCAP 2026-12-01_1334: 396 pass / 46 fail (91.28%)
## 2026-12-02 — CAT II: Account lockout (faillock) + authselect

### Faillock
- PAM: `authselect select sssd with-fingerprint with-silent-lastlog without-nullok with-faillock --force --backup=pre-faillock` (enable-feature refused because of manual rounds edits); kept without-nullok (CAT I)
- `/etc/security/faillock.conf`: `audit`, `deny = 3`, `fail_interval = 900`, `unlock_time = 0`, `even_deny_root`, `dir = /var/log/faillock`
- `/var/log/faillock` created; persistent SELinux rule `semanage fcontext -a -t faillog_t "/var/log/faillock(/.*)?"` + `restorecon` (was var_log_t)
- Audit rules: b32/b64 watch on `/var/log/faillock` (`-k logins`), `augenrules --load`, `audit.rules` back to 600
- Verified: `faillock --user kfoster` clean; sudo and SSH logins working
- Recovery path: SSH key login → `su -` → `faillock --user kfoster --reset`; last resort rescue ISO

### authselect custom profile
- `sed -i` on `/etc/pam.d/*-auth` had replaced authselect's symlinks with regular files, so `authselect check` failed
- Created `custom/stig` (`create-profile stig -b sssd --symlink-meta --symlink-nsswitch --symlink-dconf`) with `rounds=100000` built into the pam_unix templates
- Selected with all four features (`--backup=pre-custom`); `authselect check` → configuration valid

### Findings closed
- V-258095, V-258096 (pam_faillock in system-auth/password-auth)
- V-258054 (deny), V-258055 (even_deny_root), V-258056 (fail_interval), V-258057 (unlock_time), V-258060 (dir), V-258070 (audit)
- V-258080 (faillog_t context), V-258224 (faillock audit rule)
- OpenSCAP "Enable authselect" (scanner-only)

### Score
- OpenSCAP 2026-12-02_0918: 405 pass / 37 fail (91.55%)

## 2026-12-03 — Confined sudo, drop zone, immutable audit, DoD root CA

### V-272496 — sudo elevates SELinux context (sysadm_r) → NaF
- Found root account password locked (`passwd -S root` → LK); `su -` break-glass never worked. Set root password, reset faillock.
- Added `%wheel ALL=(ALL) TYPE=sysadm_t ROLE=sysadm_r ALL` to /etc/sudoers.d/stig.
- Mapped kfoster → staff_u: `semanage login -a -s staff_u -r s0-s0:c0.c1023 kfoster`; `restorecon -RFv /home/kfoster`.
- Commented out `%wheel ALL=(ALL) ALL` in /etc/sudoers (as root via su -).
- Verified: `id -Z` → staff_u:staff_r:staff_t; `sudo id -Z` → staff_u:sysadm_r:sysadm_t.
- Post-reboot: systemd user manager running, all 4 rootless Podman containers up, GNOME OK.
- Lesson: add the sysadm_r sudo rule only AFTER the staff_u mapping — otherwise sudo fails immediately for an unconfined_u session. User manager kept the old context until reboot ("Access denied" on systemctl --user).

### V-257937 — firewalld deny-all (drop zone) → NaF
- Copied public zone config to drop: services ssh/http/https/dhcpv6-client, 51820/udp, ICMP timestamp blocks, all rich rules (looped from `--list-rich-rules`).
- `--set-default-zone=drop`; ens34 moved to drop; reload.
- Tested: SSH, LAN DNS (nslookup from Windows), Pi-hole UI, WireGuard.

### V-258229 — immutable audit rules → NaF
- `/etc/audit/rules.d/99-finalize.rules` contains `-e 2` (loads last). augenrules --load; chmod 600.
- Verified: last line of audit.rules is `-e 2`; `auditctl -s` → enabled 2 (persists after reboot).
- Any future audit rule change now requires a reboot.

### V-258131 — DoD root CA trust anchor → NaF
- Downloaded DoD PKCS#7 bundle v5.14 from DoD Cyber Exchange; SHA-256 verified (stripped CRLF from .sha256 file).
- Converted Root CA 3 bundle (root + intermediates) to PEM; installed at /etc/sssd/pki/sssd_auth_ca_db.pem (0644, restorecon).
- Verified: Issuer/Subject CN=DoD Root CA 3, expires 2029-12-30.

## 2026-12-03 — Final import, redo pass, STIG complete

### Final changes
- Root password aging: `chage -m 1 -M 180 root` (root now has a break-glass password; expires 2027-06-01)
- Final OpenSCAP scan 2026-12-03_1300: 406 pass / 36 fail (92.51%)
- Imported into STIG Viewer; re-set all manual, scanner-conflict and documented-exception findings with comments

### Final result (STIG Viewer, RHEL 9 V2R10)
- 445 rules: 411 Not a Finding / 16 Open / 18 Not Applicable / 0 Not Reviewed — 96%
- Baseline 11/4/2026: 43.4%

## 2026-12-04 — Second disk: separate /tmp, /var/tmp, /var/log, /var/log/audit

### Why
STIG requires these on separate file systems (containment if one fills up, protects audit storage, allows nodev/nosuid/noexec). VM was installed with a single root LV.

### Fix
- Snapshot `pre-disk-migration`; added 20 GB thin-provisioned disk (sdb) in VMware Workstation
- LVM: `pvcreate /dev/sdb`, `vgcreate vg_data /dev/sdb`; LVs lv_audit 10G, lv_log 5G, lv_tmp 2G, lv_vartmp 2G; `mkfs.xfs` on each
- Copied data with `rsync -aAXH` (keeps permissions, ACLs, SELinux labels) via temporary mounts under /mnt; /var/log/audit nested inside /var/log
- /etc/fstab: 4 entries with `defaults,nodev,nosuid,noexec` (removed accidental duplicate lines found by `findmnt --verify`)
- Stopped rsyslog, final rsync, reboot

### Verify
- `findmnt -l -o TARGET,SOURCE,OPTIONS | grep vg_data` → all 4 mounted with nodev,nosuid,noexec
- auditd and rsyslog active; all 4 Podman containers up
- OpenSCAP 2026-12-04_1041: 423 pass / 31 fail (93.11%), up from 406 / 36. All 4 partition rules and 12 mount-option rules pass
- Set by hand in STIG Viewer (no import): V-257844, V-257846, V-257847, V-257848 and V-257866–257878 (except V-257869) → Not a Finding

### Result
- STIG Viewer: 445 rules — 427 NaF / 12 Open / 6 N/A / 0 NR — 97%
- /var (V-257845) still Open: not practical to move live; separate /var on kickstart rebuild

### Notes
- Old copies of these folders remain on the root LV underneath the new mounts (~74M); harmless, can clean later
- `findmnt` takes one target at a time; use `findmnt -l | grep` for several
