Deploying a Static Website on AWS S3

Step 1: Create an S3 Bucket
1.Navigate to the AWS S3 Console.
2.Click Create bucket.
3.Enter a unique Bucket Name (e.g., cs651-project1-part3-march6-2025-karthik).
4.Choose the AWS Region (e.g., US East (N. Virginia) us-east-1).
5.Under Object Ownership, select:
ACLs disabled (recommended)
Bucket owner enforced
6.Block Public Access Settings: Uncheck Block all public access (if hosting a public website).
7.Click Create bucket.
![](https://res.cloudinary.com/dkywed6i2/image/upload/v1741252562/Screenshot_2025-03-06_at_12.15.06_AM_s5yvtf.png)
![](https://res.cloudinary.com/dkywed6i2/image/upload/v1741252560/Screenshot_2025-03-06_at_12.15.36_AM_iwzvuh.png)
![](https://res.cloudinary.com/dkywed6i2/image/upload/v1741252562/Screenshot_2025-03-06_at_12.15.06_AM_s5yvtf.png)
![](https://res.cloudinary.com/dkywed6i2/image/upload/v1741252562/Screenshot_2025-03-06_at_12.17.11_AM_yel8vt.png)

Step 2: Enable Static Website Hosting
1.Open the newly created S3 bucket.
2.Go to the Properties tab.
3.Scroll down to Static website hosting.
4.Click Edit and enable Static website hosting.
5.Select Host a static website.
6.Set the Index Document (e.g., homepage.html).
(Optional) Set the Error Document (e.g., error.html).
7.Click Save Changes.
![](https://res.cloudinary.com/dkywed6i2/image/upload/v1741252563/Screenshot_2025-03-06_at_12.17.43_AM_r835uh.png)
![](https://res.cloudinary.com/dkywed6i2/image/upload/v1741252562/Screenshot_2025-03-06_at_12.15.43_AM_n1wsqm.png)
![](https://res.cloudinary.com/dkywed6i2/image/upload/v1741252564/Screenshot_2025-03-06_at_12.17.48_AM_mkmqcj.png)
![](https://res.cloudinary.com/dkywed6i2/image/upload/v1741252566/Screenshot_2025-03-06_at_12.18.00_AM_kemum3.png)
![](https://res.cloudinary.com/dkywed6i2/image/upload/v1741252566/Screenshot_2025-03-06_at_12.18.18_AM_ygvn7a.png)

Step 3: Configure Bucket Policy for Public Access
1.Go to the Permissions tab.

2.Scroll down to Bucket policy and click Edit.

3.Add the following JSON policy to allow public read access:

{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::cs651-project1-part3-march6-2025-karthik/*"
    }
  ]
}
4.Click Save changes.
![](https://res.cloudinary.com/dkywed6i2/image/upload/v1741252567/Screenshot_2025-03-06_at_12.24.03_AM_znjwe7.png)
![](https://res.cloudinary.com/dkywed6i2/image/upload/v1741252565/Screenshot_2025-03-06_at_12.20.12_AM_yxmu6a.png)

Step 4: Upload Files to S3 Bucket
1.Open the S3 bucket and navigate to the Objects tab.
2.Click Upload → Add files or Add folder.
3.Select the static website files (e.g., index.html, homepage.html, css/, images/).
4.Under Permissions, select:
Grant public-read access
5.Click Upload.
![](https://res.cloudinary.com/dkywed6i2/image/upload/v1741252566/Screenshot_2025-03-06_at_12.20.36_AM_ydduyw.png)
![](https://res.cloudinary.com/dkywed6i2/image/upload/v1741252566/Screenshot_2025-03-06_at_12.23.47_AM_pvqzpr.png)
![](https://res.cloudinary.com/dkywed6i2/image/upload/v1741252568/Screenshot_2025-03-06_at_12.24.36_AM_trf50o.png)

Step 5: Verify Website Deployment
1.Open the Objects tab in your S3 bucket.
2.Locate your homepage.html file.
3.Click the Object URL to open the website in a browser.
4.The website should be hosted now.

Attaching the screenshots of website

![](https://res.cloudinary.com/dkywed6i2/image/upload/v1741252573/Screenshot_2025-03-06_at_12.37.31_AM_gm02uf.png)
![](https://res.cloudinary.com/dkywed6i2/image/upload/v1741252571/Screenshot_2025-03-06_at_12.37.41_AM_tubmbe.png)
![](https://res.cloudinary.com/dkywed6i2/image/upload/v1741252569/Screenshot_2025-03-06_at_12.38.56_AM_koukxu.png)
