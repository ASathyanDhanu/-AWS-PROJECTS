**🪣 Amazon S3 Bucket Creation & Configuration**


**📖 Project Overview**

This project demonstrates how to create, configure, and verify an Amazon Simple Storage Service (Amazon S3) bucket using the AWS Management Console (along with equivalent AWS CLI commands). It covers fundamental cloud storage concepts including globally unique bucket naming, region selection, object ownership, public access security controls, and versioning.

**🏗️ Architecture Diagram**

<img width="1264" height="843" alt="AWS S3 BUCKET" src="https://github.com/user-attachments/assets/0a74269d-6f64-408f-86ee-9bdf93c9c9d1" />


**🛠️ AWS Services Used**

• Amazon S3 (Simple Storage Service): Scalable object storage service used to store and retrieve data from anywhere on the web.

• AWS Management Console: Web-based user interface for provisioning and managing AWS resources.

• AWS CLI (Optional Automation): Command-line interface for creating and configuring S3 buckets programmatically.


**🚀 Project Implementation (AWS Management Console)**


**Step 1: Login to AWS**

• Open the AWS Management Console and sign in using your AWS account credentials.

**Step 2: Open S3**

• In the AWS Console search bar, search for S3 and select Amazon S3 to open the S3 dashboard.

**Step 3: Initiate Bucket Creation**

• Click the Create bucket button.

**Step 4: Enter Bucket Name**

• Provide a globally unique bucket name (following DNS-compliant naming conventions, e.g., sathaya2026).

**Step 5: Select AWS Region**

• Choose the target AWS Region closest to your users or application requirements (for example, Asia Pacific (Mumbai) ap-south-1).

**Step 6: Configure Object Ownership**

• Review the Object Ownership settings (default: ACLs disabled — recommended for modern bucket-level policy management).

**Step 7: Configure Public Access Settings**

• Keep Block all public access enabled by default to protect data from unintended exposure, unless public access is explicitly required for static hosting or public asset delivery.

**Step 8: Configure Bucket Versioning**

• Choose whether to Enable or Disable Bucket Versioning to preserve, retrieve, and restore every version of objects stored in the bucket.

**Step 9: Create Bucket**

• Review all selected configurations and click Create bucket.

**Step 10: Verify Bucket**

• Confirm that the newly created bucket appears in the Buckets list on the Amazon S3 dashboard with the selected AWS Region and access status.


**✅ Project Outcome**

• Successfully created and configured an Amazon S3 bucket via the AWS Management Console.

<img width="1068" height="602" alt="Screenshot 2026-11-25 145453" src="https://github.com/user-attachments/assets/0243c1f6-765f-4617-aa97-4b66091f3d5d" />

• Gained hands-on familiarity with essential S3 security settings (Block Public Access, Object Ownership), data protection options (Bucket Versioning), and AWS CLI automation.

**👤 Author**

• Sathyah — AWS Cloud & DevOps Hands-On Projects
