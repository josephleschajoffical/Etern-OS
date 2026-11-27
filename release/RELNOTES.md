# Etern Security OS 1.0 - release notes

Base: Debian 13 "trixie", amd64. Boot: live ISO for BIOS and UEFI; the disk installer needs UEFI. First version.
Status: never built or booted yet.

## Contents

- XFCE desktop with automatic login in the live session (`admin` / `admin`, test only).
- Disk installer `etern-installer` with optional LUKS2 encryption.
- `nftables` firewall (inbound blocked), SSH off by default, `fail2ban`.
- Kernel hardening (`sysctl`, boot options), AppArmor, `auditd`, strong passwords.
- `etern-update`, `etern-check` (nightly), AIDE file check (nightly), optional `etern-lockdown`.
- 100+ languages (`etern-language`).

## Known limits

- Secure Boot is not supported.
- Not yet tested on a running system. Report problems through the repository issues.
