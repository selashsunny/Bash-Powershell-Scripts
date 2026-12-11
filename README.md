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