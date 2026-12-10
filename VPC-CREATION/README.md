**🌐 Amazon VPC Creation & Custom Network Architecture**

**📌 Project Overview**

This project demonstrates how to create and configure a custom Amazon Virtual Private Cloud (VPC) using the AWS Management Console.

A VPC is a logically isolated virtual network in AWS where cloud resources can be launched and managed.

**📝 Project Description**

Created a custom VPC named YES_VPC in the Asia Pacific (Mumbai) Region with an IPv4 CIDR block of 10.0.0.0/16.

This project provides practical experience with AWS networking fundamentals and VPC configuration.

**☁️ AWS Services Used**

Amazon VPC

AWS Management Console

**🛠️ Technologies & Concepts**

Amazon Virtual Private Cloud (VPC)

IPv4 CIDR Block

AWS Region

VPC Networking

Network Architecture

**🚀 Project Implementation**

**Step 1: Login to AWS Account**

Log in to the AWS Management Console using your AWS account.

**Step 2: Select AWS Region**

Select the Asia Pacific (Mumbai) Region.

Description: Choose the AWS Region where you want to create your VPC.

**Step 3: Open VPC Service**

Description: Navigate to the VPC dashboard to manage virtual private networks.

**Step 4: Create VPC**

<img width="1334" height="556" alt="image" src="https://github.com/user-attachments/assets/a9e5b9a1-c7d9-4c50-a414-99bd905cf4d4" />

**Step 5: Create Public and Private Subnets**

<img width="1351" height="536" alt="image" src="https://github.com/user-attachments/assets/f48403d8-610a-4358-96c1-c0611cdf210f" />

**Step 6: Create Internet Gateway and Attach to the VPC**

<img width="1356" height="535" alt="image" src="https://github.com/user-attachments/assets/07171fb6-2c73-49eb-8ac7-fb1e3bf1676a" />

**Step 7: Create Public and Private Route Tables**

<img width="1351" height="502" alt="image" src="https://github.com/user-attachments/assets/8423886f-b0dd-4a84-8343-7bbb9a2a9ba1" />

**Step 8: Route Internet gateway traffic to public route table**

<img width="1362" height="570" alt="image" src="https://github.com/user-attachments/assets/7b08af18-98f0-42af-b07e-0ca0cd6f9ec8" />

**Step 9: Create Security Groups**

<img width="1111" height="446" alt="image" src="https://github.com/user-attachments/assets/0e3f3c17-9a2e-43f6-a61d-611903acfe4c" />

**Step 10: Create web server**

<img width="1343" height="557" alt="image" src="https://github.com/user-attachments/assets/af40e006-4271-4b67-8bf1-8d5f6a56159e" />

**Step 11: Create app server**

<img width="1335" height="558" alt="image" src="https://github.com/user-attachments/assets/4e06e448-2314-4188-8d05-8658bfb53c01" />

**Step 12: Create NAT Gateway**

<img width="1360" height="531" alt="image" src="https://github.com/user-attachments/assets/f82a9e52-294c-4a7a-8628-f30d65c13827" />

**Step 13: Route NAT Gateway to private Subnet association**

<img width="1361" height="568" alt="image" src="https://github.com/user-attachments/assets/509ca5ee-2e98-438f-8d0e-1e31be4c0f55" />

**TASK 1:**

**Check internet connections in web server (AMAZON LINUX)**

Step 1: Open instance and click on (YES_WS_1) and connect terminal with browser

Step 2: Change root user by enter "sudo -i"

Step 3: Enter "curl -I https://google.com"

OUTPUT:
Internet connection and DNS are 100% working

<img width="1381" height="595" alt="image" src="https://github.com/user-attachments/assets/bc7dfdb5-196f-4afc-ad72-e12731d9ae51" />

**TASK 2:**

**From web server (AMAZON LINUX) want to Connect the app server (UBUNTU)**

Step 1: Open terminal

Step 2: Move to downloads by enter "cd downloads"

Step 3: Copy .pem file by "scp -i "YES_VPC_KEY.pem" "YES_VPC_KEY.pem" ec2-user@XX.XXX.XXX.XXX"

Step 4: Login to first EC2 (AMAZON LINUX) By "ssh -i "YES_VPC_KEY.pem" ec2-user@XX.XXX.XXX.XXX"

Step 5: Change modify by "chmod 400 ~/YES_VPC_KEY.pem"

Step 6: Run the SSH Command: ssh -i ~/YES_VPC_KEY.pem ubuntu@XX.X.X.XXX (Private IP of YES_AS_1 UBUNTU)

OUTPUT:
It will connect web server (AMAZON LINUX) to app server (UBUNTU)

<img width="790" height="648" alt="image" src="https://github.com/user-attachments/assets/ad9305b2-88cb-4abb-9354-06a7c324b38e" />

**TASK 3:**

**Check internet connections in app server (UBUNTU)**

Step 1: Enter "curl -I https://google.com"

<img width="1341" height="299" alt="image" src="https://github.com/user-attachments/assets/a50db410-129a-4149-90b7-0ea0dd514a70" />

**📸 Project Architecture**

<img width="1498" height="703" alt="VPC ARCHITECTURE DIA" src="https://github.com/user-attachments/assets/14c092db-d787-475c-b19f-754958a61e34" />

**Project Documentation**

[VPC.pdf](https://github.com/user-attachments/files/36022584/VPC.pdf)

**🎯 Project Outcome**

Successfully created and configured a custom AWS VPC with public and private subnets, Internet Gateway, NAT Gateway, route tables, and Security Groups.

**📌 COMPLETED TASKS:**

Successfully deployed and hosted a web server on Amazon EC2 using Amazon Linux. In that checked the internet connectivity
Connect the terminal From Web server (Amazon Linux) To App server (Ubuntu Linux) and check internet connectivity as well as.



