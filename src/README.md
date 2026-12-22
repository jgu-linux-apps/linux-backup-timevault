# Linux Backup TimeVault

**Time Machine–style full-system backup and bare-metal restore for Ubuntu.**

Linux Backup TimeVault (project `linux-backup-timevault`, command `timevault`) backs up your entire Ubuntu installation — apps, settings, users, snaps, files —
to an external disk (optionally Google Drive), keeps an hourly/daily/weekly history, and can
restore the system 1:1 onto the same disk or a brand-new one by booting a Recovery system
that lives on the backup disk itself.

> Current version: **1.0.1** (stable) — see the [Changelog](#changelog) below.
> Polish documentation: [README.pl.md](README.pl.md).
> The user interface is available in **English and Polish** (follows the system language).

| | |
|---|---|
| Supported systems | Ubuntu 24.04 LTS and newer (tested up to 26.10), UEFI or BIOS |
| Root filesystem | ext4 (no separate `/boot`, no LUKS/LVM yet) |
| Dual boot | Yes — Windows partitions are never touched |
| Backup engine | [restic](https://restic.net) — deduplicated, compressed, encrypted |
| Off-site copy | Optional second copy on Google Drive (via rclone), restorable from Recovery |
| License | Freeware, no modifications (see `LICENSE`) |

## How it works

```
External disk (GPT)
├── TM-EFI          512 MiB  FAT32  boot loader (shim + signed GRUB, Secure Boot OK)
├── TM-RECOVERY-A   3 GiB    ext4   Recovery system (slot A)
├── TM-RECOVERY-B   3 GiB    ext4   Recovery system (slot B, safe A/B updates)
└── TM-DATA         rest     ext4   restic repository + manifests
```

* **One disk, everything included.** The backup disk is also bootable: pick it in the
  firmware boot menu (F12/F10/Esc) and you get the TimeVault Recovery menu.
* **Backups** cover the whole root filesystem (`--one-file-system`). Caches, trash, `/tmp`,
  swap files and apt `.deb` caches are excluded; mount points are kept so `fstab` still works.
  Snaps are included, so nothing needs to be re-downloaded after a restore.
* **Retention** like Time Machine: everything from the last 24 h, daily for 31 days, then
  weekly — never fewer than the last 3 snapshots.
* **Manifest** stored with every snapshot: partition layout, UUIDs, boot mode, ESP, GPU,
  OS version — everything needed to rebuild the system on an empty disk.

### Restore modes

| Mode | When | What is written |
|---|---|---|
| **Partition** | Same laptop, Ubuntu broken (dual boot) | Only the Ubuntu partition is reformatted; GRUB goes into the existing EFI partition next to Windows Boot Manager |
| **Whole disk** | New or replaced disk / new laptop | The disk is wiped: new EFI + Ubuntu partition; GRUB also installed to the fallback path so it boots without an NVRAM entry |

After writing the data, TimeVault assigns new UUIDs and rewrites `fstab`, recreates swap
files, rebuilds initramfs and GRUB in a chroot, marks disks that no longer exist as
`nofail` (so boot never hangs), and installs a one-shot first-boot service that adapts the
NVIDIA setup to the new hardware.

### Safety rails (each one covered by tests)

* Refuses to wipe the disk the running system boots from, or any disk with mounted partitions.
* Refuses to format NTFS/BitLocker/FAT/LUKS/swap partitions as the Ubuntu target.
* Re-checks the target right before writing; checks free space before wiping anything.
* Every destructive action requires typing `WYMAZ` (Polish for *erase*).
* Backups never mount or write the Recovery/EFI partitions; the laptop's own EFI
  partition is never touched by Recovery installation.
* VM restore tests never write to the host's UEFI NVRAM.

## Installation

Download the newest `timevault_<version>_all.deb` from the [Releases page](https://github.com/jgu-linux-apps/linux-backup-timevault/releases/latest) and install it:

```bash
sudo apt install ./timevault_<version>_all.deb
```

The package installs:

* `timevault-gui` — tray app (autostarts on login) and main window,
* `timevault` — command-line tool,
* systemd units: `timevault-backup.timer` (hourly check), `timevault-backup.service`
  (scheduled), `timevault-backup-connect.service` (disk plugged in),
  `timevault-backup-now.service`, `timevault-verify.service`, `timevault-browse.service`,
* a udev rule that hides TimeVault partitions from the desktop and starts a backup
  when the disk is plugged in,
* a polkit rule that lets a local administrator start/stop *only* the TimeVault units
  without a password.

## Where passwords are stored

| Secret | Location | Protection |
|---|---|---|
| Backup password | `/etc/timevault/password.cred` | encrypted with `systemd-creds`: **TPM 2.0 + system key** (system key only if there is no TPM) |
| Google Drive token | `/etc/timevault/rclone.cred` | same |
| Separate cloud password (optional) | `/etc/timevault/cloud-password.cred` | same |
| Drive credentials in the rescue system | Recovery partition | encrypted with your backup password (OpenSSL AES-256, PBKDF2) |
| The backups themselves | USB disk / Google Drive | encrypted by restic |

* No secret is ever stored in plain text. restic gets the password straight from the
  credential store (`RESTIC_PASSWORD_COMMAND`); rclone gets a temporary config file in
  `/run` (RAM, `0600`) for the duration of an operation, refreshed tokens are re-encrypted.
* A copied `.cred` file is useless on another computer (TPM-bound key). After restoring the
  system on a **different** computer the app asks for the backup password once again.
* Plain-text files written by older pre-release versions are encrypted automatically on upgrade and
  the originals are overwritten with zeros and deleted (`timevault migrate-secrets`).
* Limits: an administrator logged in on the running laptop can still read the password —
  unattended backups need it, and such a user can read all your files anyway. Recovery always
  asks for the password — **do not lose it**: without it the backups cannot be decrypted.

## Using the app

1. Plug in an external disk and open **TimeVault**.
2. The app detects the disk and shows one action:
   * **Use this disk…** — the disk is already a TimeVault disk: enter the backup password,
     nothing is erased;
   * **Prepare this disk…** — a new external disk: type `WYMAZ`, set a password. TimeVault
     partitions the disk, creates the repository, installs Recovery and starts the first
     backup — all in one step. Only external (USB) disks are ever offered.
3. From then on backups run automatically. Choose the **frequency** (every hour, every 4 hours,
   once a day, once a week, or off) and whether to **back up as soon as the disk is
   connected**. A notification tells you when it is safe to unplug. Hover over any button or
   option for an explanation.
4. **Click a backup in the history** to open it in Files (read-only) — your home folder from
   that moment, with the whole system tree above it. **Browse backups** opens the full
   history. Copy any file from any point in time.
5. **Verify backups** checks repository integrity and reads a random 5 % of the data.
6. **Compatibility with Ubuntu** is checked after every backup (filesystem, boot loader,
   tools, rescue-system packages, rescue system vs. installed Ubuntu release). After an Ubuntu
   upgrade (e.g. 26.10 → 27.04) you get a notification to refresh the rescue system; problems
   are reported *before* something stops working. Manual check: **More → Check compatibility
   with Ubuntu** or `timevault doctor`.
7. **More → Refresh rescue system on the disk…** rebuilds Recovery (newer kernel/drivers) —
   worth doing after a major Ubuntu upgrade. The previous version is kept as a fallback.

## Google Drive (off-site copy)

**Settings → Cloud → Connect to Google Drive…** opens the browser; sign in and allow access.
TimeVault only gets access to the files it creates (`drive.file` scope), not to the rest of your
Drive. Backups are compressed, deduplicated and **encrypted on your computer before upload**;
each upload after the first contains only changes.

* Before enabling, the app shows the estimated size of the first upload (≈ the size of the
  backups on the USB disk), the expected time at 20 and 50 Mbit/s, and checks free space on
  Drive (free Google Drive = 15 GB; a full-system backup usually needs 100 GB or more).
* Connecting uploads nothing: automatic uploads start as **manual only**; choose every 6 hours,
  once a day or once a week when you are ready; optionally only on mains power.
* Same password as the USB disk by default, or a separate one.
* The rclone credentials are stored in `/etc/timevault/rclone.conf` (root, 0600) and copied into
  the rescue system **encrypted with the backup password** (OpenSSL AES-256, PBKDF2).
* **Restore from the cloud:** boot Recovery → *Restore* → source **Google Drive** → connect to
  Wi-Fi if needed → password → snapshot → target → plan → `WYMAZ` — same as from the USB disk.
* *Disconnect Google Drive* stops uploads on this computer; backups on Drive are kept.

After connecting Google Drive, refresh the rescue system once (**More → Refresh the rescue
system**) so it contains the tools for restoring from the cloud.

## Restoring the whole system

1. Plug in the TimeVault disk, power on and choose it in the firmware boot menu.
2. Select **TimeVault Recovery** → *Odtworz system z kopii* (restore system).
3. Enter the password, pick a snapshot, pick the target:
   *previous Ubuntu partition* (recommended for dual boot) or *whole disk*.
4. Review the plan, type `WYMAZ`, wait, reboot without the USB disk.

If Google Drive is connected, Recovery first asks for the source: *TimeVault USB disk* (fast)
or *Google Drive* (needs internet, slower).

## Command line

```bash
sudo timevault disks                         # list disks (system disk is marked [SYSTEM])
sudo timevault setup-disk /dev/sdX           # all-in-one: partitions + password + Recovery
sudo timevault setup-existing                # connect to an already prepared disk
sudo timevault backup                        # manual full-system backup
sudo timevault snapshots                     # list snapshots
sudo timevault check --read-data 5%          # verify
sudo timevault install-recovery              # build/update Recovery (A/B)
sudo timevault vm-test                       # restore into a VM image and boot it in QEMU
sudo timevault restore --partition /dev/nvme0n1p5 --plan-only
sudo timevault cloud-backup --trigger manual  # upload to Google Drive now
sudo timevault cloud-disconnect              # stop uploads (backups on Drive are kept)
timevault status                             # state as JSON (no root needed)
timevault doctor                             # compatibility check with the installed Ubuntu
sudo timevault config --interval 4h --on-connect on   # 1h | 4h | 24h | 7d, --auto off
timevault --lang en …                        # message language: pl | en | auto
```

## Repository layout and building

The source code is in `src/`; the `.deb` packages are not kept in git but attached to
[GitHub Releases](https://github.com/jgu-linux-apps/linux-backup-timevault/releases).
Pushing a tag `vX.Y.Z` that matches `__version__` in `src/timevault/__init__.py` makes GitHub
Actions (`.github/workflows/release.yml`) build the package and publish the release.

```bash
cd src
bash packaging/build-deb.sh        # -> dist/timevault_<version>_all.deb
```

## Testing

Run inside `src/`:

```bash
sudo python3 -m pytest tests/      # creates loop devices under /tmp/timevault-test
```

The suite (31 tests) runs real partitioning, formatting, backup and restore on loop devices,
including dual-boot layouts and every safety rail. Release testing additionally covers:
a minimal Ubuntu 24.04 → backup → restore → boot to login in QEMU/UEFI; Recovery booted in
QEMU restoring onto an empty second disk with a real `grub-install`; and the restored disk
booting with an empty NVRAM.

## Known limitations

* Root must be ext4 without a separate `/boot`, LUKS or LVM.
* ext4 has no snapshots: files changing during a backup (e.g. an open browser profile) may be
  captured in an inconsistent state. Close heavy apps for the first backup.
* If the USB disk is lost too, restoring from Google Drive needs a new rescue USB stick made on
  another Ubuntu computer (planned).

## Future Ubuntu releases

| Possible change in Ubuntu | Effect | What you see |
|---|---|---|
| Package renamed in the rescue-system set | Refreshing Recovery fails | Warning in advance; the old Recovery keeps working (A/B) |
| Ubuntu drops GRUB (e.g. systemd-boot) | Restore stops at the boot loader step | Compatibility error in advance; TimeVault update needed |
| New install on btrfs/ZFS/LUKS | Backups refuse to run | Compatibility error + notification |
| Release upgrade (26.10 → 27.04) | Rescue system has an older kernel | Notification: refresh the rescue system |

Restores always run the restored system's own GRUB/initramfs tools in a chroot, so a newer
Ubuntu is restored with its own tools.

## Versioning

TimeVault follows [Semantic Versioning](https://semver.org): `MAJOR.MINOR.PATCH`.
Since 1.0.0 the app is stable: on-disk formats (partition labels, repository layout,
manifests) stay backward compatible within the major version — disks and backups created
by older versions keep working.

## Changelog

Format based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

### [1.0.1] — 2026-12-22

#### Fixed
- Tray icon readable on a light top bar: on GNOME the tray now uses symbolic icons
  (`timevault-tray-{idle,running,error,absent}-symbolic`), which GNOME Shell paints in the text colour
  of the panel and of menus, in light and dark mode. The running and error dots keep their colours.

### [1.0.0] — 2026-11-29

First stable release.

#### Included
- Full-system backup of Ubuntu with restic (deduplicated, compressed, encrypted), Time Machine–style retention (hourly / daily / weekly).
- Automatic backups on a schedule and after plugging in the TimeVault disk; tray app with status, notifications and backup browsing in Files (read-only).
- Recovery system on the backup disk: 1:1 restore onto the same partition (dual boot safe — Windows is never touched) or onto a brand-new disk.
- Optional off-site copy on Google Drive (rclone), restorable from Recovery.
- Backup password and Drive token encrypted in the system credential store (TPM 2.0 + system key).
- Compatibility check after every backup, disk verification and system doctor.
- Aurora theme with its own title bar, light/dark following the system; English and Polish UI.
- Low desktop load: the tray updates only when its state really changes.
