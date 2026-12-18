# 🚀 MySQL Database Deployment on EC2 Server with Custom VPC & Security Group

## 📌 Project Overview

This project demonstrates how to create a custom Amazon VPC, configure networking components, and deploy an Amazon RDS database with connectivity through an Ubuntu EC2 instance.

The project provides hands-on experience with AWS networking, database deployment, Linux administration, and database connectivity.

## 🛠️ AWS Services & Technologies Used

- Amazon VPC
- Amazon EC2
- Amazon RDS (MySQL-compatible database)
- Subnets
- Internet Gateway (IGW)
- Route Tables
- Security Groups
- Key Pairs
- Ubuntu Linux
- MariaDB

## 🏗️ Project Architecture

The architecture consists of a custom VPC, networking components, an EC2 instance, and an Amazon RDS database.


<img width="780" height="540" alt="UBUNTU RDS" src="https://github.com/user-attachments/assets/2445522b-2d12-4513-807f-1f054f3f67c2" />

## ⚙️ Project Implementation

### Step 1: AWS Account Login
- Login to the AWS Management Console.

### Step 2: Select AWS Region
- Select the required AWS Region.

### Step 3: Open VPC Service
- Navigate to the Amazon VPC dashboard.

### Step 4: Create VPC
- Create a custom Virtual Private Cloud.

### Step 5: Create Subnets
- Create subnets inside the custom VPC.

### Step 6: Create Internet Gateway
- Create an Internet Gateway (IGW).

### Step 7: Attach Internet Gateway
- Attach the IGW to the custom VPC.

### Step 8: Create Route Tables
- Create and configure route tables.

### Step 9: Configure Internet Routing
- Add an Internet Gateway route to the public route table.

### Step 10: Create Security Group
- Configure inbound rules for SSH, HTTP, and MySQL/Aurora.

### Step 11: Create Key Pair
- Create an EC2 key pair for SSH connectivity.

### Step 12: Create Amazon RDS Database
- Create a database using the custom VPC and Security Group.

### Step 13: Create EC2 Instance
- Launch an Ubuntu EC2 instance.

### Step 14: Connect to EC2 Using SSH
- Connect to the Ubuntu instance using the terminal.

## 💻 Linux Commands

### Update Ubuntu

```bash
sudo apt update -y
sudo apt upgrade -y
```

### Install MariaDB Server

```bash
sudo apt install mariadb-server -y
```

### Check MariaDB Service

```bash
sudo systemctl status mariadb
```

## 🗄️ Database Connectivity

Connect to the Amazon RDS database using its endpoint:

```bash
mysql -h <RDS-ENDPOINT> -P 3306 -u <DB-USERNAME> -p
```

### MySQL Commands

Show databases:

```sql
SHOW DATABASES;
```

Create a database:

```sql
CREATE DATABASE Sathyah;
```

Select the database:

```sql
USE Sathyah;
```

Verify the database:

```sql
SHOW DATABASES;
```

## 📸 Project Screenshots

Screenshots of the AWS configuration and database implementation are available in the Screenshots folder.

## 📚 Key Learnings

- AWS VPC creation and configuration.
- Subnet and route table management.
- Internet Gateway configuration.
- Security Group management.
- Amazon RDS database deployment.
- EC2 and RDS connectivity.
- Ubuntu Linux administration.
- MariaDB installation and database management.

## 🎯 Project Outcome

Successfully created a custom AWS VPC, deployed an Amazon RDS database, connected through an Ubuntu EC2 instance, and created a database named `Sathyah`.

---

**Project Category:** AWS Cloud Computing

**Technologies:** AWS | Linux | MariaDB | MySQL | Networking

**Learning by Doing! 🚀**
