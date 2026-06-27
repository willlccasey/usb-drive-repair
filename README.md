# USB Drive Repair

USB drive repair, format, and recovery toolkit — originally built on **Linux Mint**.

## What it does

Diagnoses and repairs problematic USB drives: bad partitions, corruption, wrong filesystem, or drives that won't mount. Includes format and recovery helpers for common Linux tools.

## Status

**Awaiting source upload** — repo scaffold created; scripts from the Linux Mint install are not yet on the Kali machine.

## Planned features

- Detect and list USB drives
- Repair partitions (`fsck`, `gparted`-style workflows)
- Safe format (FAT32, exFAT, ext4)
- Recovery of readable data from failing drives

## Related

- Kali launchers: [kali-custom-launchers](https://github.com/willlccasey/kali-custom-launchers)

## Upload source

From the Mint machine (or once files are copied here):

```bash
cd /path/to/usb-drive-repair
git init -b main
git remote add origin https://github.com/willlccasey/usb-drive-repair.git
git add .
git commit -m "Initial upload from Linux Mint"
git push -u origin main
```