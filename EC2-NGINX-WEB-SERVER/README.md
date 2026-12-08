EC2 NGINX Web Server on Ubuntu Linux

📌 Project Overview

This project demonstrates how to deploy and run an Nginx Web Server on an AWS EC2 instance using Ubuntu Linux.

The objective is to install Nginx, configure the server, and access the default web page using the EC2 Public IP address.

☁️ AWS Services Used

Amazon EC2

AWS Security Groups

🛠️ Technologies Used

Ubuntu Linux

Nginx Web Server

SSH

Linux Commands

🚀 Project Implementation

Step 1: Launch EC2 Instance

Create an EC2 instance with Ubuntu Linux using the AWS Management Console.

Description: Select the required instance type, configure the key pair, and launch the instance.

Screenshot: Add your EC2 instance screenshot here.

Step 2: Connect to EC2 Using SSH

Connect to your Ubuntu EC2 instance using SSH from your local terminal.

Description: Establish a secure connection between your local machine and the EC2 instance.

Step 3: Update Ubuntu Packages

Execute the following command:

sudo apt update

Description: Updates the package information available on the Ubuntu server.

Step 4: Install Nginx

Execute:

sudo apt install nginx -y

Description: Installs the Nginx Web Server on Ubuntu Linux.

Step 5: Start Nginx Service

sudo systemctl start nginx

Description: Starts the Nginx Web Server service.

Step 6: Enable Nginx Service

sudo systemctl enable nginx

Description: Configures Nginx to start automatically when the server boots.

Step 7: Check Nginx Service Status

sudo systemctl status nginx

Description: Verifies whether the Nginx service is active and running.

Step 8: Configure Security Group

Allow inbound HTTP traffic through port 80 in the EC2 Security Group.

Description: Allows users to access the web server through HTTP.

Step 9: Access Nginx Web Server

Step 10: Create var file by using "/var/www/html"

Step 11: Edit index.html by "vi index.html" and website codings

Step 12: Open your browser and enter public id address (13.XXX.XX.XXX) and host in the web browser

Description: The default Nginx welcome page should appear in your browser.

🎯 Project Outcome

<img width="917" height="541" alt="Screenshot 2026-11-25 095337" src="https://github.com/user-attachments/assets/7b265a33-ad25-40ac-aab2-865cd6a44426" />


Successfully installed, configured, and deployed an Nginx Web Server on an AWS EC2 Ubuntu Linux instance.

📚 Key Learnings

AWS EC2 Instance Management

Ubuntu Linux Administration

SSH Connectivity

Nginx Installation and Configuration

Linux Systemctl Commands

AWS Security Group Configuration

Web Server Hosting

👨‍💻 Project Category

AWS Cloud Computing | EC2 | Ubuntu Linux | Nginx Web Server
