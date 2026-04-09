# Ubuntu 25.10 HP Laptop Recovery & Stabilization Guide

**Repository by:** [johnboscocjt](https://github.com/johnboscocjt)  
**Date:** April 09, 2026  
**System:** HP Laptop | Ubuntu 25.10 (Questing Quokka)  
**Status:** ✅ Fully Resolved & Production-Ready  

---

## 📖 Table of Contents
1. [Executive Summary](#executive-summary)
2. [The Problem: Post-Update Boot Failure](#the-problem-post-update-boot-failure)
3. [Root Cause Analysis](#root-cause-analysis)
4. [Understanding the Boot Process](#understanding-the-boot-process)
5. [Phase 1: Live USB Preparation](#phase-1-live-usb-preparation)
6. [Phase 2: Partition Identification & Mounting](#phase-2-partition-identification--mounting)
7. [Phase 3: Filesystem Verification (fstab)](#phase-3-filesystem-verification-fstab)
8. [Phase 4: GRUB Configuration Repair](#phase-4-grub-configuration-repair)
9. [Phase 5: Kernel Management](#phase-5-kernel-management)
10. [Phase 6: Package System Repair](#phase-6-package-system-repair)
11. [Phase 7: BIOS/UEFI Configuration](#phase-7-biosuefi-configuration)
12. [Phase 8: Post-Recovery Maintenance & Verification](#phase-8-post-recovery-maintenance--verification)
13. [Complete Command Reference](#complete-command-reference)
14. [Troubleshooting Guide](#troubleshooting-guide)
15. [Preventive Measures & System Health](#preventive-measures--system-health)
16. [Key Lessons Learned](#key-lessons-learned)
17. [Appendix A: Alternative Recovery (Working Keyboard in initramfs)](#appendix-a-alternative-recovery-working-keyboard-in-initramfs)
18. [Quick Reference Matrix](#quick-reference-matrix)
19. [Resources, Contributing & License](#resources-contributing--license)

---

## 📋 Executive Summary
This documentation provides a complete, step-by-step recovery process for an **HP Laptop** running **Ubuntu 25.10** that entered an `initramfs` boot loop after a major system upgrade. The failure stemmed from BIOS/UEFI mismatches, GRUB UUID misconfiguration, storage initialization delays, kernel incompatibility, and interrupted package installations. 

Using a Linux Mint Live USB, we chrooted into the broken installation, repaired filesystem integrity, corrected GRUB parameters, removed unstable kernels, fixed broken dependencies, and optimized BIOS settings. The system is now stable, fully updated, and configured for reliable UEFI booting.

---

## ⚠️ The Problem: Post-Update Boot Failure

### Initial Symptoms
After running `sudo apt upgrade` to Ubuntu 25.10, the system exhibited:
- Immediate drop to `(initramfs)` prompt after GRUB
- No graphical desktop (GDM3/GNOME failed to load)
- Bluetooth keyboard completely unresponsive in low-level environments
- Repeated boot loops regardless of kernel selection

### Error Messages Observed
```
Begin: Mounting root file system ...
ALERT!  /dev/disk/by-uuid/12d4d583-84d8-439c-971d-f5e63e23b9a5 does not exist.  Dropping to a shell!
(initramfs)
```

---

## 🔍 Root Cause Analysis

| Cause | Technical Explanation | Impact |
|-------|----------------------|--------|
| **Legacy Support Enabled** | BIOS attempted MBR boot on a GPT/UEFI installation | Bootloader couldn't locate EFI files |
| `GRUB_DISABLE_LINUX_UUID=true` | GRUB passed `/dev/sda2` instead of persistent UUID | Kernel failed to identify root partition |
| **Storage Initialization Delay** | NVMe controller slower than kernel mount timeout | Kernel gave up before drive was ready |
| **Kernel 6.17 Incompatibility** | New kernel contained untested storage drivers for HP hardware | Persistent `initramfs` drops even with correct config |
| **Broken Package Dependencies** | Interrupted update left `gdm3`, `network-manager`, etc. half-configured | Desktop environment refused to start |

---

## 🧠 Understanding the Boot Process

| Stage | Component | Duration | Failure Point in This Case |
|-------|-----------|----------|----------------------------|
| 1. Firmware | HP UEFI/BIOS | 2-5s | Legacy mode mismatch |
| 2. Bootloader | GRUB 2.14 | 0-10s | Wrong root parameter passed |
| 3. Kernel | Linux `vmlinuz` + `initrd.img` | 5-15s | Storage driver/initramfs timeout |
| 4. Initramfs | Temporary RAM filesystem | 1-3s | Root mount failed → dropped to shell |
| 5. Init System | `systemd` (PID 1) | 10-30s | Never reached due to initramfs failure |

**Key Insight:** The failure occurred at Stage 4. Fixing GRUB parameters, ensuring UUID usage, adding `rootdelay`, and repairing initramfs resolved the loop.

---

## 🛠️ Phase 1: Live USB Preparation

### Why Live USB is Mandatory
Bluetooth keyboards **do not work** in GRUB or `initramfs` because:
- No Bluetooth stack loaded in minimal environments
- Pairing agents and HID profiles require full userspace
- USB/BT drivers are not included in initramfs by default

**Solution:** Boot Linux Mint Live USB → Full GUI + Network + `chroot` capability.

### Create & Boot Live USB
```bash
# On a working machine:
wget https://mirror.clarkson.edu/linuxmint/stable/22.2/linuxmint-22.2-cinnamon-64bit.iso
sudo dd if=linuxmint-22.2-cinnamon-64bit.iso of=/dev/sdX bs=4M status=progress oflag=sync
```
⚠️ Replace `/dev/sdX` with your USB device. **Do not overwrite your internal drive.**

Boot → Press **F9** → Select `UEFI: General UDisk` → "Start Linux Mint"

---

## 🛠️ Phase 2: Partition Identification & Mounting

### Identify Partitions
```bash
lsblk -f
```
**Expected Output:**
```
NAME   FSTYPE FSVER LABEL   UUID                                 MOUNTPOINTS
sda                                                                     
├─sda1 vfat   FAT32         FE42-395D                               
└─sda2 ext4   1.0           12d4d583-84d8-439c-971d-f5e63e23b9a5   
```
- `sda1` = EFI System Partition (vfat)
- `sda2` = Root partition (ext4)

### Mount & Bind System Directories
```bash
sudo mount /dev/sda2 /mnt
sudo mount /dev/sda1 /mnt/boot/efi
for i in /dev /dev/pts /proc /sys /run /sys/firmware/efi/efivars; do 
    sudo mount -B $i /mnt$i
done
sudo chroot /mnt
```
✅ Verify you're inside Ubuntu: `cat /etc/os-release | grep PRETTY_NAME`

---

## 🛠️ Phase 3: Filesystem Verification (fstab)

### View & Validate
```bash
cat /etc/fstab
blkid /dev/sda2 /dev/sda1
```
**Correct `/etc/fstab` Format:**
```
UUID=12d4d583-84d8-439c-971d-f5e63e23b9a5  /        ext4  defaults  0  1
UUID=FE42-395D                             /boot/efi vfat  defaults  0  1
/swap.img                                  none     swap  sw        0  0
```
⚠️ **Critical:** UUIDs in `fstab` MUST match `blkid` output. Mismatches cause immediate boot failure.

### Test Mounts
```bash
mount -a
# No output = Success
```

---

## 🛠️ Phase 4: GRUB Configuration Repair

### Edit Configuration
```bash
nano /etc/default/grub
```

**Required Changes:**
```bash
GRUB_DEFAULT="Advanced options for Ubuntu>Ubuntu, with Linux 6.14.0-37-generic"
GRUB_TIMEOUT_STYLE=hidden
GRUB_TIMEOUT=0
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash rootdelay=10"
GRUB_DISABLE_LINUX_UUID=false
GRUB_DISABLE_OS_PROBER=true
```

**Parameter Breakdown:**
| Parameter | Purpose |
|-----------|---------|
| `GRUB_DISABLE_LINUX_UUID=false` | Forces UUID-based root mounting (permanent & reliable) |
| `rootdelay=10` | Waits 10s for NVMe/SATA initialization |
| `GRUB_DEFAULT=...` | Boots stable kernel automatically |

### Apply Changes
```bash
update-grub
grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=ubuntu --recheck
```

### Verify
```bash
cat /boot/grub/grub.cfg | grep "root=UUID"
cat /boot/grub/grub.cfg | grep "rootdelay"
```
✅ Output must contain `root=UUID=12d4d583...` and `rootdelay=10`.

---

## 🛠️ Phase 5: Kernel Management

### List Installed Kernels
```bash
dpkg --list | grep linux-image | grep ^ii
uname -r
```

### Remove Unstable Kernels
```bash
sudo apt remove --purge \
    linux-image-6.17.0-20-generic linux-headers-6.17.0-20-generic linux-modules-6.17.0-20-generic \
    linux-image-6.17.0-14-generic linux-headers-6.17.0-14-generic linux-modules-6.17.0-14-generic

sudo apt autoremove --purge
update-grub
```
✅ Keep at least 2 working kernels for fallback.

---

## 🛠️ Phase 6: Package System Repair

### Fix Dependencies & Update
```bash
apt update
apt --fix-broken install -y
apt full-upgrade -y
```

### Reinstall Critical Desktop Components
```bash
apt install --reinstall ubuntu-desktop gdm3 gnome-session gnome-shell network-manager-gnome libcanberra-gtk3-0t64
```

### Clean Cache & Logs
```bash
apt clean
apt autoremove --purge
journalctl --vacuum-size=500M
```

---

## 🛠️ Phase 7: BIOS/UEFI Configuration

Access BIOS: Power on → Press **F10** repeatedly.

| Setting | Location | Required Value | Why |
|---------|----------|----------------|-----|
| Secure Boot | Security → Secure Boot Config | `Disable` | Prevents signature mismatch with repaired GRUB |
| Legacy Support | Security → Secure Boot Config | `Disable` | Ubuntu 25.10 requires pure UEFI/GPT |
| Fast Boot | System Config → Boot Options | `Disable` | Ensures full storage controller initialization |
| SATA Mode | System Config → Storage | `AHCI` | Standard Linux driver (avoids RAID/RST issues) |
| Boot Order | Boot Options | `UEFI: ubuntu` first | Guarantees correct bootloader execution |

Save & Exit: **F10** → Confirm.

---

## 🛠️ Phase 8: Post-Recovery Maintenance & Verification

Once successfully logged into Ubuntu, run these commands to lock in stability:

### 1. Final Package Sync
```bash
sudo apt update
sudo apt --fix-broken install -y
sudo apt full-upgrade -y
```

### 2. Rebuild Initramfs & Reinstall GRUB
```bash
sudo update-initramfs -u -k all
sudo grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=ubuntu --recheck
sudo update-grub
```

### 3. Verify Kernel Boot Parameters
```bash
cat /proc/cmdline
grep -E "GRUB_DEFAULT|GRUB_DISABLE_LINUX_UUID|GRUB_CMDLINE_LINUX_DEFAULT" /etc/default/grub
```
✅ Expected: `root=UUID=... ro quiet splash rootdelay=10`

### 4. Final Cleanup
```bash
sudo apt autoremove --purge -y
sudo apt clean
sudo journalctl --vacuum-size=500M
sudo reboot
```

---

## 📋 Complete Command Reference

### Live USB → Chroot
```bash
lsblk -f
sudo mount /dev/sda2 /mnt
sudo mount /dev/sda1 /mnt/boot/efi
for i in /dev /dev/pts /proc /sys /run /sys/firmware/efi/efivars; do sudo mount -B $i /mnt$i; done
sudo chroot /mnt
```

### Filesystem & GRUB
```bash
blkid /dev/sda2
cat /etc/fstab
mount -a
nano /etc/default/grub
update-grub
grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=ubuntu --recheck
cat /boot/grub/grub.cfg | grep "root=UUID"
```

### Kernel & Packages
```bash
dpkg --list | grep linux-image | grep ^ii
uname -r
apt remove --purge linux-image-6.17.0-* linux-headers-6.17.0-* linux-modules-6.17.0-*
apt autoremove --purge
apt update && apt --fix-broken install -y && apt full-upgrade -y
apt install --reinstall ubuntu-desktop gdm3
apt clean
```

### Exit & Reboot
```bash
exit
sudo umount -R /mnt
sudo reboot
```

---

## 🔧 Troubleshooting Guide

| Symptom | Solution |
|---------|----------|
| Still drops to `initramfs` | Verify `GRUB_DISABLE_LINUX_UUID=false`, increase `rootdelay=20`, run `fsck -y /dev/sda2` |
| "EFI variables cannot be set" | Ensure booted in UEFI mode, check `mount \| grep efivars` |
| No WiFi in Live USB | Use Ethernet, or `sudo systemctl restart NetworkManager` |
| GRUB menu hidden | Hold `Shift` (BIOS) or `Esc` (UEFI) during boot, or set `GRUB_TIMEOUT=10` |
| `apt` repository errors | Verify `/etc/apt/sources.list` matches `noble` or `questing` codename |

---

## 🛡️ Preventive Measures & System Health

### Before Major Updates
```bash
# Backup config & data
rsync -avh /home/username /mnt/backup/
cp /etc/default/grub ~/grub-backup-$(date +%Y%m%d)
cp /etc/fstab ~/fstab-backup-$(date +%Y%m%d)

# Prevent sleep during update
sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
```

### Regular Maintenance
```bash
# Weekly
sudo apt clean && sudo journalctl --vacuum-time=7d

# Monthly
sudo apt update && sudo apt full-upgrade -y

# Quarterly
sudo apt autoremove --purge -y
df -h /boot  # Ensure >200MB free
```

### Health Checks
```bash
uname -r                          # Current kernel
cat /proc/cmdline                 # Active boot parameters
apt --fix-broken install          # Check for broken packages
debsums -s                        # Verify package integrity
sudo fsck -n /dev/sda2            # Read-only filesystem check
```

---

## 🎓 Key Lessons Learned

1. **Never interrupt `apt upgrade`** → Causes half-installed packages & boot loops
2. **Always use UUIDs** → `/dev/sdX` is volatile; UUIDs are permanent
3. **Test new kernels** → Keep fallback kernel for 48 hours before removing old ones
4. **Disable Legacy for UEFI installs** → Mixing modes breaks modern Linux bootloaders
5. **Add `rootdelay` for NVMe/SSD** → Modern drives need initialization time
6. **Backup critical configs** → `/etc/default/grub`, `/etc/fstab`, `/etc/apt/sources.list`
7. **Live USB > initramfs shell** → Full environment, network, GUI, and proper drivers
8. **BIOS settings matter** → 50% of boot failures trace back to firmware configuration

---

## 🆘 Appendix A: Alternative Recovery (Working Keyboard in initramfs)

> ⚠️ **Use ONLY if** you have a wired USB, built-in laptop, or PS/2 keyboard that responds in `(initramfs)`. Bluetooth keyboards will not work.

### Step 1: Identify & Check Root Partition
```bash
ls /dev/sd* /dev/nvme*
blkid
fsck -y /dev/sda2   # Replace with your root partition
```

### Step 2: Mount & Continue
```bash
mount /dev/sda2 /root
exit
```
- If mount succeeds, boot continues.
- If fails, proceed to GRUB edit method.

### Step 3: GRUB Parameter Edit (Bypass initramfs)
1. At GRUB menu, highlight Ubuntu → Press **`e`**
2. Find line starting with `linux` or `linuxefi`
3. Append to end of line: `rootdelay=10 init=/bin/bash`
4. Press **`Ctrl+X`** or **`F10`**
5. In root shell:
   ```bash
   mount -o remount,rw /
   nano /etc/default/grub   # Fix UUID & rootdelay
   update-grub
   exec /sbin/init
   ```

### Step 4: Recovery Mode from GRUB
1. Advanced options → `(recovery mode)`
2. Select `root` → Drop to root shell
3. Run:
   ```bash
   mount -o remount,rw /
   fsck -y /dev/sda2
   apt update && apt --fix-broken install
   update-initramfs -u -k all
   update-grub
   reboot
   ```

### ⚠️ Limitations
- ❌ No network access
- ❌ Limited binaries (`apt`, `nano` may be missing)
- ✅ Best for: `fsck`, quick mounts, GRUB edits, bash drops
- 🔄 If fails → **Live USB chroot method is required**

---

## 📊 Quick Reference Matrix

| Scenario | Recommended Path |
|----------|------------------|
| Bluetooth keyboard only | Live USB + Chroot (Phases 1-8) |
| Wired/Laptop keyboard works | initramfs `fsck` + `exit` or GRUB `e` edit |
| GRUB menu accessible | Recovery Mode → `root` shell |
| "Root device not found" | Live USB → Fix `fstab` & `GRUB_DISABLE_LINUX_UUID` |
| Kernel panic / driver failure | Live USB → Remove broken kernel, boot older one |
| Post-update instability | Phase 8 commands + `apt full-upgrade` |

---

## 📚 Resources, Contributing & License

### Documentation & References
- Ubuntu Official Docs: https://help.ubuntu.com
- GRUB Manual: https://www.gnu.org/software/grub/manual/grub/
- Linux Kernel Docs: https://www.kernel.org/doc/html/latest/
- HP UEFI/BIOS Guide: https://support.hp.com/us-en/document/c02693863

### Contributing
Found an error or have an improvement?
1. Fork the repository
2. Create a feature branch (`git checkout -b fix/boot-delay`)
3. Commit changes (`git commit -m "docs: add rootdelay troubleshooting"`)
4. Open a Pull Request

**Repository:** https://github.com/johnboscocjt/ubuntu-25-hp-recovery-kernelandpackages-fixes

### License
This documentation is released under the **MIT License**. Free to use, modify, and distribute for personal or commercial purposes.

---

**Last Updated:** April 09, 2026  
**Tested On:** HP EliteBook 840 Series | Ubuntu 25.10 (Questing Quokka)  
**Author:** [johnboscocjt](https://github.com/johnboscocjt)  

*System recovered. Boot stable. Documentation complete.* 🎉💻
