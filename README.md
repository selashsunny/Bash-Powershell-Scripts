# Bash & PowerShell Scripts for Sys Admins

A collection of automation, installation, and system administration scripts for Linux ([Bash Scripts](https://github.com/selashsunny/Bash-Powershell-Scripts/tree/main/Bash%20Scripts)) and Windows ([PowerShell Scripts](https://github.com/selashsunny/Bash-Powershell-Scripts/tree/main/Powershell%20Scripts)).

## Table of Contents
- [Bash Scripts (Linux)](#bash-scripts-linux)
  - [System & Networking](#system--networking)
  - [Remote Access & VPN](#remote-access--vpn)
  - [Browsers & Communication](#browsers--communication)
  - [Development, Office & Utilities](#development-office--utilities)
- [PowerShell Scripts (Windows)](#powershell-scripts-windows)
  - [Prerequisites & System Maintenance](#prerequisites--system-maintenance)
  - [Remote Access](#remote-access)
  - [Browsers, Security & Apps](#browsers-security--apps)
  - [Windows Licensing & Direct Downloads](#windows-licensing--direct-downloads)

---

## Bash Scripts (Linux)

### System & Networking

#### Install Basic Tools
```bash
sudo apt install traceroute putty iputils-ping net-tools -y
sudo apt install linssid -y
```

#### Check System Information
```bash
curl -sSL [https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/systeminfo.sh](https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/systeminfo.sh) | sudo bash
```

#### Allow IP Change Permission to Users
```bash
wget [https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/net-permission.sh](https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/net-permission.sh)
```

#### Create Dial-up Profile
```bash
wget [https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/dialup-create.sh](https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/dialup-create.sh)
```

#### TFTP Server Installation and Configuration
```bash
curl -sSL [https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/tftp-server-setup.sh](https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/tftp-server-setup.sh) | sudo bash
```

#### Install Wireshark
```bash
curl -sSL [https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/wireshark-install.sh](https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/wireshark-install.sh) | sudo bash
```
Post-install permissions (reboot required after running):
```bash
sudo dpkg-reconfigure wireshark-common
sudo usermod -aG wireshark $USER
sudo reboot
```

#### Install Packet Tracer
```bash
curl -sSL [https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/install-packet-tracer.sh](https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/install-packet-tracer.sh) | sed 's/\r$//' | sudo bash
```

#### Install KVM/QEMU (Virtualization)
```bash
sudo apt update && sudo apt upgrade -y && sudo apt install qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils virt-manager -y && sudo systemctl enable --now libvirtd && sudo usermod -aG libvirt,kvm $USER
```

---

### Remote Access & VPN

#### Install Termius
```bash
curl -sSL [https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/termius-install.sh](https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/termius-install.sh) | sed 's/\r$//' | sudo bash
```

#### Install Termius Alpha (Safe Crack)
```bash
curl -sSL [https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/termius-cracked-install.sh.sh](https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/termius-cracked-install.sh.sh) | sed 's/\r$//' | sudo bash
```

#### Install RustDesk
```bash
curl -sSL [https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/rustdesk-install.sh](https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/rustdesk-install.sh) | sed 's/\r$//' | sudo bash
```

#### Install TeamViewer
```bash
curl -sSL [https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/teamviewer-install.sh](https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/teamviewer-install.sh) | sed 's/\r$//' | sudo bash
```
> **Fix for mouse/keyboard input not working:** Edit `/etc/gdm3/custom.conf` (`sudo nano /etc/gdm3/custom.conf`) and set `WaylandEnable=false`.

#### Install AnyDesk
```bash
curl -sSL [https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/anydesk-install.sh](https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/anydesk-install.sh) | sed 's/\r$//' | sudo bash
```
> **Wayland fix:** Edit `/etc/gdm3/custom.conf` (`sudo nano /etc/gdm3/custom.conf`) and set `WaylandEnable=false`.

#### Run DWService
Download installer: https://site009.dwservice.net/app/agent/4/installer/dwagent.sh

Open the `Downloads` folder in terminal and run:
```bash
chmod +x dwagent.sh
./dwagent.sh
```

#### Install WireGuard
```bash
curl -sSL [https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/wireguard-install.sh](https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/wireguard-install.sh) | sed 's/\r$//' | sudo bash
```
Allow permission to local users via `sudo visudo`:
```text
username ALL=(ALL) NOPASSWD: /usr/bin/wg, /usr/bin/wg-quick
```

#### Install Tailscale VPN
```bash
curl -fsSL [https://tailscale.com/install.sh](https://tailscale.com/install.sh) | sh
```

#### Install NetBird VPN
```bash
curl -fsSL [https://pkgs.netbird.io/install.sh](https://pkgs.netbird.io/install.sh) | sudo bash
```

#### Install MobaXterm (Requires Wine)
```bash
curl -sSL [https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/mobaxterm-install.sh](https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/mobaxterm-install.sh) | sed 's/\r$//' | bash
```

#### Install Xshell (Requires Wine)
```bash
sudo apt install -y megatools
```
Run as local user:
```bash
megadl [https://mega.nz/file/ZPJGhS5J#Gy0vkb7Um3NFr49NySnB0jIME6lyNEpO9C0kZApcXDQ](https://mega.nz/file/ZPJGhS5J#Gy0vkb7Um3NFr49NySnB0jIME6lyNEpO9C0kZApcXDQ)
wine Xshell-8.0.0099.exe
```

---

### Browsers & Communication

#### Install Google Chrome
```bash
curl -sSL [https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/chrome-install.sh](https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/chrome-install.sh) | sed 's/\r$//' | bash
```

#### Install Brave Browser
```bash
curl -sSL [https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/brave-browser.sh](https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/brave-browser.sh) | sed 's/\r$//' | sudo bash
```

#### Install Microsoft Teams
```bash
sudo snap install teams-for-linux
```

#### Install Telegram
```bash
sudo snap install telegram-desktop
```

#### Install Zoiper
```bash
curl -sSL [https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/zoiper-install.sh](https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/zoiper-install.sh) | sed 's/\r$//' | sudo bash
```

#### Install Linphone
```bash
curl -sSL [https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/install-linphone.sh](https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/install-linphone.sh) | sed 's/\r$//' | sudo bash
```

#### Install CC-Agent
```bash
curl -sSL [https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/cc-agent-install.sh](https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/cc-agent-install.sh) | sed 's/\r$//' | sudo bash
```

---

### Development, Office & Utilities

#### Install Docker
```bash
curl -sSL [https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/docker-install.sh](https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/docker-install.sh) | sudo bash
```

#### Install VS Code
```bash
curl -sSL [https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/vscode-install.sh](https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/vscode-install.sh) | sed 's/\r$//' | sudo bash
```

#### Install Antigravity
```bash
curl -sSL [https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/antigravity-install.sh](https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/antigravity-install.sh) | sed 's/\r$//' | sudo bash
```

#### Install Wine
```bash
curl -sSL [https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/wine-install.sh](https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/wine-install.sh) | sed 's/\r$//' | sudo bash
```

#### Install LibreOffice
```bash
curl -sSL [https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/libreoffice.sh](https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/libreoffice.sh) | sed 's/\r$//' | sudo bash
```

#### Install WPS Office
```bash
curl -sSL [https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/wps-install.sh](https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/wps-install.sh) | sed 's/\r$//' | sudo bash
```

#### Install MegaCMD
```bash
curl -sSL [https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/megacmd-install.sh](https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/megacmd-install.sh) | sudo bash
```

#### Install IDM (Linux)
- Repository: https://github.com/tazihad/idm-linux

#### Install Spotify (Crack)
- Repository: https://github.com/SpotX-Official/SpotX-Bash

---

## PowerShell Scripts (Windows)

### Prerequisites & System Maintenance

#### PowerShell Execution Policy Bypass
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

#### Check System Info
```powershell
# Minimal
iex (iwr -Uri "[https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/scripts/sysinfo-min.ps1](https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/scripts/sysinfo-min.ps1)").Content

# Full
iex (iwr -Uri "[https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/systeminfo.ps1](https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/systeminfo.ps1)").Content

# Full (Legacy / Basic Parsing)
iex (iwr -Uri "[https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/systeminfo.ps1](https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/systeminfo.ps1)" -UseBasicParsing).Content
```

#### Clear Caches, Optimize Memory and Free Disk Space
```powershell
# Clear Caches
irm [https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/scripts/Clear-Caches.ps1](https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/scripts/Clear-Caches.ps1) | iex
& ([scriptblock]::Create((irm [https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/scripts/Clear-Caches.ps1](https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/scripts/Clear-Caches.ps1)))) -Preview -All
& ([scriptblock]::Create((irm [https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/scripts/Clear-Caches.ps1](https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/scripts/Clear-Caches.ps1)))) -All

# Optimize Memory
irm [https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/scripts/Optimize-Memory.ps1](https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/scripts/Optimize-Memory.ps1) | iex
& ([scriptblock]::Create((irm [https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/scripts/Optimize-Memory.ps1](https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/scripts/Optimize-Memory.ps1)))) -ClearClipboard

# Free Disk Space
irm [https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/scripts/Free-DiskSpace.ps1](https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/scripts/Free-DiskSpace.ps1) | iex
& ([scriptblock]::Create((irm [https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/scripts/Free-DiskSpace.ps1](https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/scripts/Free-DiskSpace.ps1)))) -DiskCleanup -ComponentCleanup
```

#### Allow Insecure Guest Logons (Run as Administrator)
```powershell
Set-SmbClientConfiguration -EnableInsecureGuestLogons $true -Force
Set-SmbClientConfiguration -RequireSecuritySignature $false -Force
Set-SmbServerConfiguration -RequireSecuritySignature $false -Force
```

---

### Remote Access

#### Install AnyDesk
```powershell
iex (iwr -Uri "[https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/scripts/Install-AnyDesk.ps1](https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/scripts/Install-AnyDesk.ps1)").Content
```

#### Install UltraViewer
```powershell
iex (iwr -Uri "[https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/scripts/Install-UltraViewer.ps1](https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/scripts/Install-UltraViewer.ps1)").Content
```

#### Install RustDesk
```powershell
iex (iwr -Uri "[https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/scripts/Install-RustDesk.ps1](https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/scripts/Install-RustDesk.ps1)").Content
```

#### Install TeamViewer
```powershell
iex (iwr -Uri "[https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/scripts/Install-TeamViewer.ps1](https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/scripts/Install-TeamViewer.ps1)").Content
```

#### Install Termius
```powershell
iex (iwr -Uri "[https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/scripts/Install-Termius.ps1](https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/scripts/Install-Termius.ps1)").Content
```

---

### Browsers, Security & Apps

#### Install MS365
```powershell
iex (iwr -Uri "[https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/scripts/Install-MS365.ps1](https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/scripts/Install-MS365.ps1)").Content
```

#### Install Google Chrome
```powershell
iex (iwr -Uri "[https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/scripts/Install-Chrome.ps1](https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/scripts/Install-Chrome.ps1)").Content
```

#### Install Brave
```powershell
iex (iwr -Uri "[https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/scripts/Install-Brave.ps1](https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/scripts/Install-Brave.ps1)").Content
```

#### Install Firefox Browser
```powershell
iex (iwr -Uri "[https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/scripts/Install-Firefox.ps1](https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/scripts/Install-Firefox.ps1)").Content
```

#### Install Quick Heal Internet Security Essentials
```powershell
iex (iwr -Uri "[https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/scripts/Install-QuickHeal.ps1](https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/scripts/Install-QuickHeal.ps1)").Content
```

#### Install Avast Free Antivirus
```powershell
iex (iwr -Uri "[https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/scripts/Install-Avast.ps1](https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/scripts/Install-Avast.ps1)").Content
```

---

### Windows Licensing & Direct Downloads

#### Activate Windows / Office
```powershell
irm [https://get.activated.win](https://get.activated.win) | iex
```

#### Check Windows License
```powershell
iex (iwr -Uri "[https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/scripts/activation-check.ps1](https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Powershell%20Scripts/scripts/activation-check.ps1)").Content
```

#### Direct Downloads (MEGA)
- **Adobe Acrobat Reader DC 2019:** https://mega.nz/file/0XxkwZza#wPUfE4lAoAsw9tn_0yvqgOwU2jVC8z0os91LP5-B3ks
- **AnyDesk 5.0.2:** https://mega.nz/file/cSgFDbQA#Tj_Z-kuCVlJ3gTnAgQzd6QAdBiPBAGi41r4y1bkhrvM
- **Termius Horizontal Tabs:** https://mega.nz/file/xL40mYzR#SqnzyOMaepm8yPozbZ0GFfBcJyDToxuoY7WxT0WJ9G4
- **MS Office 2019:** https://mega.nz/file/AawWAJLa#3ta2qQT3T9do6JW9tEps3xEsadB25rMy_WA0LWLymJg