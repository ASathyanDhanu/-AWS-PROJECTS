EC2 Apache2 Web Server on Ubuntu Linux

📌 Project Overview

This project demonstrates how to install, configure, and deploy an Apache2 Web Server on an AWS EC2 instance using Ubuntu Linux.

The objective is to host a web server and access the Apache default webpage through the EC2 Public IP address.

☁️ AWS Services Used

Amazon EC2

AWS Security Groups

🛠️ Technologies Used

Ubuntu Linux

Apache HTTP Server (Apache2)

SSH

Linux Commands

🚀 Project Implementation

Step 1: Launch EC2 Instance

Create an EC2 instance with Ubuntu Linux using the AWS Management Console.

Description: Select the required instance type, configure the key pair, and launch the instance.

Step 2: Connect to EC2 Using SSH

Connect to your Ubuntu EC2 instance using SSH from your local terminal.

Description: Establish a secure connection between your local machine and the EC2 instance.

Step 3: Update Ubuntu Packages

Execute the following command:

sudo apt update

Description: Updates the package information available on the Ubuntu server.

Step 4: Install Apache2 Server

Execute:

sudo apt install apache2 -y

Description: Installs the Apache HTTP Server on Ubuntu Linux.

Step 5: Start Apache2 Service

sudo systemctl start apache2

Description: Starts the Apache2 Web Server service.

Step 6: Enable Apache2 Service

sudo systemctl enable apache2

Description: Configures Apache2 to start automatically when the server boots.

Step 7: Check Apache2 Service Status

sudo systemctl status apache2

Description: Verifies whether the Apache2 service is active and running.

Step 8: Configure AWS Security Group

Allow inbound HTTP traffic through port 80 in the EC2 Security Group.

Description: Allows users to access the Apache2 Web Server through HTTP.

Step 9: Access Apache2 Web Server

Open your browser and enter:

http://YOUR-EC2-PUBLIC-IP

Description: The Apache2 Ubuntu Default Page should appear in your browser.


🎯 Project Outcome

Successfully installed, configured, and deployed an Apache2 Web Server on an AWS EC2 Ubuntu Linux instance.

📚 Key Learnings

AWS EC2 Instance Management

Ubuntu Linux Administration

SSH Connectivity

Apache2 Installation and Configuration

Linux Systemctl Commands

AWS Security Group Configuration

Web Server Hosting

👨‍💻 Project Category

AWS Cloud Computing | EC2 | Ubuntu Linux | Apache2 Web Server
