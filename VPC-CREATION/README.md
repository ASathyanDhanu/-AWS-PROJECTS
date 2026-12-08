Step 1: Login AWS Account
Step 2: Select Region to MUMBAI
Step 3: Open VPC
Create VPC
Step 1: Click on Your's VPC
Step 2: Click on Create VPC
Step 3: Enter name of the VPC "YES_VPC"
Step 4: In IPv4 CIDR enter "10.0.0.0/16"
Step 5: Click on "Create VPC"
VPC Created in the name of "YES_VPC"
VPC ID: vpc-056590161dfb47fe7
OUTPUT:
<img width="1334" height="556" alt="image" src="https://github.com/user-attachments/assets/a9e5b9a1-c7d9-4c50-a414-99bd905cf4d4" />
Create Subnets
PUBLIC SUBNET:
Step 1: Open subnet and click create subnet
Step 2: Select VPC ID "vpc-056590161dfb47fe7 (YES_VPC)"
Step 3: Enter subnet name "YES_PUBLIC_SUBNET"
Step 4: In Availability Zone Choose "Asia Pacific (Mumbai) / aps1-az1 (ap-south-1a)"
Step 5:In IPv4 subnet CIDR block type "10.0.1.0/24"
Step 6: Click on create subnet
TCS_PUBLIC_SUBNET (ID:subnet-00796c687923887fa) has been created...
PRIVATE SUBNET
Step 1: Open subnet and click create subnet
Step 2: Select VPC ID "vpc-056590161dfb47fe7 (YES_VPC)"
Step 3: Enter subnet name "YES_PRIVATE_SUBNET"
Step 4: In Availability Zone Choose "Asia Pacific (Mumbai) / aps1-az3 (ap-south-1b)"
Step 5: In IPv4 subnet CIDR block type "10.0.2.0/24"
Step 6: Click on create subnet
TCS_PRIVATE_SUBNET (ID: subnet-09f174079afda3ddc) has been created...
<img width="1351" height="536" alt="image" src="https://github.com/user-attachments/assets/f48403d8-610a-4358-96c1-c0611cdf210f" />
Create IGW
Step 1: Open Internet gateway in VPC Dashboard
Step 2: Click on Create Internet gateway
Step 3: Enter name "YES_IGW"
Step 4: Click Create Internet gateway and IGW (ID: igw-023b00aec62827d28) has been created
Attach IGW to VPC
Step 1: Click on Attach to a VPC
Step 2: Select VPC "vpc-056590161dfb47fe7-YES_VPC"
Step 3: Click on "Attach internet gateway"
Internet gateway igw-023b00aec62827d28 successfully attached to vpc-056590161dfb47fe7
<img width="1356" height="535" alt="image" src="https://github.com/user-attachments/assets/07171fb6-2c73-49eb-8ac7-fb1e3bf1676a" />
Route tables
Step 1: Click on "Route table" and "Create route table"
Step 2: Enter name "YES_PUB_RT"
Step 3: Select VPC "vpc-056590161dfb47fe7 (YES_VPC)"
Step 4: Click on create route table
Public route table has been created ID: rtb-0cbf8b183dedf06ff
Step 1: Click on "Route table" and "Create route table"
Step 2: Enter name "YES_PRI_RT"
Step 3: Select VPC "vpc-056590161dfb47fe7 (YES_VPC)"
Step 4: Click on create route table
Private route table has been created ID: rtb-0ac68d8a5170a5162
<img width="1351" height="502" alt="image" src="https://github.com/user-attachments/assets/8423886f-b0dd-4a84-8343-7bbb9a2a9ba1" />
Route Internet gateway traffic to public route table
Step 1: Select route "YES_PUB_RT" and open
Step 2: Click on "edit routes" and "add route"
Step 3: In destination select "0.0.0.0/0 and in target select "Internet gateway igw-023b00aec62827d28"
Step 4: Click on save changes
<img width="1362" height="570" alt="image" src="https://github.com/user-attachments/assets/7b08af18-98f0-42af-b07e-0ca0cd6f9ec8" />
Security groups
Step 1: Click on "security groups" and "create security group"
Step 2: Enter name "YES_PUB_SG" and copy description also
Step 3: In VPC Select own VPC "vpc-056590161dfb47fe7 (YES_VPC)"
Step 4: Inbound rules Select "All TCP" in Type
Step 5: Source type "Anywhere-IPv4"
Step 6: Description - optional "for public subnet access"
Step 7: Click on "create security groups"
Security group created (Security group ID: YES_PUB_SG sg-058244822aaabd475)
---------------------------------------------------------------------------------------------------------------
Step 1: Click on "security groups" and "create security group"
Step 2: Enter name "YES_PRI_SG" and copy description also
Step 3: In VPC Select own VPC "vpc-056590161dfb47fe7 (YES_VPC)"
Step 4: Inbound rules Select "All TCP" in Type
Step 5: Source type "Custom" and paste PUB_SG ID "sg-058244822aaabd475"
Step 6: Description - optional "Only auth people can access my application"
Step 7: Click on "create security groups"
Security group created (Security group ID: YES_PRI_SG sg-0d8a431a35c91d9bf)
<img width="1111" height="446" alt="image" src="https://github.com/user-attachments/assets/0e3f3c17-9a2e-43f6-a61d-611903acfe4c" />
Create servers
WEBSERVER
Step 1: Open EC2
Step 2: Name "YES_WS_1"
Step 3: AMAZON LINUX
Step 4: Architecture "64-bit (x86)"
Step 5: Instance type "t3.small"
Step 6: Create key pair name "YES_VPC_KEY"
Step 7: Edit network settings
Step 8: Select VPC "vpc-056590161dfb47fe7 (YES_VPC) 10.0.0.0/16"
Step 9: Select Subnet "YES_PUBLIC_SUBNET"
Step 10: Auto-assign public IP "Enable" (Because web server)
Step 11: Firewall (security groups) "Select existing security group"
Step 12: Firewall security Click "Select existing security group --> Common security groups Select "YES_PUB_SG sg-058244822aaabd475 VPC: vpc-056590161dfb47fe7"
Step 13: Configure storage 30 GB
Step 14: Launch instance (INSTANCE ID: i-08ac09c22b8316362)
<img width="1343" height="557" alt="image" src="https://github.com/user-attachments/assets/af40e006-4271-4b67-8bf1-8d5f6a56159e" />
APP SERVER
Step 1: Name "YES_AS_1"
Step 2: UBUNTU LINUX
Step 3: Architecture "64-bit (x86)"
Step 4: Instance type "t3.small"
Step 5: Key pair select "YES_VPC_KEY" (Already created)
Step 6: Edit network settings
Step 7: Select VPC "vpc-056590161dfb47fe7 (YES_VPC) 10.0.0.0/16"
Step 8: Select Subnet "subnet-09f174079afda3ddc YES_PRIVATE_SUBNET"
Step 9: Auto-assign public IP "Disable"
Step 10: Firewall security Click "Select existing security group --> Common security groups Select "YES_PRI_SG sg-0d8a431a35c91d9bf VPC: vpc-056590161dfb47fe7"
Step 11: Configure storage 30 GB
Step 12: Launch instance (INSTANCE ID: i-0707818eb3accdaec)
<img width="1335" height="558" alt="image" src="https://github.com/user-attachments/assets/4e06e448-2314-4188-8d05-8658bfb53c01" />
NAT Gateway
Step 1: Click on NAT Gateways and create NAT gateway
Step 2: In Name "YES_NAT"
Step 3: Select VPC "vpc-056590161dfb47fe7 (YES_VPC)"
Step 4: Click on create NAT gateway and has been created
<img width="1360" height="531" alt="image" src="https://github.com/user-attachments/assets/f82a9e52-294c-4a7a-8628-f30d65c13827" />
Route NAT Gateway to private Subnet association
Step 1: Select route "TCS_PRI_RT" and open
Step 2: Click on "edit routes" and "add route"
Step 3: In destination select "0.0.0.0/0 and in target select "NAT Gateway"
nat-15a0ef0a818297c93"
Step 4: Click on save changes
Step 5: Edit "Subnet associations" in "YES_PRI_RT"
Step 6: Select "YES_PRIVATE_SUBNET" and click on "Save associations"
<img width="1361" height="568" alt="image" src="https://github.com/user-attachments/assets/509ca5ee-2e98-438f-8d0e-1e31be4c0f55" />
TASK 1:
Check internet connections in web server (AMAZON LINUX)
Step 1: Open instance and click on (YES_WS_1) and connect terminal with browser
Step 2: Change root user by enter "sudo -i"
Step 3: Enter "curl -I https://google.com"
OUTPUT:
Internet connection and DNS are 100% working
<img width="1381" height="595" alt="image" src="https://github.com/user-attachments/assets/bc7dfdb5-196f-4afc-ad72-e12731d9ae51" />
TASK 2:
From web server (AMAZON LINUX) want to Connect the app server (UBUNTU)
Step 1: Open terminal
Step 2: move to downloads by enter "cd downloads"
Step 3: Copy .pem file by "scp -i "YES_VPC_KEY.pem" "YES_VPC_KEY.pem" ec2-user@15.206.145.197"
Step 4: Login to first EC2 (AMAZON LINUX) By "ssh -i "YES_VPC_KEY.pem" ec2-user@15.206.145.197"
Step 5: Change modify by "chmod 400 ~/YES_VPC_KEY.pem"
Step 6: Run the SSH Command: ssh -i ~/YES_VPC_KEY.pem ubuntu@10.0.2.191 (Private IP of YES_AS_1 UBUNTU)
OUTPUT:
It will connect web server (AMAZON LINUX) to app server (UBUNTU)
<img width="790" height="648" alt="image" src="https://github.com/user-attachments/assets/ad9305b2-88cb-4abb-9354-06a7c324b38e" />
TASK 3:
Check internet connections in app server (UBUNTU)
Step 1: Enter "curl -I https://google.com"
<img width="1341" height="299" alt="image" src="https://github.com/user-attachments/assets/a50db410-129a-4149-90b7-0ea0dd514a70" />











