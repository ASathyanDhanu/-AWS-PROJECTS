# 🚀 AWS EFS Shared Storage with 3 EC2 Instances in a Custom VPC

## 📌 Project Overview

This project demonstrates how to create a custom Virtual Private Cloud (VPC), launch three Amazon EC2 instances, configure Amazon Elastic File System (EFS), and mount the shared file system on all three EC2 servers.

The main objective is to verify shared storage functionality by creating files on one EC2 instance and accessing them from the other EC2 instances through the mounted EFS file system.

## 🏗️ Project Architecture

<img width="1344" height="756" alt="EFS" src="https://github.com/user-attachments/assets/ba72f005-f3dc-4329-99e4-cf5f88bde4df" />


## ☁️ AWS Services Used

- **Amazon VPC** – Create a custom virtual network environment.
- **Amazon EC2** – Launch three Ubuntu Linux servers.
- **Amazon EFS** – Provide scalable and shared network file storage.
- **Security Groups** – Configure secure network communication.
- **Amazon Linux** – Operating system for server management.
- **SSH** – Connect to EC2 instances using the terminal.
- **NFS** – Mount EFS to EC2 instances.

## 🛠️ Project Implementation Steps

### Step 1: Create a Custom VPC
- Create a custom VPC in AWS.
- Configure subnets across Availability Zones.
- Create and configure route tables.
- Configure Internet Gateway if required for public internet access.

### Step 2: Configure Security Groups
- Configure SSH access for EC2 instances.
- Allow NFS traffic on TCP port 2049 from the EC2 security group to the EFS security group.
- Configure appropriate inbound and outbound rules.

### Step 3: Launch 3 EC2 Instances
- Launch three EC2 instances inside the custom VPC.
- Select Amazon Linux as the operating system.
- Configure instance networking and security groups.
- Connect to all three instances using SSH from the terminal.

### Step 4: Create Amazon EFS
- Create an Amazon Elastic File System.
- Name the file system **Training-EFS**.
- Select the custom VPC.
- Configure EFS mount targets in the required Availability Zones.
- Attach the appropriate EFS security group.

### Step 6: Mount EFS to All EC2 Instances
Create a mount directory on each server.

Mount the EFS file system using its DNS name.

```bash
sudo mount -t nfs4 -o nfsvers=4.1 \
< EFS-DNS-NAME >:/ /mnt/folder1
```
```bash
sudo mount -t nfs4 -o nfsvers=4.1 \
< EFS-DNS-NAME >:/ /mnt/folder2
```
```bash
sudo mount -t nfs4 -o nfsvers=4.1 \
< EFS-DNS-NAME >:/ /mnt/folder3
```


### Step 7: Create Files on EC2 Instances

On EC2 Instance 1:

```bash
touch file1.txt
ls
```
<img width="805" height="289" alt="1" src="https://github.com/user-attachments/assets/d4c03874-c109-486f-a196-12473ac94789" />


On EC2 Instance 2:

```bash
ls
file1.txt
touch file2.txt
ls
file1.txt file2.txt
```
<img width="807" height="292" alt="2" src="https://github.com/user-attachments/assets/ea2f83bb-329b-4741-aaa3-8b05e8e2c6bc" />


On EC2 Instance 3:

```bash
ls
file1.txt, file2.txt
touch file3.txt
ls
file1.txt, file2.txt, file3.txt
```
<img width="797" height="274" alt="3" src="https://github.com/user-attachments/assets/a0493e1f-7a1a-4622-b7cf-ee10ea8717eb" />

Verified from all instances

<img width="831" height="379" alt="4" src="https://github.com/user-attachments/assets/a43f1fdc-e7f2-4603-8a1e-be97c1748bb0" />


### Step 8: Verify Shared Storage
- Create files from EC2 Instance 1.
- Check the same files from EC2 Instance 2.
- Check the same files from EC2 Instance 3.
- Create additional files from different instances.
- Verify that all instances can access the shared data.

## 🎯 Project Outcome

Successfully created a custom AWS VPC, launched three EC2 instances, configured Amazon EFS, and mounted the shared file system across all three servers.

Verified that files created on one EC2 instance were accessible from the other instances through the shared EFS storage.

## 📚 Key Learnings

- AWS VPC networking and subnet configuration.
- EC2 instance deployment and SSH connectivity.
- Security Group configuration for NFS access.
- Amazon EFS shared storage architecture.
- NFS file system mounting in Amazon Linux.
- Shared file access across multiple EC2 instances.
- Cloud storage and Linux administration.


## 🏷️ Tags

`AWS` `AmazonVPC` `EC2` `AmazonEFS` `UbuntuLinux` `NFS` `SharedStorage` `CloudComputing` `Networking` `LinuxAdministration` `AWSProjects`
