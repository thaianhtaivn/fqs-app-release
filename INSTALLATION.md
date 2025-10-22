# Installation Guide

This guide provides detailed installation instructions for the FQS application across different platforms.

## Table of Contents
- [Windows Installation](#windows-installation)
- [macOS Installation](#macos-installation)
- [Linux Installation](#linux-installation)
- [Verification](#verification)
- [Troubleshooting](#troubleshooting)

---

## Windows Installation

### Prerequisites
- Windows 10 or later
- Administrator privileges (for system-wide installation)
- 500MB free disk space

### Installation Steps

1. **Download the Installer**
   - Navigate to the [Releases](../../releases) page
   - Download the latest `.exe` or `.msi` installer for Windows

2. **Run the Installer**
   - Double-click the downloaded installer file
   - If prompted by Windows Defender, click "More info" and then "Run anyway"

3. **Follow Installation Wizard**
   - Accept the license agreement
   - Choose installation directory (default: `C:\Program Files\FQS`)
   - Select additional options (desktop shortcut, start menu entry)
   - Click "Install"

4. **Complete Installation**
   - Wait for the installation to complete
   - Click "Finish"
   - Launch the application from the desktop shortcut or Start menu

### Silent Installation
For automated deployment:
```cmd
FQS-Setup.exe /S /D=C:\Program Files\FQS
```

---

## macOS Installation

### Prerequisites
- macOS 10.14 (Mojave) or later
- 500MB free disk space

### Installation Steps

1. **Download the Package**
   - Navigate to the [Releases](../../releases) page
   - Download the latest `.dmg` file for macOS

2. **Mount the DMG**
   - Double-click the downloaded `.dmg` file
   - A new window will open showing the application

3. **Install the Application**
   - Drag the FQS app icon to the Applications folder
   - Wait for the copy to complete
   - Eject the DMG by dragging it to Trash or clicking the eject button

4. **First Launch**
   - Open Applications folder
   - Right-click on FQS and select "Open" (first time only)
   - Click "Open" in the security dialog
   - Subsequent launches can use double-click

### Command Line Installation
```bash
hdiutil attach FQS.dmg
cp -R /Volumes/FQS/FQS.app /Applications/
hdiutil detach /Volumes/FQS
```

---

## Linux Installation

### Prerequisites
- Ubuntu 18.04+ / Debian 10+ / Fedora 30+ / or equivalent
- 500MB free disk space
- Required libraries (usually pre-installed)

### Installation Methods

#### Method 1: AppImage (Recommended)
1. Download the `.AppImage` file from [Releases](../../releases)
2. Make it executable:
   ```bash
   chmod +x FQS-*.AppImage
   ```
3. Run the application:
   ```bash
   ./FQS-*.AppImage
   ```

#### Method 2: Debian/Ubuntu (.deb)
1. Download the `.deb` package
2. Install using dpkg:
   ```bash
   sudo dpkg -i fqs_*.deb
   sudo apt-get install -f  # Install dependencies if needed
   ```
3. Launch from application menu or run `fqs` in terminal

#### Method 3: RPM-based (Fedora, CentOS, RHEL)
1. Download the `.rpm` package
2. Install using rpm or dnf:
   ```bash
   sudo dnf install fqs-*.rpm
   # or
   sudo rpm -i fqs-*.rpm
   ```

#### Method 4: Tarball
1. Download the `.tar.gz` file
2. Extract and install:
   ```bash
   tar -xzf fqs-*.tar.gz
   cd fqs
   sudo ./install.sh
   ```

---

## Verification

After installation, verify the application is working correctly:

### Check Version
```bash
# Windows (PowerShell)
& "C:\Program Files\FQS\fqs.exe" --version

# macOS/Linux
fqs --version
```

### Test Launch
Launch the application and check:
- Application window opens without errors
- Main menu is accessible
- About dialog shows correct version number

---

## Troubleshooting

### Windows

**Issue**: "Windows protected your PC" message
- **Solution**: Click "More info" → "Run anyway"

**Issue**: Application won't start
- **Solution**: Install latest Visual C++ Redistributables from Microsoft

### macOS

**Issue**: "App is damaged and can't be opened"
- **Solution**: Run `xattr -cr /Applications/FQS.app` in Terminal

**Issue**: Permission denied
- **Solution**: Grant necessary permissions in System Preferences → Security & Privacy

### Linux

**Issue**: Missing libraries error
- **Solution**: Install dependencies:
  ```bash
  # Ubuntu/Debian
  sudo apt-get install libgtk-3-0 libnotify4 libnss3 libxss1 libxtst6
  
  # Fedora
  sudo dnf install gtk3 libnotify nss libXScrnSaver libXtst
  ```

**Issue**: AppImage won't run
- **Solution**: Install FUSE:
  ```bash
  sudo apt-get install fuse libfuse2
  ```

---

## Uninstallation

### Windows
- Use "Add or Remove Programs" in Windows Settings
- Or run uninstaller from installation directory

### macOS
- Drag FQS.app from Applications to Trash
- Remove preferences: `~/Library/Preferences/com.fqs.app.plist`

### Linux
```bash
# Debian/Ubuntu
sudo apt-get remove fqs

# Fedora/RPM
sudo dnf remove fqs

# Manual
sudo rm -rf /opt/fqs
```

---

For additional help, please visit our [support page](../../issues) or contact support@fqs.example.com.

