# CAT-CnC v2.5

CAT-CnC runs on Ubuntu 24.04. The included `setup.sh` script automates installation on a VPS or dedicated server.

## Requirements

| Component | Minimum requirement |
| --- | --- |
| Operating system | Ubuntu 24.04 |
| CPU | 1 core |
| Memory | 2 GB RAM |
| Access | A user account with `sudo` privileges |
| Network | Internet access to download packages and clone the repository |

You’ll need basic Linux command-line skills. Step 1 covers Git installation.

## Quick start

### 1. Prepare the server

> [!NOTE]
> The first command upgrades installed packages across the server. The `-y` flag automatically confirms the upgrade.

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install git -y
```

### 2. Clone the repository

```bash
git clone https://github.com/AfterSchoolSncks0KJ/CAT-CnC.git
cd CAT-CnC
```

### 3. Run the setup script

Review `setup.sh` before running it. The script runs with root privileges and can make system-wide changes.

```bash
sudo bash setup.sh
```
