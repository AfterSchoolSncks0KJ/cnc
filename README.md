# Git and MySQL on Ubuntu and Debian

Clone GitHub’s [Hello World example](https://github.com/octocat/Hello-World), create a local MySQL database and check the new user's access by reading a sample row.

## Requirements

- A brain
- Basic Linux command-line knowledge
- A VPS or dedicated server with at least **1 CPU core** and **2 GB RAM**
- A fresh installation of Ubuntu 24.04 or a Debian release supported by MySQL
- Bash, `sudo` privileges and an internet connection

Run one block at a time in the same terminal. Stop if a command fails.

## 1. Install Git and clone the example

```bash
sudo apt update &&
sudo apt install -y git curl ca-certificates &&
git clone https://github.com/octocat/Hello-World.git &&
cd Hello-World &&
cat README
```

## 2. Install MySQL

Choose **one** of the following blocks. If you already have MySQL 8.0.18 or later, skip to step 3. Use a fresh machine for this tutorial if you already have MariaDB or another database server installed.

### Ubuntu 24.04

Install [MySQL from Ubuntu’s repositories](https://ubuntu.com/server/docs/how-to/databases/install-mysql/).

```bash
sudo apt install -y mysql-server &&
sudo systemctl enable --now mysql
```

### Debian

[Debian 13’s default MySQL package](https://packages.debian.org/trixie/default-mysql-server) installs MariaDB. This example uses the [official MySQL APT repository](https://dev.mysql.com/downloads/repo/apt/). Select **MySQL 8.4 LTS** in the package dialog and confirm with **OK**. If prompted for a MySQL root password, leave it blank to use [local socket authentication](https://dev.mysql.com/doc/mysql-apt-repo-quick-guide/en/).

```bash
(
  cd "$(mktemp -d)" &&
  curl -fL -o mysql-apt-config.deb https://dev.mysql.com/get/mysql-apt-config_0.8.40-1_all.deb &&
  sudo apt install ./mysql-apt-config.deb &&
  sudo apt update &&
  sudo apt install mysql-server &&
  sudo systemctl enable --now mysql
)
```

## 3. Block remote MySQL logins

Run the [security wizard](https://dev.mysql.com/doc/refman/8.4/en/mysql-secure-installation.html) on either distribution.

```bash
sudo mysql_secure_installation
```

Answer **Y** to **Disallow root login remotely?** and **Reload privilege tables now?** if asked. On a fresh installation, also answer **Y** to remove anonymous accounts and the test database.

The remote login question covers the root account. For a local-only tutorial server, bind both [classic MySQL](https://dev.mysql.com/doc/refman/8.4/en/server-system-variables.html#sysvar_bind_address) and [X Protocol](https://dev.mysql.com/doc/refman/8.4/en/x-plugin-options-system-variables.html#sysvar_mysqlx_bind_address) to loopback. This disconnects remote clients. The block assumes the package loads `/etc/mysql/mysql.conf.d/` and refuses to overwrite an existing file.

```bash
sudo sh -C -c 'cat > /etc/mysql/mysql.conf.d/90-local-only.cnf' <<'MYSQL_CONFIG'
[mysqld]
bind-address = 127.0.0.1
loose-mysqlx-bind-address = 127.0.0.1
MYSQL_CONFIG
```

```bash
sudo mysqld --validate-config --user=mysql &&
sudo systemctl restart mysql &&
sudo systemctl is-active mysql &&
sudo ss -ltnp | grep mysqld
```

Check for `active` and `127.0.0.1:3306` in the **Local Address:Port** column. If X Protocol is enabled, expect `127.0.0.1:33060` too. Stop if any MySQL listener shows a wildcard or a non-loopback address.

## 4. Create a database and a local user

Paste this block into Bash once. It creates a database named `tutorial`, adds a greeting and gives `reader` permission to read that table. Save the [generated password](https://dev.mysql.com/doc/refman/8.0/en/password-management.html#random-password-generation) in a password manager when it appears.

```bash
sudo mysql --table <<'SQL'
CREATE DATABASE tutorial CHARACTER SET utf8mb4;
CREATE TABLE tutorial.greetings (message VARCHAR(100) NOT NULL);
INSERT INTO tutorial.greetings VALUES ('Hello World!');
CREATE USER 'reader'@'localhost' IDENTIFIED BY RANDOM PASSWORD;
GRANT SELECT ON tutorial.greetings TO 'reader'@'localhost';
SQL
```

## 5. Test the login

Enter the generated password when prompted.

```bash
mysql -u reader -p -D tutorial -e "SELECT CURRENT_USER(), DATABASE(), message FROM greetings;"
```

The result should show `reader@localhost`, `tutorial` and `Hello World!`.
