# Bash & PowerShell Scripts

A collection of Bash and PowerShell automation scripts for system administration and software setup.

## Contents

- [Bash Scripts (Linux)](#bash-scripts-linux)
  - [System Utilities & Administration](#system-utilities--administration)
  - [Remote Access & Terminal Tools](#remote-access--terminal-tools)
  - [Networking & VPN](#networking--vpn)
  - [Browsers & Communication](#browsers--communication)
  - [Development & Productivity](#development--productivity)
  - [Media & Downloads](#media--downloads)
- [PowerShell Scripts (Windows)](#powershell-scripts-windows)
  - [System Administration & Maintenance](#system-administration--maintenance)
  - [Remote Access & Terminal Tools (Windows)](#remote-access--terminal-tools-windows)
  - [Browsers](#browsers)
  - [Productivity & Security](#productivity--security)
  - [Direct Downloads](#direct-downloads)

---

## Bash Scripts (Linux)

### System Utilities & Administration

#### Install Basic Tools
```bash
sudo apt install traceroute putty iputils-ping net-tools -y
sudo apt install linssid -y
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

#### TFTP Server Installation and Configuration
```bash
curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/tftp-server-setup.sh | sudo bash
```

#### Install KVM/QEMU (Virtualization)
```bash
sudo apt update && sudo apt upgrade -y && sudo apt install qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils virt-manager -y && sudo systemctl enable --now libvirtd && sudo usermod -aG libvirt,kvm $USER
```

#### Install Wine
```bash
curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/wine-install.sh | sed 's/\r$//' | sudo bash
```

---

### Remote Access & Terminal Tools

#### Install Termius
```bash
curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/termius-install.sh | sed 's/\r$//' | sudo bash
```

#### Install Termius Alpha (Safe Crack)
```bash
curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/termius-cracked-install.sh.sh | sed 's/\r$//' | sudo bash
```

#### Install RustDesk
```bash
curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/rustdesk-install.sh | sed 's/\r$//' | sudo bash
```

#### Install TeamViewer
```bash
curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/teamviewer-install.sh | sed 's/\r$//' | sudo bash
```

**Issue:** Mouse and keyboard input do not work.
```bash
sudo nano /etc/gdm3/custom.conf
# Set the following option:
WaylandEnable=false
```

#### Install AnyDesk
```bash
curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/anydesk-install.sh | sed 's/\r$//' | sudo bash
```

Disable Wayland if input issues occur:
```bash
sudo nano /etc/gdm3/custom.conf
# Set the following option:
WaylandEnable=false
```

#### Install MobaXterm (Requires Wine)
```bash
curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/mobaxterm-install.sh | sed 's/\r$//' | bash
```

#### Install Xshell (Requires Wine)
```bash
sudo apt install -y megatools

# Run as local user
megadl https://mega.nz/file/ZPJGhS5J#Gy0vkb7Um3NFr49NySnB0jIME6lyNEpO9C0kZApcXDQ
wine Xshell-8.0.0099.exe
```

#### Run DWService
1. Download the installer: https://site009.dwservice.net/app/agent/4/installer/dwagent.sh
2. Open the Downloads folder, right-click to open a terminal, and run:
```bash
chmod +x dwagent.sh
./dwagent.sh
```

---

### Networking & VPN

#### Install Wireshark
```bash
curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/wireshark-install.sh | sudo bash

sudo dpkg-reconfigure wireshark-common
sudo usermod -aG wireshark $USER
# Reboot PC after running the commands above
```

#### Install WireGuard
```bash
curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/wireguard-install.sh | sed 's/\r$//' | sudo bash
```

Allow permission to local users:
```bash
sudo visudo
# Add the following line:
username ALL=(ALL) NOPASSWD: /usr/bin/wg, /usr/bin/wg-quick
```

#### Install Tailscale VPN
```bash
curl -fsSL https://tailscale.com/install.sh | sh
```

#### Install NetBird VPN
```bash
curl -fsSL https://pkgs.netbird.io/install.sh | sudo bash
```

#### Install Packet Tracer
```bash
curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/install-packet-tracer.sh | sed 's/\r$//' | sudo bash
```

---

### Browsers & Communication

#### Install Google Chrome
```bash
curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/chrome-install.sh | sed 's/\r$//' | bash
```

#### Install Brave Browser
```bash
curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/brave-browser.sh | sed 's/\r$//' | sudo bash
```

#### Microsoft Teams
```bash
sudo snap install teams-for-linux
```

#### Install Telegram
```bash
sudo snap install telegram-desktop
```

#### Install Zoiper
```bash
curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/zoiper-install.sh | sed 's/\r$//' | sudo bash
```

#### Install Linphone
```bash
curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/install-linphone.sh | sed 's/\r$//' | sudo bash
```

#### Install CC-Agent
```bash
curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/cc-agent-install.sh | sed 's/\r$//' | sudo bash
```

---

### Development & Productivity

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

### Media & Downloads

#### Install IDM
- Repository: https://github.com/tazihad/idm-linux

#### Install Spotify (Crack)
- Repository: https://github.com/SpotX-Official/SpotX-Bash

---

## PowerShell Scripts (Windows)

### System Administration & Maintenance

#### PowerShell Policy Execution Bypass
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

#### Check System Info
```powershell
# Min
irm "https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/sysinfo-min.ps1" | iex

# Max
irm "https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/systeminfo.ps1" | iex
```

#### Clear Caches, Optimize Memory and Free Disk Space
```powershell
irm "https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/Clear-Caches.ps1" | iex
& ([scriptblock]::Create((irm "https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/Clear-Caches.ps1"))) -Preview -All

irm "https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/Optimize-Memory.ps1" | iex
& ([scriptblock]::Create((irm "https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/Optimize-Memory.ps1"))) -ClearClipboard

irm "https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/Free-DiskSpace.ps1" | iex
& ([scriptblock]::Create((irm "https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/Clear-Caches.ps1"))) -All
& ([scriptblock]::Create((irm "https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/Free-DiskSpace.ps1"))) -DiskCleanup -ComponentCleanup
```

#### Allow Insecure Guest Logons
Run PowerShell as Administrator:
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

### Remote Access & Terminal Tools (Windows)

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

### Browsers

#### Install Google Chrome
```powershell
irm "https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/Install-Chrome.ps1" | iex
```

#### Install Brave
```powershell
irm "https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/Install-Brave.ps1" | iex
```

#### Install Firefox Browser
```powershell
irm "https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/Install-Firefox.ps1" | iex
```

---

### Productivity & Security

#### Install Microsoft 365
```powershell
irm "https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/Install-MS365.ps1" | iex
```

#### Install Quick Heal Internet Security Essentials
```powershell
irm "https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/Install-QuickHeal.ps1" | iex
```

#### Install Avast Free Antivirus
```powershell
irm "https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/Install-Avast.ps1" | iex
```

---

### Direct Downloads

#### Download Adobe Acrobat Reader DC 2019
- https://mega.nz/file/0XxkwZza#wPUfE4lAoAsw9tn_0yvqgOwU2jVC8z0os91LP5-B3ks

#### Download AnyDesk 5.0.2
- https://mega.nz/file/cSgFDbQA#Tj_Z-kuCVlJ3gTnAgQzd6QAdBiPBAGi41r4y1bkhrvM

#### Download Termius Horizontal Tabs
- https://mega.nz/file/xL40mYzR#SqnzyOMaepm8yPozbZ0GFfBcJyDToxuoY7WxT0WJ9G4

#### Download MS Office 2019
- https://mega.nz/file/AawWAJLa#3ta2qQT3T9do6JW9tEps3xEsadB25rMy_WA0LWLymJg
