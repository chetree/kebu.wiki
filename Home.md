Here’s your GitHub Wiki content recreated in **Markdown format** with proper structure, grammar, and links. This version is optimized for GitHub Wiki:

---

# Welcome to the Kebu Wiki!

## 1. Platform Installation

### Installing ThingsBoard CE on Ubuntu/Debian-Based Server
The platform we are developing is based on a hard fork of the open-source ThingsBoard CE, with additional customizations to fit our needs. Please refer to the setup instructions in the section below.

---

## Table of Contents
- [Prerequisites](#prerequisites)
- [Step 1. Install Java 17 (OpenJDK)](#step-1-install-java-17-openjdk)
- [Step 2. ThingsBoard Service Installation](#step-2-thingsboard-service-installation)
- [Step 3. Configure ThingsBoard Database](#step-3-configure-thingsboard-database)
- [Step 4. Choose ThingsBoard Queue Service](#step-4-choose-thingsboard-queue-service)
- [Step 5. [Optional] Memory Update for Slow Machines (4GB of RAM)](#step-5-optional-memory-update-for-slow-machines-4gb-of-ram)
- [Step 6. Run Installation Script](#step-6-run-installation-script)
- [Step 7. Start ThingsBoard Service](#step-7-start-thingsboard-service)
- [Post-Installation Steps](#post-installation-steps)
- [Troubleshooting](#troubleshooting)
- [Next Steps](#next-steps)

---

## Prerequisites
This guide describes how to install ThingsBoard on Ubuntu 20.04 LTS / 22.04 LTS / 24.04 LTS. Hardware requirements depend on the chosen database and the number of devices connected to the system. To run ThingsBoard and PostgreSQL on a single machine, you will need at least 4GB of RAM. To run ThingsBoard and Cassandra on a single machine, you will need at least 8GB of RAM.

---

## Step 1. Install Java 17 (OpenJDK)
ThingsBoard runs on Java 17. Follow these instructions to install OpenJDK 17:

```bash
sudo apt update
sudo apt install openjdk-17-jdk
```

After installation, configure your operating system to use OpenJDK 17 by default:

```bash
sudo update-alternatives --config java
```

Verify the installation with the following command:

```bash
java -version
```

Expected output:

```
openjdk version "17.x.xx"
OpenJDK Runtime Environment (...)
OpenJDK 64-Bit Server VM (...)
```

---

## Step 2. kebu_platform Service Installation
1. Download the installation package:  
   [Download Installer File](https://github.com/chetree/kebu/releases/download/Delivery_v3.9.1/kebu_platform.deb)

2. Install kebu_platform as a service:

```bash
sudo dpkg -i kebu_platform.deb
```

---

## Step 3. Configure ThingsBoard Database

### PostgreSQL Installation
To install PostgreSQL, follow these steps:

```bash
# Automated repository configuration:
sudo apt install -y postgresql-common
sudo /usr/share/postgresql-common/pgdg/apt.postgresql.org.sh

# Install and launch the PostgreSQL service:
sudo apt update
sudo apt -y install postgresql-16
sudo service postgresql start
```

### Set PostgreSQL Password
1. Switch to the `postgres` user:

```bash
sudo -i -u postgres
```

2. Set a password for the `postgres` user:

```bash
psql -c "ALTER USER postgres WITH PASSWORD 'your_password';"
```

3. Create the ThingsBoard database:

```bash
createdb thingsboard
```

### ThingsBoard Configuration
Edit the ThingsBoard configuration file:

```bash
sudo nano /etc/thingsboard/conf/thingsboard.conf
```

Add the following lines, replacing `PUT_YOUR_POSTGRESQL_PASSWORD_HERE` with your PostgreSQL password:

```bash
# DB Configuration
export DATABASE_TS_TYPE=sql
export SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/thingsboard
export SPRING_DATASOURCE_USERNAME=postgres
export SPRING_DATASOURCE_PASSWORD=PUT_YOUR_POSTGRESQL_PASSWORD_HERE
export SQL_POSTGRES_TS_KV_PARTITIONING=MONTHS
```

---

## Step 5. [Optional] Memory Update for Slow Machines (4GB of RAM)
Edit the ThingsBoard configuration file:

```bash
sudo nano /etc/thingsboard/conf/thingsboard.conf
```

Add the following lines to limit memory usage:

```bash
# Update ThingsBoard memory usage and restrict it to 2GB
export JAVA_OPTS="$JAVA_OPTS -Xms2G -Xmx2G"
```

Adjust these parameters based on your server resources. Allocate at least 2GB of RAM, or more if additional resources are available.

---

## Step 6. Run Installation Script
After installing ThingsBoard and configuring the database, run the installation script:

```bash
# --loadDemo option will load demo data: users, devices, assets, rules, widgets.
sudo /usr/share/thingsboard/bin/install/install.sh --loadDemo
```

---

## Step 7. Start ThingsBoard Service
Start the ThingsBoard service with the following command:

```bash
sudo service thingsboard start
```

Once started, you can access the Web UI using the following link:  
`http://localhost:8080`

### Default Credentials (if `--loadDemo` was used):
- **System Administrator**: `sysadmin@thingsboard.org` / `sysadmin`
- **Tenant Administrator**: `tenant@thingsboard.org` / `tenant`
- **Customer User**: `customer@thingsboard.org` / `customer`

You can change passwords for each account on the account profile page.

---
