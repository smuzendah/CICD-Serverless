# Serverless Web API on AWS 🚀 (Lambda + API Gateway + DynamoDB + CodePipeline)

This project is a serverless API hosted entirely on AWS. It uses API Gateway to expose a REST endpoint, AWS Lambda for compute, and DynamoDB for persistence.  
A full CI/CD pipeline is included using AWS CodePipeline & GitHub source integration.

✅ Fully serverless  
✅ Infrastructure as Code using CloudFormation  
✅ Continuous Deployment (automatic redeploy when pushing to GitHub)  
✅ Simple CRUD-style API for storing & retrieving items in DynamoDB  

---

## 🏗 Architecture

| Component | Description |
|----------|-------------|
| **API Gateway** | Public REST API endpoint |
| **Lambda Function** | Python app triggered by API Gateway |
| **DynamoDB Table** | Stores API data (primary key: `id`) |
| **S3** | Stores Lambda build artifacts |
| **CodePipeline** | Automates deployments |
| **GitHub Source** | Code repository and trigger for CI/CD |

---

## 📌 Prerequisites

Before deploying, ensure you have:

✅ AWS CLI installed & configured  
✅ CloudFormation permissions  
✅ DynamoDB, Lambda, API Gateway access  
✅ GitHub Token stored in SSM Parameter Store  

Create your GitHub OAuth token in SSM:
```bash
aws ssm put-parameter \
  --name "/github/token" \
  --value "YOUR_TOKEN_HERE" \
  --type "SecureString"

📦 project-root
 ┣ 📂 src
 ┃ ┗ 📜 app.py
 ┣ 📜 template.yaml (CloudFormation Template)
 ┣ 📜 requirements.txt
 ┗ 📜 README.md
