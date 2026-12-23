🔐 **AWS KMS – Asymmetric Data Encryption & Decryption**

A hands-on AWS security project demonstrating asymmetric encryption and decryption using AWS Key Management Service (KMS) and an Amazon Linux EC2 instance inside a custom VPC.

🏗️ **Architecture Overview**

<img width="1211" height="832" alt="image_39fbaa7" src="https://github.com/user-attachments/assets/a61e0714-ad67-4348-b03d-2193ac1574c4" />


**Key Components**

• Custom VPC (MY-KMS-VPC): Isolated network featuring Public (KMS-PUB-SN) and Private (KMS-PRI-SN) subnets, Internet Gateway (KMS-IGW), NAT Gateway (KMS-NAT), and custom Route Tables.

• Security & IAM: Security Group (MY-KMS-SG) allowing SSH/HTTP/HTTPS, and an IAM Role (KMS-Asymmetric-EC2-Role) with least-privilege permissions (KMS-Asymmetric-EC2-Policy).

• AWS KMS (mykms-assym-key): Asymmetric Customer Managed Key (CMK) where anyone with the Public Key can encrypt data, while only authorized principals can decrypt via the Private Key stored securely inside AWS KMS.


🚀 **Project Workflow**

1. Create Custom VPC & Security Group – Configure subnets, route tables, IGW, NAT Gateway, and security rules.

2. Launch EC2 & Attach IAM Role – Deploy an Amazon Linux instance in the public subnet and attach KMS-Asymmetric-EC2-Role.

3. Create Asymmetric KMS Key – Generate mykms-assym-key (RSA_2048 / ENCRYPT_DECRYPT) in AWS KMS.

4. Download Public Key – Retrieve the public key from KMS using the Key ID.

5. Encrypt Plaintext – Encrypt "Hello AWS KMS Asymmetric Encryption" locally using the downloaded public key.

6. Decrypt Ciphertext – Call the AWS KMS decrypt API using the Key ID to decrypt the ciphertext.

7. Verify Output – Confirm that the original plaintext message is successfully recovered.

💻 **Quick CLI Reference**

bash
# 1. Download the Public Key

aws kms get-public-key

--key-id <YOUR_KEY_ID>
  
  --output text 
  
  --query PublicKey | base64 --decode > public_key.der

# 2. Encrypt Plaintext Locally (OpenSSL)
echo -n "Hello AWS KMS Asymmetric Encryption" > plaintext.txt

openssl pkeyutl -encrypt 

-pubin -inform DER 

-inkey public_key.der 

-pkeyopt rsa_padding_mode:oaep 

-pkeyopt rsa_oaep_md:sha256 

-in plaintext.txt -out ciphertext.bin

# 3. Decrypt Ciphertext via AWS KMS

aws kms decrypt --key-id <YOUR_KEY_ID> 

--ciphertext-blob fileb://ciphertext.bin 

--encryption-algorithm RSAES_OAEP_SHA_256 

--output text --query Plaintext | base64 --decode

✅ **Result**

Original plaintext content is securely encrypted with the public key and accurately recovered using the AWS KMS private key without ever exposing the private key outside KMS.

🏷️ **Tags**

#**AWS** #**AWSKMS** #**EC2** #**VPC** #**CloudSecurity** #**Encryption** #**IAM** #**AWSCLI** #**DevOps** #**CloudComputing**
