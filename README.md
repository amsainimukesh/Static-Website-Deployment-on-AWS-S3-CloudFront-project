# Static Website Deployment on AWS S3 + CloudFront

A minimal static site deployed automatically to **Amazon S3** and distributed via **CloudFront** using **GitHub Actions**.

## 🧱 What this repo includes
- `/site` — your static HTML/CSS
- GitHub Actions workflow to:
  - Sync files to S3
  - Invalidate CloudFront cache

## ✅ Prerequisites
- AWS account
- An S3 bucket (example: `my-static-site-123`)
- A CloudFront distribution with the S3 bucket as origin (optional but recommended)
- An IAM user with programmatic access (or use OIDC if you prefer)

### Minimum IAM policy for CI (example)
Grant these to the user/role used by GitHub Actions (adjust to your bucket & distribution):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "S3Sync",
      "Effect": "Allow",
      "Action": ["s3:PutObject","s3:PutObjectAcl","s3:DeleteObject","s3:ListBucket"],
      "Resource": [
        "arn:aws:s3:::YOUR_BUCKET_NAME",
        "arn:aws:s3:::YOUR_BUCKET_NAME/*"
      ]
    },
    {
      "Sid": "CloudFrontInvalidate",
      "Effect": "Allow",
      "Action": ["cloudfront:CreateInvalidation"],
      "Resource": "*"
    }
  ]
}

