# CAT-CnC v2.5

CAT-CnC runs on Ubuntu 24.04. The included `setup.sh` script automates installation on a VPS or dedicated server.

For database setup only, go to [Manual MySQL setup for Ubuntu and Debian](#manual-mysql-setup-for-ubuntu-and-debian). The full installer targets Ubuntu 24.04.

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
git clone https://github.com/AfterSchoolSncks0KJ/cnc.git
cd cnc
```

### 3. Review the Ubuntu installer

> [!WARNING]
> Review `setup.sh` before running it. The script changes MySQL root authentication, grants global database privileges and makes files writable by everyone with `chmod 777 *`.

The installer already creates the database and user. Running it after the manual steps below would expand the account's privileges. It also requests [`mysql_native_password`](https://dev.mysql.com/doc/refman/8.4/en/native-pluggable-authentication.html), which MySQL 8.4 disables by default and MySQL 9.0 removes.

## Manual MySQL setup for Ubuntu and Debian

These steps restrict MySQL to local connections and create an empty `AURACNC` database with a local account named `AURACNC-USER`. If MySQL is already running, skip to step 2.

### 1. Install MySQL

**Ubuntu 24.04** includes [MySQL Server](https://ubuntu.com/server/docs/how-to/databases/install-mysql/) in its package repositories.

```bash
sudo apt update
sudo apt install mysql-server
sudo systemctl enable --now mysql
```

**Debian** users should check the database package first. On [Debian 13](https://packages.debian.org/trixie/default-mysql-server), `default-mysql-server` installs MariaDB. The SQL below uses MySQL's password generator and requires MySQL 8.0.18 or later.

On a fresh Debian system, download the [MySQL APT configuration package](https://dev.mysql.com/downloads/repo/apt/) for your supported release. In the download directory, run the following command with the actual filename in place of `<version>`.

```bash
sudo dpkg -i 'mysql-apt-config_<version>_all.deb'
```

Select MySQL 8.4 LTS if available, confirm the selection, then install the server. If another database server is already installed, review the [MySQL APT guide](https://dev.mysql.com/doc/mysql-apt-repo-quick-guide/en/) before changing packages.

```bash
sudo apt update
sudo apt install mysql-server
sudo systemctl enable --now mysql
```

### 2. Secure MySQL and block remote logins

On Ubuntu and Debian, run [`mysql_secure_installation`](https://dev.mysql.com/doc/refman/8.4/en/mysql-secure-installation.html) on the database server.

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
CREATE DATABASE IF NOT EXISTS `AURACNC` CHARACTER SET utf8mb4;
CREATE USER 'AURACNC-USER'@'localhost' IDENTIFIED BY RANDOM PASSWORD;
```

If the account already exists, stop here and inspect its permissions with `SHOW GRANTS FOR 'AURACNC-USER'@'localhost';`. Adding a narrower grant does not remove earlier global privileges.

### 5. Limit access to this database

For the newly created user, grant permission to read and modify rows in `AURACNC`. These [database privileges](https://dev.mysql.com/doc/refman/8.4/en/creating-accounts.html) do not allow table creation or schema changes. Use a separate administrator account for migrations.

```sql
GRANT SELECT, INSERT, UPDATE, DELETE
  ON `AURACNC`.* TO 'AURACNC-USER'@'localhost';
EXIT;
```

### 6. Verify the login and permissions

Back in the terminal, run the following command and enter the generated password when prompted.

```bash
mysql -u AURACNC-USER -p -D AURACNC -e "SELECT CURRENT_USER(), DATABASE(); SHOW GRANTS;"
```

Check that the result shows `AURACNC-USER@localhost` and `AURACNC`. The four data privileges should apply only to tables in `AURACNC`. A separate `USAGE ON *.*` entry grants no global privileges.
