
# AWS Static Website Hosting using S3 and CloudFront

## Project Overview
Deployed a static website using Amazon S3
and Amazon CloudFront.

## Architecture
architecture/architecture.png

## AWS Services Used
- Amazon S3
- Amazon CloudFront
- Origin Access Control (OAC)
- IAM and Bucket Policies

## How It Works
1. Visitor requests the website.
2. CloudFront receives the request.
3. CloudFront accesses private S3 using OAC.
4. S3 provides website files.
5. CloudFront delivers content over HTTPS.

## Security
- S3 Block Public Access enabled.
- Origin Access Control configured.
- Bucket policy restricted to CloudFront.
- HTTPS enabled.

## Deployment Steps
1. Create S3 bucket.
2. Upload website files.
3. Create CloudFront distribution.
4. Configure OAC.
5. Configure S3 bucket policy.
6. Set index.html as default root object.
7. Test CloudFront URL.

## Live Website
https://dlh7jnt4mzo3c.cloudfront.net/index.html

## Screenshots
See the screenshots folder.
    
## What I Learned
- AWS S3
- CloudFront CDN
- Origin Access Control
- Bucket Policies
- HTTPS
- Caching
- Git and GitHub
