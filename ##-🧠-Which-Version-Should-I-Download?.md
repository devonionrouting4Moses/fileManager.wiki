Welcome to the fileManager wiki!
## 📚 Table of Contents
- [Quick Install](#-quick-install)
- [Detailed Installation Methods](#-detailed-installation-methods)
- [From Source](#method-3-from-source)
- [Portable Binary](#method-4-portable-binary)
- [Verify Installation](#-verify-installation)
- [Troubleshooting](#-troubleshooting)
- [Update Instructions](#-update-instructions)
- [System Requirements](#-system-requirements)
# 🗂️ FileManager Installation Guide

**FileManager** is a lightweight terminal-based file management utility built using **Go** and **Rust**.  
It provides intuitive commands for creating, moving, copying, and managing files and folders with ease.

This guide explains multiple ways to install FileManager on Linux distributions.
![Version](https://img.shields.io/github/v/release/devonionrouting4Moses/fileManager?style=for-the-badge)
![License](https://img.shields.io/github/license/devonionrouting4Moses/fileManager?style=for-the-badge)
![Build](https://img.shields.io/github/actions/workflow/status/devonionrouting4Moses/fileManager/build.yml?style=for-the-badge)

sudo apt update && sudo apt install filemanager


# FileManager Installation Guide

Multiple installation methods are available for different Linux distributions.

## 🚀 Quick Install

### Ubuntu/Debian (APT)
```bash
# Add PPA (once published)
sudo add-apt-repository ppa:your-username/filemanager
sudo apt update
sudo apt install filemanager
```

### Any Linux (Snap)
```bash
# Install from Snap Store
sudo snap install filemanager

# Enable file access permissions
sudo snap connect filemanager:home
sudo snap connect filemanager:removable-media
```

### Manual Installation (DEB)
```bash
# Download the latest .deb package
wget https://github.com/devonionrouting4Moses/fileManager/releases/download/v0.1.2/filemanager_0.1.2_amd64.deb

# Install
sudo dpkg -i filemanager_0.1.2_amd64.deb

# Fix dependencies if needed
sudo apt install -f
```

## 📦 Detailed Installation Methods

### Method 1: Snap (Recommended for all Linux)

**Why Snap?**
- Works on all major Linux distributions
- Automatic updates
- Sandboxed for security
- Easy to install and remove

**Installation:**
```bash
sudo snap install filemanager
```

**Grant permissions:**
```bash
# Allow access to home directory
sudo snap connect filemanager:home

# Allow access to USB drives and external media
sudo snap connect filemanager:removable-media

# View all connections
snap connections filemanager
```

**Usage:**
```bash
# Run the application
filemanager

# Or from applications menu
# Look for "FileManager" in your app launcher
```

**Update:**
```bash
# Snaps update automatically, but you can force an update
sudo snap refresh filemanager
```

**Uninstall:**
```bash
sudo snap remove filemanager
```

---

### Method 2: DEB Package (Ubuntu/Debian)

**For Ubuntu 20.04, 22.04, 24.04, Debian 11, 12**

**Download and install:**
```bash
# Download latest release
VERSION="0.1.2"
ARCH="amd64"  # or arm64 for ARM systems
wget https://github.com/devonionrouting4Moses/fileManager/releases/download/v${VERSION}/filemanager_${VERSION}_${ARCH}.deb

# Install
sudo dpkg -i filemanager_${VERSION}_${ARCH}.deb

# Install dependencies if needed
sudo apt install -f
```

**Usage:**
```bash
filemanager
```

**Update:**
```bash
# Download new version and install over existing
sudo dpkg -i filemanager_NEW-VERSION_amd64.deb
```

**Uninstall:**
```bash
sudo apt remove filemanager
# Or to remove configuration files too:
sudo apt purge filemanager
```

---

### Method 3: From Source

**Prerequisites:**
```bash
sudo apt install -y build-essential golang-go curl
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source $HOME/.cargo/env
```

**Build and install:**
```bash
# Clone repository
git clone https://github.com/devonionrouting4Moses/fileManager.git
cd fileManager

# Build Rust library
cargo build --release

# Build Go binary
go build -ldflags="-s -w" -o filemanager .

# Install system-wide
sudo cp filemanager /usr/local/bin/
sudo cp target/release/libfilemanager.so /usr/local/lib/
sudo ldconfig

# Make executable
sudo chmod +x /usr/local/bin/filemanager
```

**Uninstall:**
```bash
sudo rm /usr/local/bin/filemanager
sudo rm /usr/local/lib/libfilemanager.so
sudo ldconfig
```

---

### Method 4: Portable Binary

**Download:**
```bash
VERSION="0.1.2"
wget https://github.com/devonionrouting4Moses/fileManager/releases/download/v${VERSION}/filemanager-${VERSION}-linux-amd64.tar.gz

# Extract
tar xzf filemanager-${VERSION}-linux-amd64.tar.gz
cd linux-amd64
```

**Run:**
```bash
./filemanager
```

**Optional: Add to PATH:**
```bash
# Move to a directory in your PATH
mkdir -p ~/.local/bin
cp filemanager ~/.local/bin/
cp libfilemanager.so ~/.local/lib/

# Add to PATH if not already there
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
echo 'export LD_LIBRARY_PATH="$HOME/.local/lib:$LD_LIBRARY_PATH"' >> ~/.bashrc
source ~/.bashrc
```

---

## 🔧 Architecture Detection

Not sure which version to download?

```bash
# Check your architecture
uname -m

# Common results:
# x86_64  -> use amd64
# aarch64 -> use arm64
# armv7l  -> use armhf (if available)
```

## ✅ Verify Installation

```bash
# Check if installed
which filemanager

# Check version
filemanager --version

# Run the application
filemanager
```

## 🐛 Troubleshooting

### "Command not found"

**For DEB/Source installations:**
```bash
# Check if binary exists
ls -l /usr/local/bin/filemanager

# Add to PATH if needed
export PATH="/usr/local/bin:$PATH"
```

**For Snap:**
```bash
# Snap binaries should be in PATH automatically
# Try full path
/snap/bin/filemanager
```

### "Library not found" error

```bash
# Update library cache
sudo ldconfig

# Check library path
ldd $(which filemanager)

# Add library path if needed
export LD_LIBRARY_PATH="/usr/local/lib:$LD_LIBRARY_PATH"
```

### Snap permission issues

```bash
# View connections
snap connections filemanager

# Connect required interfaces
sudo snap connect filemanager:home
sudo snap connect filemanager:removable-media
```

### Can't access files

**For Snap installations:**
Snap apps are sandboxed. Connect additional interfaces:
```bash
sudo snap connect filemanager:network
sudo snap connect filemanager:network-bind
```

## 🔄 Update Instructions

### Snap
```bash
sudo snap refresh filemanager
```

### DEB (via PPA)
```bash
sudo apt update
sudo apt upgrade filemanager
```

### Manual DEB
Download and install the new .deb file:
```bash
sudo dpkg -i filemanager_NEW-VERSION_amd64.deb
```

### From Source
```bash
cd fileManager
git pull
cargo build --release
go build -ldflags="-s -w" -o filemanager .
sudo cp filemanager /usr/local/bin/
sudo cp target/release/libfilemanager.so /usr/local/lib/
sudo ldconfig
```

## 📊 Version Information

Check your installed version:
```bash
filemanager --version
```

Check latest available version:
```bash
# Via GitHub API
curl -s https://api.github.com/repos/devonionrouting4Moses/fileManager/releases/latest | grep tag_name

# Or visit
# https://github.com/devonionrouting4Moses/fileManager/releases
```

## 🆘 Getting Help

- **Issues**: https://github.com/devonionrouting4Moses/fileManager/issues
- **Discussions**: https://github.com/devonionrouting4Moses/fileManager/discussions
- **Documentation**: https://github.com/devonionrouting4Moses/fileManager/wiki

## 📝 System Requirements

- **OS**: Linux (Ubuntu 20.04+, Debian 11+, or any modern distribution)
- **Architecture**: x86_64 (amd64) or ARM64
- **RAM**: 512 MB minimum, 1 GB recommended
- **Disk Space**: 50 MB for installation
- **Dependencies**: libc6 >= 2.31 (usually pre-installed)

## 🎯 What's Next?

After installation:
1. Run `filemanager` to start the application
2. Explore the features
3. Report bugs or suggest features on GitHub
4. Star the repository if you find it useful!