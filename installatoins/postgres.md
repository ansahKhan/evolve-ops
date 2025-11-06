# Install PostgresSQL on ubuntu
Terminal -> dropdown -> select Ubuntu

## Steps to download and install PostgreSQL on Ubuntu 22.04:

### Update your package list

```
sudo apt update
sudo apt upgrade
```
### Install PostgreSQL:
```
sudo apt install postgresql postgresql-contrib
Check the PostgreSQL Service Status:
Check the PostgreSQL Service Status:
sudo systemctl status postgresql
```
### postgreSQL Version:
```
psql --version   
```
### check the PostgreSQL service status in Linux          
```
 sudo service postgresql status
```

### postgresql.conf
```
sudo nano /etc/postgresql/16/main/postgresql.conf

localhost    '*'
ssl = off
```

### /pg_hba.conf
```
sudo nano /etc/postgresql/16/main/pg_hba.conf
host    all       all     0.0.0.0/0         md5 
host    all       all     127.0.0.1/32      md5
 
# IPv6 local connections:
 
host    all       all     ::/0              md5
```

### Create PostgreSQL Admin User
```
sudo -i -u postgres psql
CREATE USER dbadmin WITH PASSWORD 'getgoing';
ALTER USER dbadmin WITH SUPERUSER;
```
