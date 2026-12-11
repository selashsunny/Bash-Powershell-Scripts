<div align="center">

# ⚡ Bash & PowerShell Automation Scripts

**A curated collection of one-liner Bash and PowerShell automation scripts for Linux & Windows system administration, networking, and rapid software deployment.**

[![Linux](https://img.shields.io/badge/Linux-Bash_Scripts-FCC624?style=for-the-badge&logo=linux&logoColor=black)](#-bash-scripts-linux)
[![Windows](https://img.shields.io/badge/Windows-PowerShell_Scripts-5391FE?style=for-the-badge&logo=powershell&logoColor=white)](#-powershell-scripts-windows)
[![Author](https://img.shields.io/badge/GitHub-selashsunny-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/selashsunny/Bash-Powershell-Scripts)

</div>

> [!CAUTION]
> **Security & Usage Notice:** Many commands below pipe remote scripts directly into `sudo bash` or `iex` (`Invoke-Expression`). Always inspect the source code before running scripts on production environments, as several commands modify system-level configurations, firewall/SMB rules, or install third-party packages.

---

## 📑 Quick Navigation

| 🐧 Linux (Bash) | 🪟 Windows (PowerShell) |
| :--- | :--- |
| [🛠️ System Utilities & Administration](#️-system-utilities--administration) | [⚙️ System Administration & Maintenance](#️-system-administration--maintenance) |
| [🖥️ Remote Access & Terminal Tools](#️-remote-access--terminal-tools) | [🖥️ Remote Access & Terminal Tools (Windows)](#️-remote-access--terminal-tools-windows) |
| [🌐 Networking & VPN](#-networking--vpn) | [🌐 Browsers (Windows)](#-browsers-windows) |
| [💬 Browsers & Communication](#-browsers--communication) | [🛡️ Productivity & Security](#️-productivity--security) |
| [💻 Development & Productivity](#-development--productivity) | [📦 Direct Downloads](#-direct-downloads) |
| [📥 Media & Downloads](#-media--downloads) | |

---

## 🐧 Bash Scripts (Linux)

### 🛠️ System Utilities & Administration

#### Install Basic & Essential Tools + LinSSID
```bash
curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/essentials-install.sh | sed 's/\r$//' | sudo bash
sudo apt install linssid -y
```

#### All-in-One Laptop Setup *(Apps, User & Hostname)*
```bash
wget https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/fop-lap.sh
chmod +x fop-lap.sh
sudo ./fop-lap.sh
```

#### User Management Menu
```bash
wget https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/user-operations.sh
chmod +x user-operations.sh
sudo ./user-operations.sh
```

#### Check System Information
```bash
git clone https://github.com/selashsunny/PC-Hang-Diagnostic.git
cd PC-Hang-Diagnostic
```

#### Allow IP Change Permission to Users
```bash
wget https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/net-permission.sh
```

#### Dialup Profile Create
```bash
wget https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/dialup-create.sh
```

#### TFTP Server Installation & Configuration
```bash
curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/tftp-server-setup.sh | sudo bash
```

#### Install KVM / QEMU *(Virtualization)*
```bash
sudo apt update && sudo apt upgrade -y && sudo apt install qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils virt-manager -y && sudo systemctl enable --now libvirtd && sudo usermod -aG libvirt,kvm $USER
```

#### Install Wine
```bash
curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/wine-install.sh | sed 's/\r$//' | sudo bash
```

---

### 🖥️ Remote Access & Terminal Tools

#### Install Termius
```bash
curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/termius-install.sh | sed 's/\r$//' | sudo bash
```

#### Install RustDesk
```bash
curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/rustdesk-install.sh | sed 's/\r$//' | sudo bash
```

#### Install TeamViewer
```bash
curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/teamviewer-install.sh | sed 's/\r$//' | sudo bash
```

#### Install AnyDesk
```bash
curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/anydesk-install.sh | sed 's/\r$//' | sudo bash
```

> [!TIP]
> **Fixing Mouse & Keyboard Input (TeamViewer / AnyDesk):** If remote input does not register on GNOME desktop environments, disable Wayland in `/etc/gdm3/custom.conf`:
> ```bash
> sudo nano /etc/gdm3/custom.conf
> # Uncomment or add the following line:
> WaylandEnable=false
> ```

#### Install MobaXterm *(Requires Wine)*
```bash
curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/mobaxterm-install.sh | sed 's/\r$//' | bash
```

#### Install Xshell *(Requires Wine)*
```bash
sudo apt install -y megatools

# Run as local user
megadl https://mega.nz/file/ZPJGhS5J#Gy0vkb7Um3NFr49NySnB0jIME6lyNEpO9C0kZApcXDQ
wine Xshell-8.0.0099.exe
```

#### Run DWService
1. Download the agent installer from [DWService](https://site009.dwservice.net/app/agent/4/installer/dwagent.sh).
2. Open a terminal inside your `Downloads` directory and execute:
```bash
chmod +x dwagent.sh
./dwagent.sh
```

---

### 🌐 Networking & VPN

#### Install Wireshark
```bash
curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/wireshark-install.sh | sudo bash

sudo dpkg-reconfigure wireshark-common
sudo usermod -aG wireshark $USER
# Reboot your PC after running the commands above
```

#### Install WireGuard
```bash
curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/wireguard-install.sh | sed 's/\r$//' | sudo bash
```

> [!NOTE]
> **Allow Non-Root WireGuard Access:** Run `sudo visudo` and append the following rule:
> ```text
> username ALL=(ALL) NOPASSWD: /usr/bin/wg, /usr/bin/wg-quick
> ```

#### Install Tailscale VPN
```bash
curl -fsSL https://tailscale.com/install.sh | sh
```

#### Install NetBird VPN
```bash
curl -fsSL https://pkgs.netbird.io/install.sh | sudo bash
```

#### Install Cisco Packet Tracer
```bash
curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/install-packet-tracer.sh | sed 's/\r$//' | sudo bash
```

---

### 💬 Browsers & Communication

#### Install Google Chrome
```bash
curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/chrome-install.sh | sed 's/\r$//' | bash
```

#### Install Brave Browser
```bash
curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/brave-browser.sh | sed 's/\r$//' | sudo bash
```

#### Install Microsoft Teams
```bash
sudo snap install teams-for-linux
```

#### Install Telegram Desktop
```bash
sudo snap install telegram-desktop
```

#### Install Linphone
```bash
curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/install-linphone.sh | sed 's/\r$//' | sudo bash
```

---

### 💻 Development & Productivity

#### Install Docker
```bash
curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/docker-install.sh | sudo bash
```

#### Install VS Code
```bash
curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/vscode-install.sh | sed 's/\r$//' | sudo bash
```

#### Install LibreOffice
```bash
curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/libreoffice.sh | sed 's/\r$//' | sudo bash
```

#### Install WPS Office
```bash
curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/wps-install.sh | sed 's/\r$//' | sudo bash
```

#### Install MegaCMD
```bash
curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/megacmd-install.sh | sudo bash
```

#### Install Antigravity
```bash
curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/antigravity-install.sh | sed 's/\r$//' | sudo bash
```

---

### 📥 Media & Downloads

| Tool | Repository |
| :--- | :--- |
| **IDM Clone (Linux And Windows)** | [Prism-Download-Manager](https://github.com/FortoGraphy/prism-download-manager) |
| **Spotify (SpotX)** | [SpotX-Bash](https://github.com/SpotX-Official/SpotX-Bash) |

---

## 🪟 PowerShell Scripts (Windows)

> [!IMPORTANT]
> **Execution Policy Prerequisite:** Open PowerShell **as Administrator** and allow local/remote script execution before running commands:
> ```powershell
> Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
> ```

### ⚙️ System Administration & Maintenance

#### Check System Info
```powershell
# Minimal Overview
irm https://raw.githubusercontent.com/selashsunny/PC-Hang-Diagnostic/main/PC_Hang_Diagnostic.ps1 | iex

# Full Detailed Report
irm https://raw.githubusercontent.com/selashsunny/PC-Hang-Diagnostic/main/PC_Hang_Diagnostic.ps1 | iex
```

#### Clear Caches, Optimize Memory & Free Disk Space
```powershell
# Clear Caches
irm "https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/Clear-Caches.ps1" | iex
& ([scriptblock]::Create((irm "https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/Clear-Caches.ps1"))) -Preview -All

# Optimize Memory
irm "https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/Optimize-Memory.ps1" | iex
& ([scriptblock]::Create((irm "https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/Optimize-Memory.ps1"))) -ClearClipboard

# Free Disk Space
irm "https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/Free-DiskSpace.ps1" | iex
& ([scriptblock]::Create((irm "https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/Clear-Caches.ps1"))) -All
& ([scriptblock]::Create((irm "https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/Free-DiskSpace.ps1"))) -DiskCleanup -ComponentCleanup
```

#### Allow Insecure Guest Logons *(SMB)*
```powershell
Set-SmbClientConfiguration -EnableInsecureGuestLogons $true -Force
Set-SmbClientConfiguration -RequireSecuritySignature $false -Force
Set-SmbServerConfiguration -RequireSecuritySignature $false -Force
```

#### Check Windows License
```powershell
irm "https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/activation-check.ps1" | iex
```

#### Activate Windows / Office
```powershell
irm https://get.activated.win | iex
```

---

### 🖥️ Remote Access & Terminal Tools (Windows)

#### Install AnyDesk
```powershell
irm "https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/Install-AnyDesk.ps1" | iex
```

#### Install UltraViewer
```powershell
irm "https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/Install-UltraViewer.ps1" | iex
```

#### Install RustDesk
```powershell
irm "https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/Install-RustDesk.ps1" | iex
```

#### Install TeamViewer
```powershell
irm "https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/Install-TeamViewer.ps1" | iex
```

#### Install Termius
```powershell
irm "https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/Install-Termius.ps1" | iex
```

---

### 🌐 Browsers (Windows)

#### Install Google Chrome
```powershell
irm "https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/Install-Chrome.ps1" | iex
```

#### Install Brave Browser
```powershell
irm "https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/Install-Brave.ps1" | iex
```

#### Install Mozilla Firefox
```powershell
irm "https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/Install-Firefox.ps1" | iex
```

---

### 🛡️ Productivity & Security

#### Install Microsoft 365
```powershell
irm "https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/Install-MS365.ps1" | iex
```

#### Install Quick Heal Internet Security
```powershell
irm "https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/Install-QuickHeal.ps1" | iex
```

#### Install Avast Free Antivirus
```powershell
irm "https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/Install-Avast.ps1" | iex
```

---

### 📦 Direct Downloads

| Software | Download Mirror |
| :--- | :--- |
| **Adobe Acrobat Reader DC** | [Download](https://get.adobe.com/reader/enterprise/) |
| **AnyDesk 5.0.2** | [Download](https://filehippo.com/download_anydesk/5.0.2/) |
| **Microsoft Office 2019** | [Download](https://officecdn.microsoft.com/pr/492350f6-3a01-4f97-b9c0-c7c6ddf67d60/media/en-us/ProPlus2019Retail.img) |