# Architecture

Etern Security OS is a Debian 13 "trixie" (amd64) live image built with Debian's `live-build`
by `scripts/build-etern-iso.sh`. Version 1.0. Never built or booted yet.

## Repository layout

| Path | Role |
| --- | --- |
| `scripts/build-etern-iso.sh` | Installs the tools, prepares the work folder, runs `lb config` and `lb build`. |
| `live/config/package-lists/` | Package lists (`etern-base`, `etern-desktop`). A missing package is skipped with a warning. |
| `live/config/hooks/live/` | Scripts run inside the image while it is built (user, services, hardening, Plymouth). |
| `live/config/includes.chroot/` | Files copied into the image, laid out like `/`. |
| `assets/` | Images copied into the image by the build script. |

## Image

- Debian 13 "trixie", archive areas `main contrib non-free-firmware` (firmware and CPU microcode).
- Hybrid ISO: boots in BIOS (syslinux) and UEFI (GRUB EFI). Secure Boot is not supported in 1.0.
- Boot options: `boot=live`, `username=admin`, `hostname=etern`, AppArmor and memory hardening options.
- The live session starts LightDM with automatic login as `admin` (`/etc/lightdm/lightdm.conf.d/50-etern.conf`).
- `etern-live.service` (live only) puts the install icon on the desktop.

## Installer

`/usr/local/sbin/etern-installer` (bash, UEFI only): asks the disk and the word `INSTALLA`, creates a GPT
(EFI 512 MB, `/boot` ext4 1 GB, root ext4), optionally encrypts the root with LUKS2 (`cryptsetup`), copies the
running system with `rsync` (from the read-only SquashFS of the live medium), writes `fstab` and `crypttab`,
removes the live packages (`live-boot`, `live-config`) and the live-only files, sets the new password,
rebuilds the initramfs and installs GRUB for UEFI (`--removable`).

## Tools

| Tool | Purpose |
| --- | --- |
| `etern-update` | `apt full-upgrade`, `debsecan`, refreshes the AIDE record. |
| `etern-check` | Security report saved in `/var/log/etern-check-*.txt` (last 30 kept), also nightly (`etern-check.timer`). |
| `etern-integrity` | AIDE: first run records the files, later runs compare (`etern-integrity.timer`, nightly). |
| `etern-lockdown` | `kernel.modules_disabled=1` after boot (`etern-lockdown.service`), off by default. |
| `etern-enable-ssh` | Opens SSH in the firewall and starts `ssh` (key only). |
| `etern-language` | Language and keyboard choice, 100+ languages (`locales-all`). |

## Base system

- Packages come from the Debian archive at build time, so versions are not pinned and the image is not bit-for-bit reproducible.
- The installed system keeps receiving security updates from `deb.debian.org` and `security.debian.org`.
