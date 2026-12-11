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

#### Install Basic & Essential Tools
```bash
curl -sSL [https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/essentials-install.sh](https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/essentials-install.sh) | sed 's/\r$//' | sudo bash
sudo apt install linssid -y