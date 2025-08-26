# AWS S3 Static Site + CloudFront (OAC) + HTTPS

Deploy a fast, secure, and low-cost static website on **Amazon S3** fronted by **CloudFront** with **Origin Access Control (OAC)** and **TLS (ACM)**. Public access to the S3 bucket is blocked; CloudFront is the only reader.

## ✨ What this shows
- Production-ready static hosting on S3 with **CloudFront + OAC**
- **HTTPS** via ACM, HTTP → HTTPS redirect
- **Blocked public S3** (no public ACLs); CloudFront-only access
- Optional custom domain (Route 53) + caching best practices
- GitHub Actions CI: auto-sync `dist/` to S3

## 🧩 Architecture
```
Users ──▶ CloudFront (TLS) ──▶ OAC ──▶ S3 bucket (static site)
                    │
                    └─▶ (optional) Route 53 + ACM cert (us-east-1)
```

## 🛠️ Prerequisites
- AWS account (Free Tier ok)
- AWS CLI v2 configured (`aws configure`)
- ACM cert in **us-east-1** if using a custom domain
- (Optional) Route 53 hosted zone

## 📂 Project Structure
```
aws-s3-static-site/
  ├─ dist/                # your built static site (HTML/CSS/JS)
  ├─ infra/               # optional IaC (CDK/Terraform/CloudFormation)
  ├─ .github/workflows/deploy-static-site.yml
  ├─ README.md
  └─ LICENSE
```

## 🚀 Quick Start (CLI)
> Replace `YOUR_BUCKET_NAME`, `YOUR_DISTRIBUTION_ID`, `YOUR_REGION`, and `ACCOUNT_ID`.

1) **Create S3 bucket** (block public access, enable versioning & default encryption):
```bash
aws s3api create-bucket --bucket YOUR_BUCKET_NAME --region YOUR_REGION --create-bucket-configuration LocationConstraint=YOUR_REGION
aws s3api put-bucket-versioning --bucket YOUR_BUCKET_NAME --versioning-configuration Status=Enabled
aws s3api put-bucket-encryption --bucket YOUR_BUCKET_NAME --server-side-encryption-configuration '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"}}]}'
aws s3api put-public-access-block --bucket YOUR_BUCKET_NAME --public-access-block-configuration BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
```

2) **Create CloudFront distribution** (Origin = S3 bucket domain, **Origin Access Control (OAC)**):
- In console: CloudFront → Create Distribution  
  - Origin: `YOUR_BUCKET_NAME.s3.YOUR_REGION.amazonaws.com`
  - Create **OAC**, attach to origin
  - Viewer protocol policy: **Redirect HTTP to HTTPS**
  - (Optional) Custom domain + ACM cert (us-east-1)

3) **Restrict S3 to CloudFront (bucket policy)** — replace `DISTRIBUTION_ID` and `ACCOUNT_ID`:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowCloudFrontServicePrincipalReadOnly",
      "Effect": "Allow",
      "Principal": { "Service": "cloudfront.amazonaws.com" },
      "Action": ["s3:GetObject"],
      "Resource": "arn:aws:s3:::YOUR_BUCKET_NAME/*",
      "Condition": {
        "StringEquals": {
          "AWS:SourceArn": "arn:aws:cloudfront::ACCOUNT_ID:distribution/DISTRIBUTION_ID"
        }
      }
    }
  ]
}
```
Apply it:
```bash
aws s3api put-bucket-policy --bucket YOUR_BUCKET_NAME --policy file://bucket-policy.json
```

4) **Upload site content**
```bash
aws s3 sync ./dist s3://YOUR_BUCKET_NAME/ --delete
```

5) **(Optional) Invalidate cache**
```bash
aws cloudfront create-invalidation --distribution-id YOUR_DISTRIBUTION_ID --paths "/*"
```

## 🔐 Security Defaults
- S3 **Block Public Access** = ON  
- S3 default encryption = **AES-256**  
- Access limited by **CloudFront OAC** only  
- TLS enforced at CloudFront (HTTP → HTTPS)  
- (Optional) S3 Object Ownership = Bucket owner enforced

## 💸 Cost Notes
- S3 storage + requests (pennies for small sites)
- CloudFront data transfer (cheap at edge; first 1TB priced low)
- ACM cert is **free** on CloudFront

## ⚙️ GitHub Actions (auto-deploy from `main`)
`.github/workflows/deploy-static-site.yml` assumes you configure a GitHub OIDC role in AWS and store its ARN in `AWS_ROLE_ARN` repo secret.

## 🧪 Troubleshooting
- **403 from CloudFront**: Bucket policy not tied to your Distribution ARN or wrong origin domain.
- **No HTTPS for custom domain**: ACM cert must be in **us-east-1** for CloudFront.
- **S3 AccessDenied**: Ensure OAC is configured; do **not** use legacy OAI on new builds.

## 🗺️ Roadmap
- Add **Security Headers** via CloudFront response headers policy
- Add **CI: Lighthouse** performance checks
- Add **IaC** (CDK or Terraform) for one-click deploy

## 📜 License
MIT (see `LICENSE`)
