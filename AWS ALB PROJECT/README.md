🚀 **AWS ALB – Path-Based Routing & Auto Scaling**

A simple AWS project demonstrating path-based routing using an Application Load Balancer (MeeshoALB) and EC2 Auto Scaling Groups inside a custom VPC (MY-ALB-VPC).

🏗️ **Architecture Overview**

<img width="1344" height="756" alt="image_7d26b93d" src="https://github.com/user-attachments/assets/06f6b55d-ce1c-490d-aee9-1886a61731b2" />


🏗️ **Key Components**

• VPC (MY-ALB-VPC): Custom network hosting all resources.

• ALB (MeeshoALB): Routes incoming HTTP/HTTPS traffic using listener rules:

	• /beauty (BeautyRule) ➔ BeautyTG ➔ BeautyASG (EC2)
  
	• /sports (SportRule) ➔ SportsTG ➔ SportsASG (EC2)
  
• Launch Templates (BeautyLT & SportsLT): Automates EC2 setup for each service.

• Security Groups: ALB-SG (HTTP/HTTPS) and EC2-SG (HTTP/SSH).


🔄 **Quick Workflow**

1. Create MY-ALB-VPC and Security Groups (ALB-SG, EC2-SG).

2. Create Launch Templates (BeautyLT & SportsLT).

3. Set up Target Groups (BeautyTG & SportsTG).

4. Launch Auto Scaling Groups (BeautyASG & SportsASG).

5. Create MeeshoALB and add /beauty & /sports listener rules.

6. Test routing via http://<ALB-DNS>/beauty and http://<ALB-DNS>/sports.

✅ **Result**

• Path-Based Routing Verified: Incoming requests to http://<MeeshoALB-DNS>/beauty successfully route to BeautyASG EC2 instances, while requests to http://<MeeshoALB-DNS>/sports route to SportsASG EC2 instances.

• High Availability & Auto Scaling: Both target groups (BeautyTG and SportsTG) pass health checks, and Auto Scaling automatically maintains healthy EC2 instances across workloads.

• Secure Network Isolation: Traffic flows strictly through ALB-SG to EC2-SG inside MY-ALB-VPC.


🛠️ **Tech Stack**

• Cloud Provider: Amazon Web Services (AWS)

• Networking: VPC, Application Load Balancer (ALB), Security Groups

• Compute & Scaling: Amazon EC2, Auto Scaling Groups (ASG), Launch Templates

🏷️** Tags**

**#AWS #AWSKMS #EC2 #VPC #CloudSecurity #Encryption #IAM #AWSCLI #DevOps #CloudComputing**
