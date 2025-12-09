# Debootstrap-Linux: Debian ARM64 (AArch64) RootFS

![Platform](https://img.shields.io/badge/platform-Android%20%7C%20ARM64-teal?style=for-the-badge&logo=android)
![Debian](https://img.shields.io/badge/Debian-Bookworm%20%7C%20Trixie-A81D33?style=for-the-badge&logo=debian&logoColor=white)

> **Minimalist Debian Root File Systems built specifically for Android Chroot environments.**

This repository provides clean, minimal **Debian RootFS** archives (`.tar.gz`) built on native ARM64 architecture. These images are optimized for performance and are ready to be deployed via Termux, Linux Deploy, or custom kernel implementations.

---

## Table of Contents
- [Key Features](#-key-features)
- [Available Versions](#-available-versions)
- [Installation Guide](#-how-to-use-chroot-on-android)
- [Build Process](#-build-process-transparency)
- [Contributing](#-contribution)

---

## Key Features

*   **Native ARM64 Build:** Built directly on an AArch64 environment to ensure 100% binary compatibility with modern Android devices (No QEMU artifacts).
*   **Ultra-Minimal Footprint:** Generated using `debootstrap` with only essential base packages. Small download size, fast extraction, and quick boot times.
*   **Clean & Ready:** Pre-cleaned (`apt clean`, generic hostname) and packaged to be extracted directly into your target chroot directory.

---

## Available Versions

Download the latest tarballs from the [**Releases Page**](https://github.com/HanSoBored/Debootstrap-Linux/releases).

| Debian Version | Codename | Status | Target Use |
| :--- | :--- | :--- | :--- |
| **13** | `trixie` | **Stable** |
| **12** | `bookworm` | **Old Stable** |
| **11** | `bullseye` | **Old Stable** |

> *Note: File sizes are approximately 100MB - 150MB (compressed).*

---

## How to Use (Chroot on Android)

### Prerequisites
*   A rooted Android device (ARM64/AArch64).
*   Terminal Emulator (e.g., Termux) or `adb` shell with root access.

### 1. Download & Prepare
Download the desired `.tar.gz` from Releases and open your terminal.

```bash
# Switch to root
su

# Create a directory for the chroot
mkdir -p /data/local/debian_trixie

# Navigate to the folder
cd /data/local/debian_trixie
```

### 2. Extract RootFS
Replace the filename with the one you downloaded.

```bash
# Extract the tarball (ensure the path to your download is correct)
tar -xzvf /sdcard/Download/debian-trixie-aarch64.tar.gz
```

### 3. Mount & Enter (The Script)
To use the internet and hardware correctly, you need to mount system directories. You can save this as a script (e.g., `start_debian.sh`).

```bash
#!/bin/sh

CHROOT_DIR="/data/local/debian_trixie"

# Mount system bindings
mount -o bind /dev "$CHROOT_DIR/dev"
mount -t proc proc "$CHROOT_DIR/proc"
mount -t sysfs sysfs "$CHROOT_DIR/sys"
mount -t tmpfs tmpfs "$CHROOT_DIR/tmp"

# (Optional) Mount Android internal storage
# mount -o bind /sdcard "$CHROOT_DIR/mnt/sdcard"

# Fix network (DNS)
echo "nameserver 8.8.8.8" > "$CHROOT_DIR/etc/resolv.conf"

echo "Entering Debian Chroot..."
chroot "$CHROOT_DIR" /bin/bash

# Cleanup after exit
echo "Unmounting..."
umount "$CHROOT_DIR/dev"
umount "$CHROOT_DIR/proc"
umount "$CHROOT_DIR/sys"
umount "$CHROOT_DIR/tmp"
```

---

## Build Process (Transparency)

For those interested in how these images are created, we use the official Debian `debootstrap` tool directly on an ARM64 host.

<details>
<summary><b>Click to see the Build Commands</b></summary>

```bash
# 1. Install dependencies
sudo apt update && sudo apt install debootstrap -y

# 2. Bootstrap the system (Example: Bookworm)
mkdir debian_build
sudo debootstrap --arch=arm64 bookworm debian_build http://deb.debian.org/debian/

# 3. Enter chroot for minor configuration
sudo chroot debian_build /bin/bash
# ... (inside chroot: apt clean, set hostname, etc) ...
exit

# 4. Package the RootFS
# The -C flag ensures we don't include the parent folder structure
sudo tar -czvf debian-bookworm-aarch64.tar.gz -C debian_build .
```
</details>

---

## Contribution

Issues and Pull Requests are welcome!
*   Found a bug? Open an **Issue**.
*   Want to add a script or new architecture? Submit a **Pull Request**.

---

<div align="center">
  <sub>Built with ❤️ for the Android Linux Community</sub>
</div>