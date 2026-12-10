**🌐 Hosting a Static Website on Amazon S3**

**📖 Project Overview**

This project demonstrates how to host a static website on Amazon Simple Storage Service (Amazon S3) without provisioning or managing any web servers. It walks through enabling Static Website Hosting, testing the initial Bucket Website Endpoint behavior prior to uploading content, uploading an index.html file with Public-Read Access and the STANDARD storage class, and serving the live webpage over HTTP.

**🏗️ Architecture Diagram**

<img width="1536" height="1024" alt="AWS S3 Static Website Hosting Guide (1)" src="https://github.com/user-attachments/assets/c987b6cc-152d-4602-b255-7c402a13ed21" />

**🛠️ AWS Services & Features Used**

• Amazon S3 (Simple Storage Service): Serverless object storage configured to serve static web assets (HTML, CSS, JS, images).

• S3 Static Website Hosting: Built-in S3 feature that exposes a public HTTP website endpoint (s3-website.<region>.amazonaws.com).

• S3 Standard Storage Class: High-durability, low-latency storage tier designed for frequently accessed website files.

• Object ACLs / Public-Read Permissions: Grants anonymous internet users READ access to render index.html in a web browser.

**📄 Sample index.html Used**

html
<!DOCTYPE html>
<html>
<head>
    <title>My First Page</title>
</head>
<body>
    <h1>Hello World</h1>
    <p>This is a simple HTML page.</p>
</body>
</html>

Use code with caution.


**🚀 Step-by-Step Implementation**


****Step 1**: Open the S3 Bucket**

• Sign in to the AWS Management Console, navigate to Amazon S3, and open your bucket (sathaya2026 in ap-south-1).

****Step 2**: Enable Static Website Hosting**

• Go to the Properties tab and scroll down to Static website hosting.

• Click Edit, select Enable, and choose Host a static website as the hosting type.

• Specify index.html as the Index document and save changes.

****Step 3**: Test the Bucket Website Endpoint (Expected 404 Error)**

• Copy the generated Bucket website endpoint URL:text http://xxxx2026.s3-website.ap-south-1.amazonaws.com Use code with caution.

• Open the URL in a browser. At this stage, it returns a 404 Not Found (NoSuchKey) error because index.html has not yet been uploaded to the bucket.

****Step 4**: Add index.html File**

• Navigate to the Objects tab, click Upload, and select your local index.html file.

****Step 5**: Select the Uploaded File**

• Highlight or expand the index.html file entry in the upload queue to configure its object-level settings prior to finalizing the upload.

****Step 6**: Grant Public-Read Access**

• Expand the Permissions section during upload (or under the object's permissions settings) and select Grant public-read access so browsers can view the webpage.

****Step 7**: Select Storage Class (STANDARD)**

• Expand the Properties section and set the Storage class to STANDARD for optimal performance and frequent web traffic access.

**Step 8: Upload the File**

• Review the upload summary and click Upload to publish index.html to the sathaya2026 bucket.

**Step 9: Refresh the Website Endpoint & Verify**

• Return to your browser tab and refresh the Bucket website endpoint:text http://xxxxx2026.s3-website.ap-south-1.amazonaws.com

Use code with caution.

• The browser now successfully renders the live webpage (Hello World — This is a simple HTML page.) with an HTTP 200 OK response!

**✅ Project Outcome**

<img width="869" height="335" alt="Screenshot 2026-11-25 145438" src="https://github.com/user-attachments/assets/617076a8-554f-4e16-a4f2-30536b5c5de7" />

**💡 Key Takeaways & Best Practices**

• Object URL vs. Bucket Website Endpoint: Direct Object URLs (https://<bucket>.s3.<region>.amazonaws.com/index.html) retrieve individual files via REST API endpoints, whereas Bucket Website Endpoints (http://<bucket>.s3-website.<region>.amazonaws.com) automatically resolve root index documents (index.html) and custom error pages.

• Production Enhancement: Because S3 website endpoints only support HTTP, production workloads should place Amazon CloudFront in front of S3 to enable HTTPS (SSL/TLS), custom domains via Route 53, and global edge caching.

**👤 Author**

• Sathyah — AWS Cloud & DevOps Portfolio
