# MySQL security on Ubuntu and Debian

Use this guide on an existing MySQL 8.0 or 8.4 server when every database client runs on the same host. It covers remote root logins, network access for all accounts and a final check of the active listeners.

> [!IMPORTANT]
> Restarting MySQL interrupts active connections. Restricting it to the local machine also disconnects remote applications, replicas and backup clients. Confirm that you have local administrator access before continuing.

Run each block in Bash on the database server. Stop if a command fails.

## 1. Check the server and configuration directory

```bash
mysql --version
sudo systemctl is-active mysql
sudo ss -ltnp | grep mysqld
sudo grep -E '^[[:space:]]*!includedir[[:space:]]+/etc/mysql/mysql\.conf\.d/?[[:space:]]*$' /etc/mysql/my.cnf
```

Continue if the service reports `active` and the last command prints the include directory. These instructions assume the standard MySQL package layout. If the version mentions MariaDB or the include directory is missing, stop here.

## 2. Disable remote root logins

Run the [MySQL security utility](https://dev.mysql.com/doc/refman/8.4/en/mysql-secure-installation.html) and authenticate when prompted.

```bash
sudo mysql_secure_installation
```

The prompts vary by version. For a server with no dependencies on anonymous accounts or the test database, use these answers when prompted.

| Prompt | Answer |
| --- | --- |
| Remove anonymous users? | Y |
| Disallow root login remotely? | **Y** |
| Remove test database and access to it? | Y, only if the database is disposable |
| Reload privilege tables now? | Y |

The remote login question applies only to MySQL `root`. Complete step 3 to restrict direct network access for other accounts too.

## 3. Restrict MySQL to the local machine

This block creates a separate configuration file for [classic MySQL](https://dev.mysql.com/doc/refman/8.4/en/server-system-variables.html#sysvar_bind_address) and the [X Protocol](https://dev.mysql.com/doc/refman/8.4/en/x-plugin-options-system-variables.html#sysvar_mysqlx_bind_address). It stops if the file already exists. The `loose-` prefix allows MySQL to ignore the X Protocol option if the plugin is absent.

```bash
sudo sh -C -c 'cat > /etc/mysql/mysql.conf.d/90-local-only.cnf' <<'MYSQL_CONFIG'
[mysqld]
bind-address = 127.0.0.1
loose-mysqlx-bind-address = 127.0.0.1
MYSQL_CONFIG
```

[Validate the configuration](https://dev.mysql.com/doc/refman/8.4/en/server-configuration-validation.html) before restarting the service.

```bash
sudo mysqld --validate-config --user=mysql &&
sudo systemctl restart mysql &&
sudo systemctl is-active mysql
```

## 4. Verify the result

```bash
sudo ss -ltnp | grep mysqld
```

Check the **Local Address:Port** column for every MySQL listener. The peer address column can still show a wildcard.

| Local address | Meaning |
| --- | --- |
| `127.0.0.1:3306` | Classic MySQL is listening locally on its default port. |
| `127.0.0.1:33060` | X Protocol is listening locally on its default port, if enabled. |
| `0.0.0.0`, `[::]`, `*` or any non-loopback IP | A listener may accept external connections. Check the active configuration before relying on the restriction. |

If there is no output, confirm that MySQL is active and check the service log. An empty result alone does not confirm that the change worked.

```bash
sudo systemctl is-active mysql
sudo journalctl -u mysql -n 30 --no-pager
```

## Recovery if validation or restart fails

Only use this block if step 3 created the file during this session. It moves the new file out of the active configuration and restores the previous network settings, which may allow remote connections again.

```bash
sudo mv -n /etc/mysql/mysql.conf.d/90-local-only.cnf /etc/mysql/mysql.conf.d/90-local-only.cnf.disabled &&
sudo mysqld --validate-config --user=mysql &&
sudo systemctl restart mysql &&
sudo systemctl is-active mysql
```
