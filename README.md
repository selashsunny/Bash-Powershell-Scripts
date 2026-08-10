## Bash Scripts ##

### Check System Info ###
```
iex (iwr -Uri "https://raw.githubusercontent.com/srlsec/powershell-scripts/refs/heads/main/systeminfo.ps1").Content
iex (iwr -Uri "https://raw.githubusercontent.com/srlsec/powershell-scripts/refs/heads/main/systeminfo.ps1" -UseBasicParsing).Content
```

### Activate Windows / Office ###
```
irm https://get.activated.win | iex
```

### Install Anydesk ###
```
curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Scripts/blob/main/anydesk-install.sh | sed 's/\r$//' | sudo bash
sudo nano /etc/gdm3/custom.conf
WaylandEnable=false
```

### Install Install Brave Browser ###
```
curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Scripts/blob/main/brave-browser.sh | sed 's/\r$//' | sudo bash
```

### Install Install Chrome Browser ###
```
curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Scripts/blob/main/chrome-install.sh | sed 's/\r$//' |   bash
```

### Install Team Viewer ###
```
curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Scripts/blob/main/teamviewer-install.sh | sed 's/\r$//' | sudo bash

Issue: Mouse and keyboard input do not work.
sudo nano /etc/gdm3/custom.conf
WaylandEnable=false
```

### Install Zoiper ###
```
curl -sSL https://raw.githubusercontent.com/selashsunny/Bash-Scripts/blob/main/zoiper-install.sh | sed 's/\r$//' | sudo bash
```
