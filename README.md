# Automatic Security Updates for Debian

This repository provides a simple shell script to enable and configure **unattended security and system updates** on Debian-based systems.  
The script installs the required packages, configures APT repositories, and ensures critical updates are applied automatically with minimal manual intervention.

---

## Overview

Keeping servers up to date is essential for security and stability. This script automates the setup of Debian’s `unattended-upgrades` mechanism to ensure timely installation of security updates and optional system updates.

It is designed to be **safe, idempotent, and easy to audit**, making it suitable for both personal servers and production environments.

---

## Features

- Installs and configures:
  - `unattended-upgrades`
  - `apt-listchanges`
- Enables automatic updates for:
  - Debian security repositories
  - Stable release updates
  - Backports (optional)
- Updates and standardizes APT configuration files
- Performs a dry run to validate `unattended-upgrades` configuration
- Requires minimal user interaction

---

## Supported Systems

- Debian 10 (Buster) or newer
- Root access or a user with **sudo** privileges

---

## Usage

### 1. Clone the repository

```bash
git clone https://github.com/dey-d/Auto-Update-Debian.git
cd Auto-Update-Debian
```

### 2. Make the script executable

```bash
chmod +x auto-update.sh
```

### 3. Run the script

```bash
sudo ./auto-update.sh
```

## Configuration Changes

The script modifies the following files:

### `/etc/apt/apt.conf.d/50unattended-upgrades`

- Enables unattended upgrades for:
  - Debian security updates
  - Stable release updates
  - Optional backports
- Ensures relevant repository entries are uncommented and active

### `/etc/apt/apt.conf.d/20auto-upgrades`

- Replaces default content with explicit settings to:
  - Enable periodic package list updates
  - Enable unattended upgrades

---

## Verification

After running the script, you can manually verify the configuration:

```bash
sudo unattended-upgrades --dry-run --debug
```

You can also check logs at:

```text
/var/log/unattended-upgrades/
```

---

## Safety Notes

- This script **does not reboot the system automatically**
- Only officially supported Debian repositories are enabled
- Configuration changes are limited to standard APT unattended-upgrades files

