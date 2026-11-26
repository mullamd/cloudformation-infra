# CloudFormation Infrastructure

Reusable AWS infrastructure managed with AWS CloudFormation and GitLab CI/CD.

**[Infrastructure overview (diagrams)](docs/OVERVIEW.md)** · **[All documents](docs/README.md)** · [Deployment guide](docs/DEPLOYMENT-GUIDE.md)

## Purpose

This repository contains reusable CloudFormation infrastructure products
that can be used across multiple AWS projects and environments.

## Infrastructure Products

- Network
  - VPC
  - Subnets
  - Route Tables
  - Internet Gateway
  - VPC Endpoints

- Platform
  - IAM
  - KMS
  - SSM Parameter Store
  - AWS Secrets Manager
  - Security Groups

- Data
  - S3
  - AWS Glue
  - Lambda
  - Step Functions
  - Redshift
  - Athena
  - DynamoDB

- Observability
  - CloudWatch
  - Log Groups
  - Alarms
  - Dashboards
  - SNS
  - EventBridge

- Streaming
  - Amazon MSK (Kafka)

- Containers
  - Amazon EKS
  - Amazon ECR

## Repository Structure

```text
cloudformation-infra/
├── products/
│   ├── network/
│   ├── platform/
│   ├── data/
│   ├── observability/
│   ├── streaming/
│   └── containers/
├── environments/
│   ├── dev/
│   ├── preprod/
│   └── prod/
├── ci/
├── tests/
├── docs/
├── .gitlab-ci.yml
├── .gitignore
└── README.md
```

## Environments

The infrastructure will support:

- dev
- preprod
- prod

Each product template is reused in every environment. Per-environment
parameters live in `environments/<env>/`.

## Deployment

Infrastructure deployments will use:

GitLab → GitLab CI/CD → AWS CloudFormation → AWS

## Security

- IAM least privilege
- AWS KMS encryption
- AWS Secrets Manager for secrets
- SSM Parameter Store for non-sensitive configuration
- GitLab OIDC for AWS authentication
- No long-lived AWS credentials stored in GitLab

## Infrastructure as Code

All AWS infrastructure is managed through CloudFormation templates.

Each infrastructure product contains:

- `template.yaml`
- `metadata.yaml`

`template.yaml` contains the actual CloudFormation infrastructure.

`metadata.yaml` contains catalog information about the infrastructure product.