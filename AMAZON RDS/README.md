# AWS RDS MySQL Database Connectivity

## 📌 Project Overview
This project demonstrates how to create an Amazon RDS MySQL database in a Custom VPC and connect it to an Ubuntu EC2 instance using the RDS Endpoint.

🏗️ **Architecture**

<img width="1246" height="832" alt="RDS Architecture" src="https://github.com/user-attachments/assets/f2b7cc21-6ec5-42a9-9925-afee1265a44e" />



## ☁️ AWS Services Used

- Amazon VPC
- Public & Private Subnets
- Security Groups
- Amazon EC2
- Amazon RDS (MySQL)
- Ubuntu Linux

## 🛠️ Project Steps

1. Create a Custom VPC.
2. Create Public and Private Subnets.
3. Configure Security Groups.
4. Create an Amazon RDS MySQL database named `amazon-db`.
5. Launch an Ubuntu EC2 instance in the Public Subnet.
6. Connect to EC2 using SSH.
7. Install MySQL Client.

```bash
sudo apt update
sudo apt install mariadb-server -y
sudo systemctl status mariadb
mysql --version
```

8. Connect to RDS using the endpoint.

```bash
mysql -h YOUR-RDS-ENDPOINT -P 3306 -u admin -p
```


## 🎯 Project Outcome

Successfully connected an Ubuntu EC2 instance to an Amazon RDS MySQL database using the RDS Endpoint.

## 📚 Key Learnings
- Custom VPC creation.
- EC2 instance deployment.
- RDS MySQL database creation.
- Security Group configuration.
- MySQL Client installation.
- Database connectivity using RDS Endpoint.

## 🔒 Security
- Restricted MySQL port 3306 to the EC2 Security Group.
- Protected database credentials.
- Configured private database access.

#**AWS** #**AmazonRDS** #**AmazonEC2** #**MySQL** #**AmazonVPC** #**CloudComputing**
