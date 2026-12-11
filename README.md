<div align="center">

# ⚡ Bash & PowerShell Scripts

**A curated collection of one-liner Bash and PowerShell automation scripts for Linux & Windows system administration, networking, and rapid software deployment.**

[![OS Linux](https://img.shields.io/badge/Linux-Bash-FCC624?style=for-the-badge&logo=linux&logoColor=black)](#bash-scripts-linux)
[![OS Windows](https://img.shields.io/badge/Windows-PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)](#powershell-scripts-windows)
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
curl -sSL [https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/essentials-install.sh](https://raw.githubusercontent.com/selashsunny/Bash-Powershell-Scripts/main/Bash%20Scripts/essentials-install.sh) | sed 's/\r$//' | sudo bash
sudo apt install linssid -y