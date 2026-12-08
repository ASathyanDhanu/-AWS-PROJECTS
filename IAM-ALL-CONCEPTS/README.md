IAM USER
Step 1: Login AWS Account
Step 2: Select Region to MUMBAI
Step 3: Open IAM USER Panel
CREATE USER IN IAM
Step 1: Click on Create User
Step 2: Enter name of the user column "User1"
Step 3: Enable "Provide user access to the AWS Management Console - optional"
Step 4: Set custom password
Step 5: Enable "Users must create a new password at next sign-in - Recommended"
Step 6: Click Next
Step 7: In Set permissions Click "Add user to group"
Step 8: Click Next and Create User
Step 9: User will be created and Login details will be displayed in "Console sign-in details"
Step 10: Open Incognito Tab with URL https://065431567822.signin.aws.amazon.com/console
Step 11: Enter login details and change password
Step 12: For Access the service give permission from IAM User portal for that "(E.g AmazonEC2FullAccess)"
Step 13: Open user1 Account check EC2 it will open and create instance and check
Step 14: Instance id i-0918026ae80a706d8
Step 15: Connect terminal by SSH Cilent
OUTPUT:
<img width="1350" height="642" alt="1) user1_ec2" src="https://github.com/user-attachments/assets/f1b82072-fe9d-4ae3-9181-9c9bf5142b75" />
Create GROUP on IAM USER
Step 1: Click on IAM User groups
Step 2: Click on create group
Step 3: Enter name (server_team) of the group
Step 4: Add the user1 to group
Step 5: Click on Create user group
GROUP WILL BE CRAETED (server_team)
OUTPUT:
<img width="624" height="251" alt="2) IAM Group" src="https://github.com/user-attachments/assets/86952bb3-3489-48ba-abc5-9b9f11059b5a" />
Create Own Policy
Step 1: Click Create Policy
Step 2: Select service (E.g S3)
Step 3: Select "All Actions"
Step 4: In Resources select "All"
Step 5: Click on Next
Step 6: Enter policy name "cus_sathyah_s3_policy" Description - optional (cus_sathyah_s3_policy)
Step 7: Click on "Create Policy"
OUTPUT:
<img width="624" height="267" alt="3) 1 Cus policy" src="https://github.com/user-attachments/assets/5e2d66ab-f6e1-48e9-9400-b712365a0815" />
Add user2 to access the custom policy
Step 1: Click on Create User
Step 2: Enter name of the user column "User2"
Step 3: Enable "Provide user access to the AWS Management Console - optional"
Step 4: Set custom password
Step 5: Click Next
Step 6: In Set permissions Click "Attach policies directly"
Step 7: Select the own custom policy "cus_sathyah_s3_policy"
Step 8: Click Next and Create User
Step 9: User2 will be created and Login details will be displayed in "Console sign-in details"
Step 10: Open Incognito Tab with URL https://065431567822.signin.aws.amazon.com/console
Step 11: Login user2 with details
Step 12: In S3 Create bucket in the name of "user2demonov"
Step 13: In Object Ownership select "ACLs enabled"
Step 14: In Block Public Access settings for this bucket Unclick the "Block all public access" to show public
Step 15: Bucket Versioning MUST "Enable"
Step 16: Create bucket and the Bucket name is "user2demonov"
OUTPUT:
<img width="1338" height="675" alt="3) Cus_Policy S3" src="https://github.com/user-attachments/assets/9fb9131e-5447-4d6f-8414-4d45f96b0a4f" />
ROLE
Before create a Role Must create EC2 Instance and Bucket
Step 1: Open "ROLE" in IAM Panel
Step 2: Click on "Create Role"
Step 3: In Trusted entity type click on “AWS Service”
Step 4: In use case select EC2 (want to communicate from EC2 to access S3)
Step 5: Click on Next
Step 6: In permission policies select "AMAZONS3FULLACCESS"
Step 7: Click on Next
Step 8: Enter role name "cusroleec2tos3_sathyah"
Step 9: Click on "Create role" and role was created
Step 10: Open EC2 Select demo_user1 Instance and update IAM role (Select Instance (e.g demo_user1) --> Actions --> Security --> Modify IAM Role --> cusroleec2tos3_sathyah)
Step 11: Open terminal change to root user by "sudo -i"
Step 12: Enter "aws s3 ls" Command it will connect EC2 With my S3
OUTPUT:
<img width="1113" height="639" alt="4) IAM Role" src="https://github.com/user-attachments/assets/5ab3398c-6251-492d-9559-753335175116" />




