EC2 Nginx Web Server on Ubuntu Linux

Project Description:
Successfully deployed an Nginx Web Server on an AWS EC2 instance using Ubuntu Linux.

AWS Services:
Amazon EC2

Technologies:
Ubuntu Linux
Nginx
SSH
Linux Commands

Implementation Steps:
Launch an Ubuntu EC2 instance.
Connect to EC2 using SSH.
Update Ubuntu packages.
Install Nginx Web Server.
Start and enable the Nginx service.
Verify Nginx service status.
Configure the Security Group to allow HTTP traffic (Port 80).
Access the Nginx welcome page using the EC2 Public IP.

Commands Used:
sudo apt update
sudo apt install nginx -y
sudo systemctl start nginx
sudo systemctl enable nginx
sudo systemctl status nginx

Project Outcome:
Successfully installed and hosted an Nginx Web Server on AWS EC2 using Ubuntu Linux.
