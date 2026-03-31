# CI/CD Pipeline Debugger

An AI-powered bot that automatically diagnoses CI/CD pipeline failures and posts root-cause analysis with suggested fixes directly on your GitHub Pull Requests.

No UI. No dashboard. Just a silent backend service that wakes up when a build fails, figures out what went wrong, and tells you how to fix it.

---

## How It Works

1. Developer pushes code to GitHub
2. GitHub Actions pipeline runs (lint → test → build → deploy)
3. Pipeline fails
4. GitHub fires a webhook to our API Gateway endpoint
5. AWS Lambda (running as a Docker container) pulls the failure logs
6. Logs are sent to Claude (Anthropic API) for analysis
7. Bot posts a diagnosis + fix as a PR comment
8. Developer reads, fixes, pushes — cycle restarts

---

## Tech Stack

|     Technology     |                        Role                           |
|--------------------|-------------------------------------------------------|
| **GitHub Actions** | CI/CD orchestration — lint, test, build, deploy       |
| **Docker**         | Multi-stage containerization for Lambda deployment    |
| **AWS Lambda**     | Serverless compute — runs the debugger on demand      |
| **API Gateway**    | Public HTTPS endpoint for GitHub webhooks             |
| **AWS ECR**        | Docker image registry                                 |
| **Terraform**      | Infrastructure as Code — provisions all AWS resources |
| **Claude API**     | LLM for intelligent log analysis                      |

> The LLM layer is built as a swappable adapter. To switch from Claude to any other model, only `llm_client.py` needs to change.

---

## Architecture

```
GitHub (PR push)
    │
    ▼
GitHub Actions (lint → test → docker build → push ECR → deploy)
    │
    ▼ (on failure)
GitHub Webhook
    │
    ▼
API Gateway → Lambda (Dockerized) → Claude API
    │
    ▼
PR Comment (root cause + suggested fix)
```

All AWS infrastructure is provisioned and managed via Terraform through a separate CI/CD pipeline.

---

## Project Structure

```
ci-cd-debugger/
├── bootstrap/                  # One-time manual Terraform (S3, DynamoDB, IAM)
│   ├── main.tf
│   ├── variables.tf
│   └── outputs.tf
├── infra/                      # Main infra (automated via GitHub Actions)
│   ├── main.tf
│   ├── lambda.tf
│   ├── api_gateway.tf
│   ├── ecr.tf
│   ├── iam.tf
│   ├── variables.tf
│   └── outputs.tf
├── app/                        # Lambda application
│   ├── handler.py
│   ├── github_client.py
│   ├── log_parser.py
│   ├── llm_client.py
│   ├── prompt_builder.py
│   └── requirements.txt
├── Dockerfile
├── docker-compose.yml
├── .github/
│   └── workflows/
│       ├── infra.yml
│       └── deploy.yml
├── tests/
│   ├── test_handler.py
│   ├── test_log_parser.py
│   └── test_prompt_builder.py
└── README.md
```

---

## Setup

### Prerequisites
- AWS account with CLI configured
- GitHub repository with Actions enabled
- Anthropic API key
- Terraform installed
- Docker installed

### 1. Bootstrap (one-time, manual)
```bash
cd bootstrap
terraform init
terraform apply
```
This creates the S3 state bucket, DynamoDB lock table, and GitHub Actions IAM role.

### 2. Configure GitHub Secrets
Add these to your repo under Settings → Secrets and Variables → Actions:
- `AWS_ROLE_ARN` — IAM role ARN from bootstrap output
- `ANTHROPIC_API_KEY` — your Claude API key

### 3. Push and let CI/CD take over
```bash
git push origin main
```
The infra pipeline creates all AWS resources. The deploy pipeline builds and deploys the Lambda function. From this point on, everything is automated.

---

## License

MIT
