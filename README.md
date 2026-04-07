# ☁️ Cloud Resume Challenge — Manaswini Upadhyayula

> A fully serverless, production-grade resume website built entirely on AWS — with a live visitor counter, Infrastructure as Code, and automated CI/CD deployments.

🌐 **Live Site:** https://dlu2wfap5x5zr.cloudfront.net/
💻 **GitHub:** https://github.com/manaswini111/Manaswini_cloud_resume

---

## 📖 Table of Contents

- [What Is This Project?](#what-is-this-project)
- [Architecture Overview](#architecture-overview)
- [AWS Services Used](#aws-services-used)
- [Phase-by-Phase Guide](#phase-by-phase-guide)
  - [Phase 1 — HTML/CSS Resume](#phase-1--htmlcss-resume)
  - [Phase 2 — Host on AWS (S3 + CloudFront)](#phase-2--host-on-aws-s3--cloudfront)
  - [Phase 3 — Visitor Counter Backend](#phase-3--visitor-counter-backend)
  - [Phase 4 — Infrastructure as Code (Terraform)](#phase-4--infrastructure-as-code-terraform)
  - [Phase 5 — CI/CD Pipeline (GitHub Actions)](#phase-5--cicd-pipeline-github-actions)
  - [Phase 6 — Monitoring (CloudWatch)](#phase-6--monitoring-cloudwatch)
- [How to Deploy This Project Yourself](#how-to-deploy-this-project-yourself)
- [Key Concepts Learned](#key-concepts-learned)
- [Common Mistakes & Fixes](#common-mistakes--fixes)

---

## What Is This Project?

The **Cloud Resume Challenge** is a real-world cloud project created by Forrest Brazeal. The goal is to build and host a resume website using AWS cloud services — not just write them on a resume, but actually use them.

This project proves you can:
- Build and deploy a **static website** on AWS
- Create a **serverless backend** (no servers to manage!)
- Write **Infrastructure as Code** (rebuild everything in 3 minutes with one command)
- Automate deployments with a **CI/CD pipeline** (push code → live site updates automatically)

---

## Architecture Overview

```
                        ┌─────────────────────────────────────┐
                        │           USER'S BROWSER             │
                        └───────────────┬─────────────────────┘
                                        │
                          Opens your CloudFront link
                                        │
                        ┌───────────────▼─────────────────────┐
                        │           CLOUDFRONT                 │
                        │   (Global CDN + HTTPS security)      │
                        └───────────────┬─────────────────────┘
                                        │
                           Serves your resume files
                                        │
                        ┌───────────────▼─────────────────────┐
                        │            S3 BUCKET                 │
                        │  index.html | style.css | script.js  │
                        └─────────────────────────────────────┘

                 JavaScript on page also calls the visitor counter:

                        ┌─────────────────────────────────────┐
                        │           USER'S BROWSER             │
                        └───────────────┬─────────────────────┘
                                        │
                          fetch("https://.../count")
                                        │
                        ┌───────────────▼─────────────────────┐
                        │          API GATEWAY                 │
                        │   Public URL → routes to Lambda      │
                        └───────────────┬─────────────────────┘
                                        │
                                 Triggers function
                                        │
                        ┌───────────────▼─────────────────────┐
                        │             LAMBDA                   │
                        │   Python code: reads count,          │
                        │   adds 1, saves it, returns it       │
                        └───────────────┬─────────────────────┘
                                        │
                              Reads & writes count
                                        │
                        ┌───────────────▼─────────────────────┐
                        │            DYNAMODB                  │
                        │   Table: visitor-count               │
                        │   Item:  { id: "visits", count: 47 } │
                        └─────────────────────────────────────┘
                                        │
                             Monitored for errors by
                                        │
                        ┌───────────────▼─────────────────────┐
                        │           CLOUDWATCH                 │
                        │   Alarm → SNS → Email alert          │
                        └─────────────────────────────────────┘
```

---

## AWS Services Used

| Service | What It Does In This Project | Why We Use It |
|---|---|---|
| **S3** | Stores the HTML, CSS, JS files | Cheapest, most reliable static file storage |
| **CloudFront** | Delivers files fast worldwide + adds HTTPS | 400+ global edge locations; free SSL certificate |
| **Lambda** | Runs the visitor counter Python code | Serverless — no server to manage; costs nearly ₹0 |
| **DynamoDB** | Stores the visitor count number | Managed NoSQL DB; handles millions of reads/writes |
| **API Gateway** | Gives Lambda a public internet URL | Lambda has no public address by default |
| **IAM** | Controls permissions (who can access what) | Least-privilege security — Lambda only accesses DynamoDB |
| **CloudWatch** | Monitors Lambda for errors and alerts via email | Production monitoring — catch problems immediately |
| **Terraform** | Writes all infrastructure as code | Rebuild everything in 3 minutes; version-controlled |
| **GitHub Actions** | Auto-deploys on every `git push` | CI/CD — no manual uploading to S3 ever again |

---

## Phase-by-Phase Guide

---

### Phase 1 — HTML/CSS Resume

**What:** Build your resume as a webpage using HTML and CSS.

**Why:** Recruiters can visit a live link instead of downloading a PDF. It shows you can write front-end code.

**What to do:**
1. Create `index.html` with your resume content (name, education, skills, experience)
2. Create `style.css` for styling (colors, fonts, layout)
3. Create `script.js` for the visitor counter (add this placeholder for now):
   ```html
   <span id="visitor-count">...</span>
   ```
4. Test locally by opening `index.html` in your browser

**Key things to include in your HTML:**
- A `<span id="visitor-count">` where the live counter will appear
- A `<script src="script.js"></script>` tag before `</body>`

---

### Phase 2 — Host on AWS (S3 + CloudFront)

**What:** Upload your resume files to AWS and make them available on the internet.

**Why:** Your resume needs to be publicly accessible. S3 hosts the files; CloudFront makes it fast and secure.

#### Step 1 — Create S3 Bucket

1. Go to AWS Console → search **S3** → **Create bucket**
2. Bucket name: `yourname-resume` (all lowercase, no spaces)
3. Region: `us-east-1` (US East N. Virginia)
4. **Uncheck** "Block all public access" + acknowledge the warning
5. Leave all other settings as default → **Create bucket**
6. Upload your 3 files: `index.html`, `style.css`, `script.js`
7. Go to **Properties** tab → scroll down → **Static website hosting** → **Edit**
   - Enable it
   - Index document: `index.html`
   - Save

8. Go to **Permissions** tab → **Bucket Policy** → paste this (replace `yourname-resume`):
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [{
       "Effect": "Allow",
       "Principal": "*",
       "Action": "s3:GetObject",
       "Resource": "arn:aws:s3:::yourname-resume/*"
     }]
   }
   ```

#### Step 2 — Create CloudFront Distribution

1. Go to AWS Console → search **CloudFront** → **Create distribution**
2. Origin domain: select your S3 bucket from the dropdown
3. Viewer protocol policy: **Redirect HTTP to HTTPS**
4. Leave other settings as default → **Create distribution**
5. Wait 5–10 minutes until status changes to **Enabled**
6. Copy your **Distribution domain name** (looks like `abc123.cloudfront.net`)

✅ Open that link — your resume is live on the internet!

#### Step 3 — Set Billing Alarm

1. Go to AWS Console → search **Budgets** → **Create budget**
2. Type: **Monthly cost budget**
3. Amount: `$1`
4. Add your email for alerts → **Create**

✅ You'll get an email if AWS ever charges you anything.

---

### Phase 3 — Visitor Counter Backend

**What:** Build a real backend that counts and displays how many people visited your resume.

**Why:** Shows you can build serverless cloud applications — the same architecture used by real companies.

**How it works:**
```
Page loads → JavaScript calls API Gateway URL
           → API Gateway triggers Lambda
           → Lambda reads count from DynamoDB, adds 1, saves it
           → Returns the new count → Displayed on your page
```

#### Step 1 — Create DynamoDB Table

1. Go to AWS Console → search **DynamoDB** → **Create table**
2. Table name: `visitor-count`
3. Partition key: `id` (type: String)
4. Leave other settings as default → **Create table**
5. Click your table → **Explore items** → **Create item**
6. Set `id` = `visits` (String)
7. Add new attribute → Number → name: `count`, value: `0`
8. **Create item**

#### Step 2 — Create Lambda Function

1. Go to AWS Console → search **Lambda** → **Create function**
2. Function name: `visitor-counter`
3. Runtime: **Python 3.12**
4. Click **Create function**
5. Delete the default code and paste this:
   ```python
   import boto3
   import json
   
   dynamodb = boto3.resource('dynamodb')
   table = dynamodb.Table('visitor-count')
   
   def lambda_handler(event, context):
       response = table.update_item(
           Key={'id': 'visits'},
           UpdateExpression='ADD #count :inc',
           ExpressionAttributeNames={'#count': 'count'},
           ExpressionAttributeValues={':inc': 1},
           ReturnValues='UPDATED_NEW'
       )
       count = int(response['Attributes']['count'])
       return {
           'statusCode': 200,
           'headers': {'Access-Control-Allow-Origin': '*'},
           'body': json.dumps({'count': count})
       }
   ```
6. Click **Deploy**

#### Step 3 — Give Lambda Permission to Access DynamoDB (IAM)

1. In your Lambda function → **Configuration** tab → **Permissions**
2. Click the **Role name** link (opens IAM)
3. **Add permissions** → **Attach policies**
4. Search `AmazonDynamoDBFullAccess` → check the box → **Add permissions**

> 💡 **Why IAM?** This is called "least-privilege" — Lambda only gets access to what it needs. This is a core cloud security concept asked in every interview.

#### Step 4 — Create API Gateway

1. Go to AWS Console → search **API Gateway** → **Create API**
2. Choose **HTTP API** → **Build**
3. Add integration → Lambda → select `visitor-counter`
4. API name: `visitor-counter-api`
5. Route: Method = `GET`, Path = `/count`
6. Click through → **Create**
7. Go to **CORS** → Configure:
   - Allow origin: `*`
   - Allow methods: `GET`
8. Go to **Stages** → copy your **Invoke URL**

Test it in your browser: `https://YOUR-API-ID.execute-api.us-east-1.amazonaws.com/count`

You should see: `{"count": 1}` ✅

#### Step 5 — Connect to Your Resume Page

In `script.js`, add this code:
```javascript
fetch('https://YOUR-API-URL/count')
  .then(res => res.json())
  .then(data => {
    document.getElementById('visitor-count').innerText = data.count;
  });
```

Re-upload `script.js` to S3. Invalidate CloudFront cache:
1. CloudFront → your distribution → **Invalidations** → **Create invalidation**
2. Path: `/*` → **Create**

Open your CloudFront link — the visitor count should now be live! 🎉

---

### Phase 4 — Infrastructure as Code (Terraform)

**What:** Write code that automatically creates all your AWS infrastructure.

**Why:** Instead of clicking buttons in the AWS console, you write `.tf` files. Anyone can clone your repo and recreate your entire infrastructure in 3 minutes with one command.

**The big difference:**
| Without Terraform | With Terraform |
|---|---|
| 2 hours of clicking in AWS console | `terraform apply` — done in 3 minutes |
| Hard to repeat or share | Anyone can clone and deploy |
| Easy to forget a setting | Everything is documented in code |
| "Trust me I built it" | Show your code as proof |

#### Step 1 — Install Tools

**Install AWS CLI:**
1. Download from: https://awscli.amazonaws.com/AWSCLIV2.msi
2. Install → open Command Prompt → verify: `aws --version`
3. Configure with your AWS credentials:
   ```
   aws configure
   ```
   Enter your Access Key ID, Secret Key, region (`us-east-1`), output format (`json`)

   > Get your keys: AWS Console → your name → Security credentials → Access keys → Create access key

**Install Terraform:**
1. Download from: https://developer.hashicorp.com/terraform/install (Windows AMD64)
2. Extract the zip — copy `terraform.exe` to `C:\Windows\System32\`
3. Open a new Command Prompt → verify: `terraform --version`

#### Step 2 — Create Project Folder & Files

```powershell
mkdir C:\cloud-resume
cd C:\cloud-resume
```

Create `main.tf` (Terraform infrastructure code) and `lambda_function.py` (Python code).

Your `main.tf` defines all AWS resources:
- S3 bucket + public access settings + bucket policy
- CloudFront distribution
- DynamoDB table
- IAM role + policy (least-privilege for Lambda)
- Lambda function
- API Gateway (HTTP API + route + stage + Lambda permission)

#### Step 3 — Deploy with Terraform

```powershell
# Download AWS provider plugin (do once)
terraform init

# Preview what will be created (no changes made)
terraform plan

# Actually create everything in AWS
terraform apply
# Type "yes" when prompted
```

After `apply` completes, Terraform prints your live CloudFront URL and API Gateway URL.

#### Step 4 — Destroy & Rebuild (optional but impressive demo)

```powershell
# Delete EVERYTHING in AWS
terraform destroy

# Rebuild EVERYTHING from scratch
terraform apply
```

This proves your infrastructure is truly reproducible as code.

---

### Phase 5 — CI/CD Pipeline (GitHub Actions)

**What:** Automatically deploy your website every time you push code to GitHub.

**Why:** In real companies, nobody manually uploads files to production. Every code change goes through an automated pipeline. This shows you understand modern DevOps practices.

**What happens:**
```
You run: git push
         ↓
GitHub Actions detects the push
         ↓
Automatically runs your deploy workflow:
  1. Syncs files to S3
  2. Invalidates CloudFront cache
         ↓
Your live site is updated in ~2 minutes ✅
No manual steps. No clicking. Fully automated.
```

#### Step 1 — Push Code to GitHub

```powershell
git init
git add .
git commit -m "initial commit"
git branch -M main
git remote add origin https://github.com/yourusername/your-repo.git
git push -u origin main
```

> ⚠️ **Important:** Add a `.gitignore` file to avoid pushing the `.terraform/` folder (838MB — GitHub will reject it).
>
> Contents of `.gitignore`:
> ```
> .terraform/
> *.tfstate
> *.tfstate.backup
> lambda_function.zip
> ```

#### Step 2 — Add AWS Credentials to GitHub Secrets

1. Go to your GitHub repo → **Settings** → **Secrets and variables** → **Actions**
2. Add two secrets:
   - `AWS_ACCESS_KEY_ID` → your AWS access key
   - `AWS_SECRET_ACCESS_KEY` → your AWS secret key

#### Step 3 — Create the Workflow File

Create `.github/workflows/deploy.yml`:

```yaml
name: Deploy Resume

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1

      - name: Sync to S3
        run: aws s3 sync . s3://your-bucket-name --exclude ".git/*" --exclude ".github/*" --exclude "*.tf" --exclude "*.py"

      - name: Invalidate CloudFront cache
        run: aws cloudfront create-invalidation --distribution-id YOUR_DISTRIBUTION_ID --paths "/*"
```

Push this file → go to GitHub → **Actions** tab → watch it turn green ✅

**Test it:** Change one word in `index.html`, run `git push` — your live site updates automatically!

---

### Phase 6 — Monitoring (CloudWatch)

**What:** Set up an alarm that emails you if your Lambda function ever has an error.

**Why:** In production, you need to know immediately if something breaks. This is called observability — a key DevOps skill.

#### Steps:

1. Go to AWS Console → **CloudWatch** → **Alarms** → **Create Alarm**
2. Click **Select metric** → **Lambda** → **By Function Name**
3. Find `visitor-counter-tf` → select **Errors** metric
4. Set condition: **Greater/Equal >= 1**
5. Click **Create new SNS topic**
   - Topic name: `lambda-error-alerts`
   - Email: your email address
6. Click **Create topic**
7. Alarm name: `lambda-error-alarm` → **Create alarm**
8. **Check your email** → click "Confirm subscription"

✅ Now if Lambda ever throws an error, you get an email within 5 minutes.

---

## How to Deploy This Project Yourself

**Prerequisites:**
- AWS account (free tier is sufficient — this project costs ₹0)
- Terraform installed
- AWS CLI configured with your credentials
- Git installed

**Steps:**

```powershell
# 1. Clone the repo
git clone https://github.com/manaswini111/Manaswini_cloud_resume.git
cd Manaswini_cloud_resume

# 2. Deploy all AWS infrastructure
terraform init
terraform apply

# 3. Upload website files to S3 (use bucket name from terraform output)
aws s3 sync . s3://YOUR_BUCKET_NAME --exclude "*.tf" --exclude ".git/*"

# 4. Open the CloudFront URL from terraform output in your browser
```

Total time: ~10 minutes. Total cost: ₹0 (within AWS free tier).

---

## Key Concepts Learned

**Serverless Computing**
Lambda functions run only when called. You don't pay for idle time. No servers to patch or maintain. This is how modern applications scale to millions of users.

**IAM Least-Privilege**
Lambda was given permission only to access DynamoDB — nothing else. This limits the blast radius if credentials are ever compromised. Every cloud security interview asks about this.

**Infrastructure as Code**
Terraform lets you version-control your infrastructure the same way you version-control your code. If your AWS account is deleted tomorrow, you can rebuild everything from scratch in 3 minutes.

**CI/CD**
Every `git push` triggers an automated pipeline that deploys to production. No manual steps. This is how every professional software team ships code.

**CORS (Cross-Origin Resource Sharing)**
The browser blocks JavaScript from calling APIs on different domains by default. We configured CORS headers on API Gateway to allow our CloudFront domain to call our API. This is a common debugging challenge.

**CDN (Content Delivery Network)**
CloudFront has edge servers in 400+ cities worldwide. When someone in Tokyo visits your resume, they get it from a nearby server — not from your S3 bucket in Virginia. This is why global websites load fast everywhere.

---

## Common Mistakes & Fixes

| Problem | Cause | Fix |
|---|---|---|
| `git push` rejected (file too large) | `.terraform/` folder (838MB) committed to git | Add `.terraform/` to `.gitignore`, run `git rm -r --cached .terraform/` |
| Visitor counter shows `...` and never updates | CORS not configured on API Gateway | Enable CORS, allow origin `*`, allow method `GET` |
| Resume page shows unstyled HTML (no CSS) | Only `index.html` uploaded to S3, not `style.css` and `script.js` | Upload all 3 files to S3 |
| S3 bucket creation fails | Bucket name has uppercase letters or spaces | Use only lowercase letters, numbers, and hyphens |
| Terraform can't connect to AWS | `aws configure` not run | Run `aws configure` with your Access Key and Secret Key |
| CloudFront shows old version after update | CDN cache not cleared | Create CloudFront invalidation with path `/*` |
| Lambda can't access DynamoDB | IAM role missing DynamoDB permission | Attach `AmazonDynamoDBFullAccess` policy to Lambda's IAM role |

---

## Project Structure

```
cloud-resume/
├── index.html              # Resume webpage
├── style.css               # Styling
├── script.js               # Visitor counter JavaScript
├── main.tf                 # Terraform: all AWS infrastructure as code
├── lambda_function.py      # Python: visitor counter logic
├── .gitignore              # Excludes .terraform/, *.tfstate, *.zip
├── architecture.svg        # Architecture diagram
├── README.md               # This file
└── .github/
    └── workflows/
        └── deploy.yml      # GitHub Actions CI/CD pipeline
```

---

## Results

- ✅ Resume is live and publicly accessible via HTTPS
- ✅ Visitor counter updates in real time on every page visit
- ✅ Entire infrastructure reproducible with `terraform apply`
- ✅ Every code push auto-deploys via GitHub Actions
- ✅ Errors monitored and alerted via CloudWatch + SNS
- ✅ Zero cost — running entirely within AWS Free Tier

---

*Built as part of the [Cloud Resume Challenge](https://cloudresumechallenge.dev) by Forrest Brazeal.*