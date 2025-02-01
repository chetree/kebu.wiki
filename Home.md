# Welcome to the kebu wiki!

## 1. Platform Installation
The platform we are developing is based on a hard fork of the open-source ThingsBoard CE, with additional customizations to fit our needs. Please refer to the setup instructions in this [guide](https://thingsboard.io/docs/user-guide/install/ubuntu/) or in the section below

### Installing ThingsBoard CE on Ubuntu / Debian base Server
*   Prerequisites
*   Step 1. Install Java 17 (OpenJDK)
*   Step 2. ThingsBoard service installation
*   Step 3. Configure ThingsBoard database
*   Step 4. Choose ThingsBoard queue service
*   [Step 5. \[Optional\] Memory update for slow machines (4GB of RAM)](#step-5-optional-memory-update-for-slow-machines-4gb-of-ram)
*   Step 6. Run installation script
*   Step 7. Start ThingsBoard service
*   Post-installation steps
*   Troubleshooting
*   Next steps

### Prerequisites

This guide describes how to install ThingsBoard on Ubuntu 20.04 LTS / 22.04 LTS / 24.04 LTS. Hardware requirements depend on chosen database and amount of devices connected to the system. To run ThingsBoard and PostgreSQL on a single machine you will need at least 4Gb of RAM. To run ThingsBoard and Cassandra on a single machine you will need at least 8Gb of RAM.

### Step 1. Install Java 17 (OpenJDK)

ThingsBoard service is running on Java 17. Follow this instructions to install OpenJDK 17:

```
sudo apt update
sudo apt install openjdk-17-jdk

```

Please don’t forget to configure your operating system to use OpenJDK 17 by default. You can configure which version is the default using the following command:

```
sudo update-alternatives --config java

```

You can check the installation using the following command:
Expected command output is:

```
openjdk version "17.x.xx" 
OpenJDK Runtime Environment (...)
OpenJDK 64-Bit Server VM (...)
```

### Step 2. ThingsBoard service installation

Download installation package.

```
[Download File](https://raw.githubusercontent.com/username/repo/branch/path/to/file.ext)

```

Install ThingsBoard as a service

```
sudo dpkg -i thingsboard-3.9.deb

```

### Step 3. Configure ThingsBoard database

##### PostgreSQL Installation

The following instructions will help you install **PostgreSQL**:

```
# Automated repository configuration:
sudo apt install -y postgresql-common
sudo /usr/share/postgresql-common/pgdg/apt.postgresql.org.sh

# install and launch the postgresql service:
sudo apt update
sudo apt -y install postgresql-16
sudo service postgresql start

```

Once **PostgreSQL** is installed, you may want to create a new user or set the password for the main user. The following instructions will help you to set the **password** for the main **PostgreSQL** user.

To switch your current user context to the postgres user, execute the following script:

To interact with the **PostgreSQL** database, enter:

You will connect to the database as the **main** PostgreSQL user. To set the password, enter the following command after **postgres=#** :

Enter and confirm the password. Then, press **“Ctrl+D”** to return to the main user console.

Then, connect to the “postgres” database as the “postgres” user:

```
psql -U postgres -d postgres -h 127.0.0.1 -W

```
Create the ThingsBoard database named “thingsboard” :

```
CREATE DATABASE thingsboard;
```

Press “Ctrl+D” twice to exit PostgreSQL.

##### ThingsBoard Configuration

Edit ThingsBoard configuration file

```
sudo nano /etc/thingsboard/conf/thingsboard.conf

```

Add the following lines to the configuration file. Don’t forget **to replace** “PUT\_YOUR\_POSTGRESQL\_PASSWORD\_HERE” with your **real postgres user password**:

```
# DB Configuration 
export DATABASE_TS_TYPE=sql
export SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/thingsboard
export SPRING_DATASOURCE_USERNAME=postgres
export SPRING_DATASOURCE_PASSWORD=PUT_YOUR_POSTGRESQL_PASSWORD_HERE
# Specify partitioning size for timestamp key-value storage. Allowed values: DAYS, MONTHS, YEARS, INDEFINITE.
export SQL_POSTGRES_TS_KV_PARTITIONING=MONTHS

```

### Step 5. \[Optional\] Memory update for slow machines (4GB of RAM)

Edit ThingsBoard configuration file

```
sudo nano /etc/thingsboard/conf/thingsboard.conf

```
Add the following lines to the configuration file.

```
# Update ThingsBoard memory usage and restrict it to 2G in /etc/thingsboard/conf/thingsboard.conf
export JAVA_OPTS="$JAVA_OPTS -Xms2G -Xmx2G"

```

We recommend adjusting these parameters depending on your server resources. It should be set to at least 2G (gigabytes), and increased accordingly if there is additional RAM space available. Usually, you need to set it to 1/2 of your total RAM if you do not run any other memory-intensive processes (e.g. Cassandra), or to 1/3 otherwise.

### Step 6. Run installation script

Once ThingsBoard service is installed and DB configuration is updated, you can execute the following script:

```
# --loadDemo option will load demo data: users, devices, assets, rules, widgets.
sudo /usr/share/thingsboard/bin/install/install.sh --loadDemo

```

### Step 7. Start ThingsBoard service

Execute the following command to start ThingsBoard:

```
sudo service thingsboard start

```

Once started, you will be able to open Web UI using the following link:

The following default credentials are available if you have specified _–loadDemo_ during execution of the installation script:

*   **System Administrator**: \[email protected\] / sysadmin
*   **Tenant Administrator**: \[email protected\] / tenant
*   **Customer User**: \[email protected\] / customer

You can always change passwords for each account in account profile page.