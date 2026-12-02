# client-server-architecture
In this project, I set up a Client-Server architecture using MySQL. One server runs the MySQL database, and a second server connects to it over the network.

## What is Client-Server?

The client is the computer that sends a request. The server is the computer that answers it. In this project, `mysql-client` is the client and `mysql-server` is the server.

## Step 1 – Create Two Servers

I created two Ubuntu 24.04 servers on AWS in the same network: `mysql-server` and `mysql-client`.

![Two servers](<Screenshot 2026-12-02 114402.png>)

## Step 2 – Install MySQL Server (on mysql-server)

```bash
sudo apt update
sudo apt install mysql-server -y
sudo mysql_secure_installation
```

## Step 3 – Create a User for the Client (on mysql-server)

The root user can only log in from the server itself, so I made a new user that can only log in from the client's private IP.

```sql
CREATE USER 'remote_user'@'172.31.39.123' IDENTIFIED BY 'PassWord.1';
GRANT ALL PRIVILEGES ON *.* TO 'remote_user'@'172.31.39.123' WITH GRANT OPTION;
FLUSH PRIVILEGES;
```

## Step 4 – Allow Remote Connections (on mysql-server)

By default, MySQL only accepts connections from itself. I changed `bind-address` from `127.0.0.1` to `0.0.0.0`.

```bash
sudo vi /etc/mysql/mysql.conf.d/mysqld.cnf
sudo systemctl restart mysql
```

## Step 5 – Open Port 3306

MySQL uses port 3306. I opened it only for the client's private IP (`172.31.39.123/32`), not for everyone.

![Security rules](<Screenshot 2026-12-02 120036.png>)

## Step 6 – Install MySQL Client and Connect (on mysql-client)

```bash
sudo apt install mysql-client -y
mysql -u remote_user -h 172.31.36.18 -p
SHOW DATABASES;
```

I connected from the client to the server without using SSH, and I could see the server's databases.

![Remote connection](<Screenshot 2026-12-02 120644.png>)

## Problems I Fixed

- My first login gave "Access denied" because I typed the password wrong. The connection itself was working, so the firewall and settings were correct. I typed the password again carefully and it worked.

## Changes from the Guide

- I used Ubuntu 24.04 and t3.micro instead of Ubuntu 20.04 and t2.nano.
- I created a remote user, because the guide does not show this step and the root user cannot log in from another server.

## What I Learned

- What a client and a server are
- How two servers talk using private IP addresses
- How to allow remote connections to MySQL
- How to open a port for only one IP address
- How to connect to a remote database with the mysql command
