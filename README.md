\# Cloud Resume Challenge — Manaswini



🌐 Live site: https://dlu2wfap5x5zr.cloudfront.net

💻 GitHub: https://github.com/manaswini111/Manaswini\_cloud\_resume



\## What it does

A live resume website with a real visitor counter

powered by a fully serverless AWS backend.



\## AWS Services Used

\- S3 — hosts the resume files

\- CloudFront — global CDN + HTTPS

\- Lambda — serverless visitor counter logic

\- DynamoDB — stores visitor count

\- API Gateway — public URL for Lambda

\- IAM — least-privilege security

\- CloudWatch + SNS — monitors Lambda errors

\- Terraform — all infrastructure as code

\- GitHub Actions — auto-deploys on every push



\## What I learned

\- IAM least-privilege prevents over-permissioned functions

\- CORS must be enabled on API Gateway for browsers to work

\- Terraform rebuilds everything in 3 minutes with one command

\- CI/CD means every git push auto-deploys to live site

\## Architecture

!\[Architecture Diagram](architecture.png)

