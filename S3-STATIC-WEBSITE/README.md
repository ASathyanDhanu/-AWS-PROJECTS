Hosting a Static Website on AWS Amazon S3 by creating an S3 bucket, enabling static website hosting, uploading HTML files, configuring public access permissions, and accessing the website through the S3 website endpoint.
Step 1: Open bucket
Step 2: Check Properties and Enable Static website hosting and Hosting type Select "Host a static website"
Step 3: Copy URL in Bucket website endpoint and run it show error because no index.html in the bucket
Step 4: Add index.html file
Step 5: Select the uploaded file
Step 6: In permission click "Grant public-read access"
Step 7: In Properties Select Storage class "STANDRAD"
Step 8: Click Upload and add file
Step 9: Refresh the URL (http://sathaya2026.s3-website.ap-south-1.amazonaws.com) and see the result
<img width="869" height="335" alt="Screenshot 2026-11-25 145438" src="https://github.com/user-attachments/assets/617076a8-554f-4e16-a4f2-30536b5c5de7" />
