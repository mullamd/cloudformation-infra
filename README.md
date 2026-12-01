# CloudFormation Infrastructure

The **platform repository** of the payment fraud project: guardrails and the shared foundation that every application builds on, managed with AWS CloudFormation and GitLab CI/CD.

**[Infrastructure overview (diagrams)](docs/OVERVIEW.md)** · **[All documents](docs/README.md)** · [Deployment guide](docs/DEPLOYMENT-GUIDE.md)

## What this repository owns

| Part | Contents | How it is applied |
|---|---|---|
| `bootstrap/` | GitLab OIDC provider, a deploy role and a CloudFormation execution role per repository, and the permissions boundary every project role must carry | By an administrator, once and on change, with a reviewed change set |
| `ci/` | Shared pipeline templates (plan, safety check, approvals, destroy), versioned with tags such as `ci-v1` and included by every repository | Git tag |
| `products/network/` | VPC, public and private subnets in two Availability Zones, route tables, internet gateway (public subnets only), S3 and DynamoDB gateway endpoints, optional interface endpoints. No NAT gateway | GitLab pipeline |

## Ownership rule

A resource belongs to **the team that uses it**. It moves here, to the shared foundation, only when **two or more teams** need it. **Guardrails** (pipeline roles, the permissions boundary) always stay here.

## Used by

| Repository | Owns (in its own `infra/` folder) | Uses from this repository |
|---|---|---|
| [payment-fraud-platform](https://gitlab.com/cloud-engineering-lab1/payment-fraud-platform) | Its KMS key, MSK, DynamoDB tables, S3, Glue and Athena, the scoring and investigation-agent Lambdas, ECR repositories, roles, alarms | Network, its pipeline roles, the permissions boundary, CI templates |
| [risk-analytics-portal](https://gitlab.com/cloud-engineering-lab1/risk-analytics-portal) | Its KMS key, the EKS cluster and node group, its ECR repository, the portal pod role (read-only on fraud data), alarms | Network, its pipeline roles, the permissions boundary, CI templates |

Every repository's pipeline signs in with its own OIDC role, may only change its own stacks, and may only create IAM roles that carry the permissions boundary. Names and IDs are shared through SSM Parameter Store (`/pfp/<env>/<product>/...`), never hard-coded.

## Repository structure

```text
cloudformation-infra/
├── bootstrap/
│   ├── gitlab-oidc.yaml        OIDC provider, infra pipeline roles, permissions boundary
│   ├── app-pipeline-roles.yaml reusable pipeline roles for one application team (pfp-bootstrap-<app>)
│   └── README.md               how an administrator applies and updates the bootstrap stacks
├── ci/                         shared pipeline templates (ci-v1)
├── products/
│   └── network/
│       ├── template.yaml       the CloudFormation template
│       └── metadata.yaml       catalog entry: parameters, outputs, cost
├── environments/
│   ├── dev/network.json        parameter values per environment (the only place values live)
│   ├── preprod/network.json
│   └── prod/network.json
├── docs/                       overview, deployment guide, index
├── .gitlab-ci.yml
└── README.md
```

## Environments

| Environment | Deploy | Delete |
|---|---|---|
| dev | Automatic on merge to `main` | Manual, typed confirmation |
| preprod | Manual approval, after dev | Manual, one click |
| prod | Manual approval, after preprod; termination protection | Manual, typed confirmation, then unlock |

Environments are created when needed and deleted when idle, both through the pipeline so every change is recorded.

## Security

- GitLab OIDC for AWS authentication: no long-lived AWS credentials stored anywhere.
- Least privilege: separate deploy and execution roles; no pipeline can change its own permissions.
- Permissions boundary on every role a pipeline creates.
- Every deploy reads its change set first and stops before removing or replacing resources unless a maintainer approves (`ALLOW_DESTRUCTIVE_CHANGES=true`).
- Private subnets have no route to the internet; AWS services are reached through VPC endpoints.
- Never change `pfp-*` resources by hand in the console: it causes drift. Change them through Git and the pipeline.
