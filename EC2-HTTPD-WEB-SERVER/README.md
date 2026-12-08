EC2 HTTPD (Apache) Web Server on Ubuntu Linux

Project Overview
This project demonstrates how to install, configure, and run an Apache HTTPD Web Server on an AWS EC2 instance using Ubuntu Linux.

AWS Services Used
Amazon EC2
Technologies Used
Ubuntu Linux
Apache HTTPD (Apache2)
SSH
Linux Commands

Project Implementation
Step 1: Launch EC2 Instance
Create an EC2 instance with Ubuntu Linux.
Step 2: Connect to EC2
Connect to the instance using SSH from your local terminal.
Step 3: Update Packages
sudo apt update
Step 4: Install Apache HTTPD
sudo apt install apache2 -y
Step 5: Start Apache Server
sudo systemctl start apache2
Step 6: Enable Apache Server
sudo systemctl enable apache2
Step 7: Check Apache Server Status
sudo systemctl status apache2
Step 8: Configure Security Group
Allow inbound HTTP traffic on Port 80.
Step 9: Access Web Server
Open your browser and enter:
http://YOUR-EC2-PUBLIC-IP

The Apache2 Ubuntu Default Page should appear.

Project Outcome
Successfully installed and deployed an Apache HTTPD Web Server on AWS EC2 using Ubuntu Linux.

Author
AWS Cloud Computing Hands-on Project
