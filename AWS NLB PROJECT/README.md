🚀 **AWS NLB – Path-Based Routing & Auto Scaling**

A Simple AWS Project demonstrating path-based routing using an Network Load Balancer (MYNTRA-NLB) and EC2 Auto Scaling Groups inside a custom VPC (MYNTRA-NLB-VPC).

🏗️ **Architecture Overview**

<img width="1152" height="864" alt="image_3f80cb25" src="https://github.com/user-attachments/assets/b58d24af-6a43-415e-a0ad-17b6f9fc9fce" />


🏗️ **Key Components**

• VPC (MYNTRA-NLB-VPC): Custom network hosting all resources.

• NLB (MYNTRA-NLB): Routes incoming HTTP/HTTPS traffic using listener rules:
  
• Launch Templates (MobilesLT & FashionLT): Automates EC2 setup for each service.

• Security Groups: MYNTRA-NLB-SG (All TCP) and MYNTRA-EC2-SG (All TCP).


🔄 **Quick Workflow**

1. Create MYNTRA-NLB-VPC and Security Groups (MYNTRA-NLB-SG, MYNTRA-EC2-SG).

2. Create Launch Templates (MobilesLT & FashionLT).

3. Set up Target Groups (MobilesTG & FashionTG).

4. Launch Auto Scaling Groups (MobilesASG & FashionASG).

5. Create MyntraNLB and add /mobiles & /fashion listener rules.

6. Test routing via http://<NLB-DNS>/mobiles and http://<NLB-DNS>/fashion.

✅ **Result**

• Path-Based Routing Verified: Incoming requests to http://<MyntraNLB-DNS>/beauty successfully route to BeautyASG EC2 instances, while requests to http://<MeeshoALB-DNS>/sports route to SportsASG EC2 instances.

• High Availability & Auto Scaling: Both target groups (MobilesTG & FashionTG) pass health checks, and Auto Scaling automatically maintains healthy EC2 instances across workloads.

• Secure Network Isolation: Traffic flows strictly through MYNTRA-NLB-SG to MYNTRA-EC2-SG inside MYNTRA-NLB-VPC.


🛠️ **Tech Stack**

• Cloud Provider: Amazon Web Services (AWS)

• Networking: VPC, Network Load Balancer (NLB), Security Groups

• Compute & Scaling: Amazon EC2, Auto Scaling Groups (ASG), Launch Templates

🏷️** Tags**

**#AWS #AWSNLB #EC2 #VPC #CloudSecurity #Encryption #ASG #TG #LT #CloudComputing**
