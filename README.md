# Kali Terminal Autostart update,upgrade,clean,remove example

This repo contains an example autostart `.desktop` file for Kali Linux (Xfce).

⚠️ **Warning:** The included file runs `sudo apt update && sudo apt full-upgrade -y` at login.  
Do **not** use this blindly — review and edit before sharing or running.

**Usage**
```bash
cp terminal.desktop ~/.config/autostart/
