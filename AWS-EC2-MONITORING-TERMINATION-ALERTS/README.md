# AWS EC2 Monitoring & Termination Notification

## 📌 Project Overview
In this project, I created an AWS EC2 monitoring and notification system. When an EC2 instance is terminated, Amazon EventBridge detects the event and sends notifications through Amazon SNS and Amazon SQS.

## 🛠️ AWS Services Used
- Amazon EC2
- Amazon CloudWatch
- Amazon EventBridge
- Amazon SNS
- Amazon SQS

## 🚀 Project Steps
1. Created an EC2 instance.
2. Configured a CloudWatch alarm to monitor CPU utilization.
3. Created an SNS topic and email subscription.
4. Created an SQS queue and subscribed it to SNS.
5. Created an EventBridge rule to detect EC2 termination events.
6. Connected EventBridge to the SNS topic.
7. Configured an Input Transformer to format the notification.
8. Terminated the EC2 instance and verified email and SQS notifications.

## 🏗️ Architecture

**EC2 Termination → EventBridge → SNS → Email Notification & SQS**

<img width="1344" height="756" alt="image_f9ea5b8b" src="https://github.com/user-attachments/assets/3f0711c5-fbf1-4833-8b00-2d26d0451e8d" />


## ✅ Project Outcome
Successfully implemented an automated EC2 termination notification system using AWS services.

## 📚 Learning Outcomes
- EC2 monitoring with CloudWatch
- Event detection using EventBridge
- Automated notifications using SNS
- Message delivery using SQS
- EventBridge Input Transformer configuration

## 👨‍💻 Author
AWS Cloud Computing Practice Project
