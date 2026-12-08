# maintenance-script

## About
This is supposed to be a project for learning more about bash and linux commands.

## Features
It currently updates packages installed through pacman(or AUR helpers if they are present on the system) and flatpak, and removes orphan packages.

## Future features
In the future, it should be an automated maintenance tool for system maintenance.

## Installation
To use the script, use the following commands:
```bash
$ curl -o maintenance-script https://raw.githubusercontent.com/mellow-daemon/maintenance-script/refs/heads/main/maintenance-script
$ chmod +x maintenance-script
```
And then run the script:

```bash
cd /path/to/script
sudo ./maintenance-script
```

# update-checker

## Features
Small script for update checking that can be called from a bar module or packaged as a systemd service to provide information on whether the system is up to date.

## Future features
I will probably add how to package it as service or add to waybar.
