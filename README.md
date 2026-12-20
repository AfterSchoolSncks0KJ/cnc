# CNC v2.5

## Requirements

| Component | Minimum requirement |
| --- | --- |
| Operating system | Ubuntu 24.04 or Debian 13 |
| CPU | 1 core |
| Memory | 2 GB RAM |
| Access | A user account with `sudo` privileges |
| Network | Internet access to download packages and clone the repository |

You’ll need basic Linux command-line skills.

## Quick start

### 1. Prepare the server

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install git -y
```

### 2. Clone the repository

```bash
git clone https://github.com/AfterSchoolSncks0KJ/cnc.git
cd cnc
```

## MySQL setup for Ubuntu

### 1. Install MySQL

**Ubuntu 24.04** includes [MySQL Server](https://ubuntu.com/server/docs/how-to/databases/install-mysql/) in its package repositories.

```bash
sudo apt update
sudo apt install mysql-server
sudo systemctl enable --now mysql
```

### 2. Secure MySQL and block remote logins

On Ubuntu run [`mysql_secure_installation`](https://dev.mysql.com/doc/refman/8.4/en/mysql-secure-installation.html) on the database server.

```bash
sudo mysql_secure_installation
```

When asked **Disallow root login remotely?**, enter **`Y`**. If prompted to reload the privilege tables, enter **`Y`** again. The remote login prompt only affects MySQL `root` accounts.

#### Restrict all MySQL accounts to local connections

Use these settings when all database clients run on the same host. Remote applications and backup tools will lose direct access when MySQL restarts.

Open the active MySQL server configuration file. A common location is [`/etc/mysql/mysql.conf.d/mysqld.cnf`](https://ubuntu.com/server/docs/install-and-configure-a-mysql-server/).

```bash
sudoedit /etc/mysql/mysql.conf.d/mysqld.cnf
```

Under the existing `[mysqld]` section, update or add the following settings. The first restricts [classic MySQL](https://dev.mysql.com/doc/refman/8.4/en/server-system-variables.html#sysvar_bind_address) to the local machine. The second does the same for [MySQL X Protocol](https://dev.mysql.com/doc/refman/8.4/en/x-plugin-options-system-variables.html#sysvar_mysqlx_bind_address). Omit the second line if the X Plugin is disabled.

```ini
bind-address = 127.0.0.1
mysqlx-bind-address = 127.0.0.1
```

Restart MySQL and check its listening addresses.

```bash
sudo systemctl restart mysql
sudo systemctl is-active mysql
sudo ss -ltnp | grep mysqld
```

The service should report `active`. In the **Local Address:Port** column, expect `127.0.0.1:3306` and, if enabled, `127.0.0.1:33060` on the default ports. If any MySQL listener shows `0.0.0.0`, `[::]`, `*` or a non-loopback IP address, check for other active settings before continuing.

### 3. Sign in as a database administrator

For local socket authentication, use the following command.

```bash
sudo mysql
```

If you set a MySQL root password during installation, use `mysql -u root -p` instead. Enter the password at the prompt.

### 4. Create the database and local user

Run these statements at the `mysql>` prompt. Save the [generated password](https://dev.mysql.com/doc/refman/8.0/en/password-management.html#random-password-generation) in a password manager as soon as it appears. Keep it out of Git and shell commands.

```sql
CREATE DATABASE `AURACNC`;
CREATE USER 'AURACNCUSER'@'localhost' IDENTIFIED BY 'AURACNCSECUREPASS';
GRANT ALL PRIVILEGES ON * . * TO 'AURACNC'@'localhost';
FLUSH PRIVILEGES;
exit
```
## MySQL setup for Debian

### 1. Install MySQL

On **Debian 13 (amd64)**, [`default-mysql-server`](https://packages.debian.org/trixie/default-mysql-server) installs MariaDB. For a fresh MySQL installation, add the [official MySQL APT repository](https://dev.mysql.com/doc/mysql-apt-repo-quick-guide/en/). Select **MySQL 8.4 LTS** in the setup menu and confirm with **OK**.

```bash
sudo apt update && sudo apt install -y ca-certificates curl
pkg=mysql-apt-config_0.8.40-1_all.deb
curl -fLO "https://repo.mysql.com/apt/debian/pool/mysql-apt-config/m/mysql-apt-config/$pkg" &&
sudo apt install -y "./$pkg"
```

Install MySQL. Leave the root password blank for local socket authentication, or set a strong password.

```bash
sudo apt update && sudo apt install -y mysql-server
sudo systemctl enable --now mysql
```

### 2. Secure MySQL and block remote logins

Run [`mysql_secure_installation`](https://dev.mysql.com/doc/refman/8.4/en/mysql-secure-installation.html) on the database server.

```bash
sudo mysql_secure_installation
```

Answer **`Y`** to **Disallow root login remotely?** and **Reload privilege tables now?** if prompted. The remote login setting only applies to MySQL `root` accounts.

#### Restrict all MySQL accounts to local connections

Use these settings only if all clients run on this server. Remote applications and backup tools will lose direct access when MySQL restarts.

Open the [MySQL server configuration file](https://dev.mysql.com/doc/refman/8.4/en/using-systemd.html).

```bash
sudoedit /etc/mysql/mysql.conf.d/mysqld.cnf
```

Under `[mysqld]`, update or add these settings for [classic MySQL](https://dev.mysql.com/doc/refman/8.4/en/server-system-variables.html#sysvar_bind_address) and [MySQL X Protocol](https://dev.mysql.com/doc/refman/8.4/en/x-plugin-options-system-variables.html#sysvar_mysqlx_bind_address). Omit the second line if the X Plugin is disabled.

```ini
bind-address = 127.0.0.1
mysqlx-bind-address = 127.0.0.1
```

Save the file, restart MySQL and check the listening addresses.

```bash
sudo systemctl restart mysql
sudo systemctl is-active mysql
sudo ss -ltnp | grep mysqld
```

Expect `active`. Under **Local Address:Port**, look for `127.0.0.1:3306` and, if enabled, `127.0.0.1:33060`. If you see `0.0.0.0`, `[::]`, `*` or a non-loopback address in that column, check the configuration before continuing.

### 3. Sign in as a database administrator

For local socket authentication, run the following command.

```bash
sudo mysql
```

If you set a MySQL root password, run `mysql -u root -p` instead. Enter the password when prompted.

### 4. Create the database and local user

Run these statements at the `mysql>` prompt. Save the [generated password](https://dev.mysql.com/doc/refman/8.4/en/password-management.html#random-password-generation) in a password manager immediately. Keep it out of Git and shell commands.

```sql
CREATE DATABASE `AURACNC`;
CREATE USER 'AURACNCUSER'@'localhost' IDENTIFIED BY RANDOM PASSWORD;
GRANT ALL PRIVILEGES ON `AURACNC`.* TO 'AURACNCUSER'@'localhost';
FLUSH PRIVILEGES;
exit
```
