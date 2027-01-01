# Task 1: Static Website Hosting & CDN Delivery

## What I built
A responsive React login page, hosted as a static website in an AWS S3 bucket (Mumbai, ap-south-1) and delivered globally through Amazon CloudFront (CDN).

## Steps
1. Built a React login page and created a production build.
2. Created an S3 bucket in ap-south-1 and uploaded the build files.
3. Created a CloudFront distribution with the S3 bucket as its origin.
4. Tested the site through the CloudFront URL to confirm it loads.
5. [Optional: Set up a custom domain and SSL certificate with AWS Certificate Manager. Delete this step if not done.]

## Result
The login page loads from the CloudFront URL over HTTP(S), served from the CDN edge.

## Screenshots
- task1-s3-bucket.png: S3 bucket with uploaded files
- task1-cloudfront.png: CloudFront distribution
- task1-site-live.png: Login page loading from the CloudFront URL

## Tools
AWS S3, Amazon CloudFront, React
