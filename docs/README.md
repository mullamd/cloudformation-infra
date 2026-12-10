# Documents

Every document for the AWS infrastructure, and where to find the rest of the project.

## Start here

| Document | What it covers |
|---|---|
| [Infrastructure overview](OVERVIEW.md) | Diagrams: who owns what, the pipeline, roles and permissions, the dev network, environments, progress |
| [Deployment guide](DEPLOYMENT-GUIDE.md) | Every step in detail: what, why, how, advantages, other options, common problems, interview answers; plus concepts (including [what the bootstrap is](DEPLOYMENT-GUIDE.md#what-the-bootstrap-is), [OIDC and the alternatives](DEPLOYMENT-GUIDE.md#how-a-pipeline-signs-in-to-aws-oidc-and-the-alternatives) and the [ownership model](DEPLOYMENT-GUIDE.md#ownership-model-platform-team-and-app-teams)) and interview questions |

## In this repository

| File | What it covers |
|---|---|
| [`README.md`](../README.md) | What this platform repository owns, the ownership rule, who uses it, folder layout, environments |
| [`CLAUDE.md`](../CLAUDE.md) | Conventions and working rules for AI-assisted changes |
| [`.gitlab-ci.yml`](../.gitlab-ci.yml) | The pipeline: validate, deploy and destroy jobs, with comments on each part |
| [`bootstrap/gitlab-oidc.yaml`](../bootstrap/gitlab-oidc.yaml) | GitLab OIDC provider, infra deploy and execution roles, permissions boundary (applied by hand) |
| [`bootstrap/app-pipeline-roles.yaml`](../bootstrap/app-pipeline-roles.yaml) | Reusable deploy and execution roles for one application team (deployed as `pfp-bootstrap-fraud`) |
| [`bootstrap/account-budget.yaml`](../bootstrap/account-budget.yaml) | Monthly cost budget with email alerts (deployed as `pfp-bootstrap-budget`) |
| [`bootstrap/README.md`](../bootstrap/README.md) | How an administrator applies and updates the bootstrap stacks |
| [`products/network/template.yaml`](../products/network/template.yaml) | VPC, subnets, route tables, internet gateway, gateway endpoints, SSM outputs |
| [`products/network/metadata.yaml`](../products/network/metadata.yaml) | Catalog entry: parameters, SSM outputs, cost, supported environments |
| [`environments/`](../environments/) | One parameter file per environment and product (the only place values live) |

## Rest of the project

| Repository | Owns | Documents |
|---|---|---|
| [payment-fraud-platform](https://gitlab.com/cloud-engineering-lab1/payment-fraud-platform) | Backend code and its own `infra/`: KMS key, MSK, DynamoDB, S3, Athena, Lambdas, ECR, roles | Project overview, architecture, workflow, data contract, environments, cost, notifications, build guide (`docs/`) |
| [risk-analytics-portal](https://gitlab.com/cloud-engineering-lab1/risk-analytics-portal) | Portal code, Helm chart and its own `infra/`: KMS key, EKS, ECR, pod role | Portal README |

## Keeping documents current

| Change | Update |
|---|---|
| New or changed pipeline job | Diagram 2 in the overview, the matching step in the deployment guide |
| New product or resource | Diagram 1 or 4 in the overview, this index, the product's `metadata.yaml` |
| Permissions change | Diagram 3 in the overview, the deployment guide |
| Step finished | Progress tables in the overview and the deployment guide |
