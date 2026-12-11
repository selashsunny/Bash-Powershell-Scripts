<div align="center">

# ⚡ Bash & PowerShell Scripts

**A curated collection of one-liner Bash and PowerShell automation scripts for Linux & Windows system administration, networking, and rapid software deployment.**

[![OS Linux](https://img.shields.io/badge/Linux-Bash-FCC624?style=for-the-badge&logo=linux&logoColor=black)](#-bash-scripts-linux)
[![OS Windows](https://img.shields.io/badge/Windows-PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)](#-powershell-scripts-windows)
[![Repo](https://img.shields.io/badge/GitHub-selashsunny-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/selashsunny/Bash-Powershell-Scripts)

</div>

> [!CAUTION]
> **Security & Usage Notice:** Many commands below pipe remote scripts directly into `sudo bash` or `iex` (`Invoke-Expression`). Always review the source script before executing it on production systems. Several scripts modify system-level settings, firewall/SMB rules, or install third-party software.

---

## 📑 Table of Contents

- [🐧 Bash Scripts (Linux)](#-bash-scripts-linux)
  - [🛠️ System Utilities & Administration](#️-system-utilities--administration)
  - [🖥️ Remote Access & Terminal Tools](#️-remote-access--terminal-tools)
  - [🌐 Networking & VPN](#-networking--vpn)
  - [💬 Browsers & Communication](#-browsers--communication)
  - [💻 Development & Productivity](#-development--productivity)
  - [📥 Media & Downloads](#-media--downloads)
- [🪟 PowerShell Scripts (Windows)](#-powershell-scripts-windows)
  - [⚙️ System Administration & Maintenance](#️-system-administration--maintenance)
  - [🖥️ Remote Access & Terminal Tools (Windows)](#️-remote-access--terminal-tools-windows)
  - [🌐 Browsers](#-browsers)
  - [🛡️ Productivity & Security](#️-productivity--security)
  - [📦 Direct Downloads](#-direct-downloads)

---

## 🐧 Bash Scripts (Linux)

### 🛠️ System Utilities & Administration

<details open>
<summary><b>Click to expand / collapse commands</b></summary>

#### Install Basic & Essential Tools + LinSSID
```bash
curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/essentials-install.sh | sed 's/\r$//' | sudo bash
sudo apt install linssid -y
```

#### All-in-One Laptop Setup (Apps, User & Hostname)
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
curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/systeminfo.sh | sudo bash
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

#### Install KVM / QEMU (Virtualization)
```bash
sudo apt update && sudo apt upgrade -y && sudo apt install qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils virt-manager -y && sudo systemctl enable --now libvirtd && sudo usermod -aG libvirt,kvm $USER
```

#### Install Wine
```bash
curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/wine-install.sh | sed 's/\r$//' | sudo bash
```

</details>

---

### 🖥️ Remote Access & Terminal Tools

<details open>
<summary><b>Click to expand / collapse commands</b></summary>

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
> **Troubleshooting Mouse & Keyboard Input (TeamViewer / AnyDesk):** If remote input stops working on GNOME, disable Wayland in `/etc/gdm3/custom.conf`:
> ```bash
> sudo nano /etc/gdm3/custom.conf
> # Uncomment or set:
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
1. Download the installer from [DWService](https://site009.dwservice.net/app/agent/4/installer/dwagent.sh).
2. Open your `Downloads` directory in a terminal and execute:
```bash
chmod +x dwagent.sh
./dwagent.sh
```

</details>

---

### 🌐 Networking & VPN

<details open>
<summary><b>Click to expand / collapse commands</b></summary>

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
> **Allow Non-Root Access:** Run `sudo visudo` and append:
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

</details>

---

### 💬 Browsers & Communication

| Application | Installation Command |
| :--- | :--- |
| **Google Chrome** | `curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/chrome-install.sh \| sed 's/\r$//' \| bash` |
| **Brave Browser** | `curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/brave-browser.sh \| sed 's/\r$//' \| sudo bash` |
| **Microsoft Teams** | `sudo snap install teams-for-linux` |
| **Telegram Desktop** | `sudo snap install telegram-desktop` |
| **Linphone** | `curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/install-linphone.sh \| sed 's/\r$//' \| sudo bash` |

---

### 💻 Development & Productivity

| Application | Installation Command |
| :--- | :--- |
| **Docker** | `curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/docker-install.sh \| sudo bash` |
| **VS Code** | `curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/vscode-install.sh \| sed 's/\r$//' \| sudo bash` |
| **LibreOffice** | `curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/libreoffice.sh \| sed 's/\r$//' \| sudo bash` |
| **WPS Office** | `curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/wps-install.sh \| sed 's/\r$//' \| sudo bash` |
| **MegaCMD** | `curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/megacmd-install.sh \| sudo bash` |
| **Antigravity** | `curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/antigravity-install.sh \| sed 's/\r$//' \| sudo bash` |

---

### 📥 Media & Downloads

| Tool | External Repository |
| :--- | :--- |
| **IDM (Linux)** | [tazihad/idm-linux](https://github.com/tazihad/idm-linux) |
| **Spotify (SpotX)** | [SpotX-Official/SpotX-Bash](https://github.com/SpotX-Official/SpotX-Bash) |

---

## 🪟 PowerShell Scripts (Windows)

> [!IMPORTANT]
> **Prerequisite:** Run PowerShell **as Administrator** and allow local/remote script execution if needed:
> ```powershell
> Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
> ```

### ⚙️ System Administration & Maintenance

<details open>
<summary><b>Click to expand / collapse commands</b></summary>

#### Check System Info
```powershell
# Minimal Overview
irm "https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/sysinfo-min.ps1" | iex

# Full Detailed Report
irm "https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/systeminfo.ps1" | iex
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

#### Allow Insecure Guest Logons (SMB)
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

</details>

---

### 🖥️ Remote Access & Terminal Tools (Windows)

| Application | PowerShell One-Liner |
| :--- | :--- |
| **AnyDesk** | `irm "https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/Install-AnyDesk.ps1" \| iex` |
| **UltraViewer** | `irm "https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/Install-UltraViewer.ps1" \| iex` |
| **RustDesk** | `irm "https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/Install-RustDesk.ps1" \| iex` |
| **TeamViewer** | `irm "https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/Install-TeamViewer.ps1" \| iex` |
| **Termius** | `irm "https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/Install-Termius.ps1" \| iex` |

---

### 🌐 Browsers

| Browser | PowerShell One-Liner |
| :--- | :--- |
| **Google Chrome** | `irm "https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/Install-Chrome.ps1" \| iex` |
| **Brave Browser** | `irm "https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/Install-Brave.ps1" \| iex` |
| **Mozilla Firefox** | `irm "https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/Install-Firefox.ps1" \| iex` |

---

### 🛡️ Productivity & Security

| Software | PowerShell One-Liner |
| :--- | :--- |
| **Microsoft 365** | `irm "https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/Install-MS365.ps1" \| iex` |
| **Quick Heal Internet Security** | `irm "https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/Install-QuickHeal.ps1" \| iex` |
| **Avast Free Antivirus** | `irm "https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/Install-Avast.ps1" \| iex` |

---

### 📦 Direct Downloads

| Software | Download Link |
| :--- | :--- |
| **Adobe Acrobat Reader DC 2019** | [Download via Mega.nz](https://mega.nz/file/0XxkwZza#wPUfE4lAoAsw9tn_0yvqgOwU2jVC8z0os91LP5-B3ks) |
| **AnyDesk 5.0.2** | [Download via Mega.nz](https://mega.nz/file/cSgFDbQA#Tj_Z-kuCVlJ3gTnAgQzd6QAdBiPBAGi41r4y1bkhrvM) |
| **Termius (Horizontal Tabs)** | [Download via Mega.nz](https://mega.nz/file/xL40mYzR#SqnzyOMaepm8yPozbZ0GFfBcJyDToxuoY7WxT0WJ9G4) |
| **Microsoft Office 2019** | [Download via Mega.nz](https://mega.nz/file/AawWAJLa#3ta2qQT3T9do6JW9tEps3xEsadB25rMy_WA0LWLymJg) |