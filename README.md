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
17. [Appendix A: Alternative Recovery Paths (GRUB & Recovery Mode)](#appendix-a-alternative-recovery-paths-grub--recovery-mode)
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

## 🆘 Appendix A: Alternative Recovery Paths (GRUB & Recovery Mode)

> **⚠️ Prerequisite:** You MUST have a **Wired USB Keyboard** or **Built-in Laptop Keyboard**. Bluetooth keyboards will **NOT** work in these modes.

If you cannot use a Live USB, follow these steps to recover using the built-in GRUB menu.

### Path 1: Selecting the Correct Working Kernel (The "Easy" Fix)

Often, the newest kernel is the problem. Older kernels remain installed as backups.

1.  **Restart** your computer.
2.  Immediately press and hold **`Shift`** (for BIOS) or tap **`Esc`** repeatedly (for UEFI) to force the **GRUB Menu** to appear.
3.  Use arrow keys to select **"Advanced options for Ubuntu"** and press Enter.
4.  You will see a list of kernels. Look for one that is **NOT** the latest version.
    *   *Example:* If `6.17.0-20` is broken, choose **`Ubuntu, with Linux 6.14.0-37-generic`**.
    *   *Avoid:* Entries marked `(recovery mode)` for now; we want normal boot first.
5.  Press **Enter**.

**Outcome:**
*   **If it boots to Login:** Success! You are temporarily safe. Proceed to **"Post-Boot Fixes"** below to make this permanent.
*   **If it drops to initramfs:** The filesystem is corrupted or GRUB config is wrong. Proceed to **Path 2**.

---

### Path 2: Recovery Mode (Fixing Files & Networking)

If selecting an older kernel fails, or if you need to fix broken packages/files before booting:

#### Step 1: Enter Recovery Mode
1.  Restart → Hold **Shift** / Tap **Esc** → GRUB Menu.
2.  Select **"Advanced options for Ubuntu"**.
3.  Select the line ending with **`(recovery mode)`** corresponding to a stable kernel (e.g., `6.14.0-37-generic`).
4.  Press **Enter**.

#### Step 2: The Recovery Menu
You will see a blue menu with options like `resume`, `clean`, `dpkg`, `fsck`, `grub`, `network`, `root`.

**Follow this exact order:**

1.  **`network`** → **Enable networking**
    *   *Why?* You need internet to download fixes.
    *   Select **Yes**. Wait for it to configure DHCP.
    *   *Note:* If using WiFi, you may need to select `network` again to connect to your SSID if prompted. Ethernet is preferred.

2.  **`fsck`** → **Check all file systems**
    *   *Why?* Fixes corruption from the interrupted update.
    *   Select **Yes** to remount as Read/Write if asked.
    *   Let it finish. It will report any fixed errors.

3.  **`dpkg`** → **Repair broken packages**
    *   *Why?* Fixes half-installed updates (like `gdm3` or `linux-image`).
    *   Select **Yes**.
    *   *Crucial:* This requires the network step above to succeed. If it fails, check your internet connection.

4.  **`grub`** → **Update grub bootloader**
    *   *Why?* Ensures GRUB knows about all kernels and correct UUIDs.
    *   Select **Yes**.

5.  **`root`** → **Drop to root shell prompt** (Optional but Recommended)
    *   If `dpkg` didn't fix everything, drop to root shell to manually edit configs.
    *   At the bottom prompt (`root@ubuntu:~#`), run:
        ```bash
        # Remount as Read/Write (if not already)
        mount -o remount,rw /

        # Fix GRUB UUID Issue (Critical for Ubuntu 25)
        nano /etc/default/grub
        
        # Change this line:
        # GRUB_DISABLE_LINUX_UUID=true
        # TO:
        GRUB_DISABLE_LINUX_UUID=false
        
        # Add rootdelay to help HP drives initialize:
        # GRUB_CMDLINE_LINUX_DEFAULT="quiet splash rootdelay=10"
        
        # Save: Ctrl+O, Enter, Ctrl+X
        
        # Apply Changes
        update-grub
        ```

#### Step 3: Continue Booting
1.  From the Recovery Menu, select **`resume`** → **Resume normal boot**.
2.  The system should now load the desktop.

---

### 🚀 Post-Boot Fixes (After Successful Login)

Once you are logged in (either via Path 1 or Path 2), you must make the fix permanent so it doesn't break on the next reboot.

1.  **Open Terminal** (`Ctrl+Alt+T`).

2.  **Set the Stable Kernel as Default:**
    We don't want GRUB to try loading the broken `6.17` kernel again.
    ```bash
    sudo nano /etc/default/grub
    ```
    Find `GRUB_DEFAULT=0` and change it to point to your working kernel:
    ```text
    GRUB_DEFAULT="Advanced options for Ubuntu>Ubuntu, with Linux 6.14.0-37-generic"
    ```
    *(Replace `6.14.0-37-generic` with the version that worked for you).*

3.  **Remove the Broken Kernel:**
    ```bash
    sudo apt remove --purge linux-image-6.17.0-20-generic linux-headers-6.17.0-20-generic
    sudo apt autoremove --purge
    ```

4.  **Final Update & Reboot:**
    ```bash
    sudo update-grub
    sudo reboot
    ```

---

## 📊 Quick Reference Matrix

| Scenario | Recommended Path |
|----------|------------------|
| **Bluetooth Keyboard Only** | **Live USB + Chroot** (Phases 1-8). *Do not attempt GRUB/Recovery mode.* |
| **Wired/Laptop Keyboard Works** | **Path 1:** Try older kernel from GRUB Advanced Options. |
| **Older Kernel Fails** | **Path 2:** Recovery Mode → `network` → `fsck` → `dpkg` → `resume`. |
| **"Root Device Not Found"** | **Path 2:** Drop to `root` shell → Edit `/etc/default/grub` → Set `UUID=false` → `update-grub`. |
| **No Internet in Recovery** | Use Ethernet cable. WiFi setup in recovery mode is complex and often fails. |

---

## 💪 Never Give Up on Linux

This was my **4th "insane" Linux error** that I’ve documented and solved. People told me this install was broken beyond repair, but we saved it. 

**Linux is powerful because you can always go back and fix it.** Even when it looks completely dead, with the right tools (Live USB, chroot, recovery mode), nothing is unrecoverable. Don't let a boot loop scare you away—dig in, read the logs, and fix it!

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
