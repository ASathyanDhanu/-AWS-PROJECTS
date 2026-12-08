# AWS IAM – Identity and Access Management

## 📌 Project Overview

This project demonstrates the practical implementation of AWS Identity and Access Management (IAM).

IAM is an AWS service used to securely manage identities and control access to AWS resources through users, groups, roles, and policies.

## ☁️ AWS Services Used

- AWS IAM (Identity and Access Management)

## 🛠️ Concepts Covered

- IAM Users
- IAM Groups
- IAM Roles
- IAM Policies
- Permissions
- Multi-Factor Authentication (MFA)

---

## 🚀 Project Implementation

### Step 1: Login to AWS Account

Log in to the AWS Management Console using your authorized AWS account.

**Description:** Access the AWS Management Console to manage AWS services.

### Step 2: Open IAM Service

Search for IAM in the AWS Console and open Identity and Access Management.

**Description:** IAM provides centralized identity and permission management for AWS resources.

### Step 3: Create IAM User

Navigate to Users and select Create user.

**Description:** Create an IAM user to represent an individual identity that requires access to AWS resources.

### Step 4: Configure IAM User Permissions

Choose the required permission assignment method.

**Description:** Configure permissions according to the user's responsibilities and access requirements.

### Step 5: Attach IAM Policies

Select an appropriate AWS managed policy or create a custom policy.

**Description:** IAM policies define which AWS actions are allowed or denied on specific resources.

### Step 6: Create IAM Group

Navigate to User groups and select Create group.

**Description:** IAM groups help manage permissions for multiple IAM users.

### Step 7: Add Users to IAM Group

Select the IAM users and add them to the appropriate group.

**Description:** Users receive permissions assigned through their groups, subject to other applicable policies.

### Step 8: Explore IAM Roles

Navigate to Roles and explore role creation.

**Description:** IAM roles provide temporary credentials to trusted users, applications, and AWS services.

### Step 9: Explore IAM Policies

Navigate to Policies and review the available AWS managed policies.

**Description:** Understand policy documents, permissions, resources, and actions.

### Step 10: Verify IAM Configuration

Review the created users, groups, roles, and attached policies.

**Description:** Verify that the configured permissions match the intended access requirements.

---

## 📸 Project Screenshots


1. IAM Dashboard
<img width="1327" height="508" alt="image" src="https://github.com/user-attachments/assets/f4288ff7-c0ca-480c-9340-5ea07097afff" />

2. IAM User Creation
<img width="1347" height="519" alt="image" src="https://github.com/user-attachments/assets/c586a4b1-a070-4081-9351-0a11985e0d27" />

3. IAM Group Creation
<img width="1339" height="528" alt="image" src="https://github.com/user-attachments/assets/a20d8490-6df1-4961-b1f1-1a426935b49e" />

4. IAM Policy Creation
<img width="1354" height="520" alt="image" src="https://github.com/user-attachments/assets/93ca6c86-2a84-44f8-afed-35565ddbff3f" />

5. Add user2 to access the custom policy
<img width="1338" height="675" alt="image" src="https://github.com/user-attachments/assets/997a444c-7cc0-4d2c-b4e2-923739a088c2" />

6. Create custom role
<img width="1341" height="515" alt="image" src="https://github.com/user-attachments/assets/f244aa51-4312-41ae-bd79-79eef46a1061" />

7. Set permission to the user to access the custom role
Open EC2 Select demo_user1 Instance and update IAM role (Select Instance (e.g demo_user1) --> Actions --> Security --> Modify IAM Role --> cusroleec2tos3_sathyah)
<img width="1328" height="569" alt="image" src="https://github.com/user-attachments/assets/5e8a7743-524f-479e-807d-66cf677d9fa5" />
<img width="1113" height="639" alt="image" src="https://github.com/user-attachments/assets/4f951017-0259-4b77-bfc3-57db07c59c30" />




---

## 🎯 Project Outcome

Successfully explored and implemented AWS IAM concepts to understand identity management, permission control, and secure access management in AWS.

## 📚 Key Learnings

- AWS Identity and Access Management
- IAM User Management
- IAM Group Management
- IAM Role Configuration
- IAM Policy Management
- Permission Assignment
- Principle of Least Privilege
- Multi-Factor Authentication

## 🔐 Security Best Practices

- Follow the Principle of Least Privilege.
- Enable MFA for human users.
- Avoid using the AWS root account for daily activities.
- Never share passwords or access keys.
- Use IAM roles and temporary credentials where appropriate.

---

## 👨‍💻 Project Category

AWS Cloud Computing | IAM | Identity Management | Access Control | Cloud Security
