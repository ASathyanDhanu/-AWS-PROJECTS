**🔐 AWS KMS File Encryption and Decryption on EC2**

A simple step-by-step guide to creating a custom VPC, launching an EC2 server, setting up a symmetric AWS KMS key, and encrypting/decrypting text files via the AWS CLI.

🏗️ **Architecture**

<img width="1344" height="756" alt="KMS" src="https://github.com/user-attachments/assets/bddbd11a-66cc-41bb-8bec-77e320388273" />


📋 **Setup Summary**

• VPC CIDR: 10.0.0.0/16

• Subnet CIDR: 10.0.1.0/24 (Public)

• Security Group: Inbound SSH (22) | Outbound All

• KMS Key: Symmetric (SYMMETRIC_DEFAULT)

🚀 **Steps**


1. **Create VPC & Security Group**

1.1 Create a VPC (10.0.0.0/16) and a Public Subnet (10.0.1.0/24).

1.2 Attach an Internet Gateway and update the Route Table (0.0.0.0/0 -> IGW).

1.3. Create a Security Group allowing SSH (Port 22) inbound and All traffic outbound.


2. **Launch EC2 Server**

2.1 Launch an Amazon Linux EC2 instance inside your custom VPC and subnet (10.0.1.0/24).

2.2 Enable Auto-assign public IP and attach your Security Group.

2.3 Connect via SSH:bash

ssh -i your-key.pem ec2-user@<EC2-PUBLIC-IP>


3. **Create Symmetric KMS Key**

3.1 Open AWS KMS -> Customer managed keys -> Create key.

3.2 Choose Symmetric and Encrypt and decrypt.

3.3 Add an Alias (e.g., alias/my-kms-key), select your admin user for key access, and click Finish.

3.4 Copy the Key ID.


4. **Configure AWS CLI on EC2**

4.1 Go to IAM -> Users -> Security credentials -> Create access key (CLI).

4.2 Run aws configure on your EC2 server

aws configure

(Enter your Access Key ID, Secret Access Key, Region, and json format.)

<img width="731" height="162" alt="image" src="https://github.com/user-attachments/assets/3eff2281-81e1-41c2-baba-ab8606b69a42" />


5. **Create, Encrypt & Decrypt Files**

 • Create a text file

<img width="474" height="156" alt="image" src="https://github.com/user-attachments/assets/1133c29d-accb-4b52-84e4-30a467b2f52d" />

**Encrypt using Key ID:**

<img width="726" height="378" alt="image" src="https://github.com/user-attachments/assets/fe4c5899-6922-4160-826d-2ef1b2743cee" />


• **Decrypt back to plain text**

<img width="558" height="197" alt="image" src="https://github.com/user-attachments/assets/5d8d3cc6-5c6d-4280-bd2d-a6255d5857ac" />


🧹 **Cleanup & Security Notes**

• Never upload AWS Access Keys or .pem files to GitHub.

• Terminate the EC2 instance, delete the VPC, and schedule KMS key deletion when done.


💡 **Key Learnings**

• Custom Networking: Configured a VPC (10.0.0.0/16), subnet (10.0.1.0/24), Internet Gateway, route table, and security group from scratch.

• Symmetric Encryption: Understood how a single AWS KMS symmetric key handles both encryption and decryption operations.

• CLI Authentication: Connected an EC2 instance to an AWS account securely using IAM programmatic credentials via aws configure.

• Binary & Base64 Handling: Learned how AWS KMS returns Base64-encoded ciphertext and plaintext that must be decoded when working with local files.

• Security Best Practices: Recognized why IAM Roles are preferred over static access keys in production and why credentials must stay out of GitHub.


🏷️ **Tags**

#**AWS** #**AWSKMS** #**EC2** #**VPC** #**CloudSecurity** #**Encryption** #**IAM** #**AWSCLI** #**DevOps** #**CloudComputing**
