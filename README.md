# CloudFormation Infrastructure

The **platform repository** of the payment fraud project: guardrails and the shared foundation that every application builds on, managed with AWS CloudFormation and GitLab CI/CD.

**[Project 1: Payment Fraud Detection, the whole project in diagrams](PROJECT-1-Payment-Fraud-Detection.md)**

**[Infrastructure overview (diagrams)](docs/OVERVIEW.md)** · **[All documents](docs/README.md)**

## The project in one picture

![Architecture: payments go through Kafka to the scoring Lambda, decisions are saved in DynamoDB and S3, an AI agent explains the risky ones, and an analyst reads them in the portal. The foundation below builds and protects everything](docs/architecture/architecture.png)

Follow the numbers, from a payment to a decision:

| Step | What happens | Tools |
|---|---|---|
| **1. Payments** | A simulator sends made-up card payments | Lambda, Python |
| **2. Kafka** | Payments wait in line, and each card's payments stay in order | Amazon MSK Serverless |
| **3. Scoring** | Five rules add points: approve, review or block | Lambda, Python, Docker |
| **4. Data** | Every decision is saved for fast lookup and for history | DynamoDB, S3, Athena |
| **5. AI agent** | Explains a risky payment in a short report with evidence | Claude on Amazon Bedrock |
| **6. Portal** | Shows the riskiest payments first. It can only read | Streamlit, Amazon EKS |
| **7. Analyst** | A person makes the final decision | |

Think of a building: **this repository is the green part**, the ground, the keys and the safety rules. The two application teams build on top of it: [payment-fraud-platform](https://gitlab.com/cloud-engineering-lab1/payment-fraud-platform) (purple) and [risk-analytics-portal](https://gitlab.com/cloud-engineering-lab1/risk-analytics-portal) (orange).

### How the foundation works

1. **The network** is private: the applications have no route to the internet and reach AWS services through VPC endpoints.
2. **Pipelines sign in with short-lived credentials** (OIDC), and each team can change only its own resources.
3. **One shared pipeline** checks every change, asks for approval, deploys, and stops before it removes anything.
4. **Expensive parts are created for a demo and deleted after**, always with a pipeline button.

**Proven on AWS:** on this foundation the fraud team scored 1,000 payments end to end (922 approved, 43 to review, 35 blocked), and the portal team showed them from a private EKS cluster. An AI agent then investigated the first risky payments for about 1 cent each. About $1 a month when idle.

## What this repository owns

| Part | Contents | How it is applied |
|---|---|---|
| `bootstrap/` | GitLab OIDC provider, a deploy role and a CloudFormation execution role per repository, and the permissions boundary every project role must carry | By an administrator, once and on change, with a reviewed change set |
| `ci/` | Shared pipeline templates (plan, safety check, approvals, destroy), versioned with tags (now `ci-v2`) and included by every repository | Git tag |
| `products/network/` | VPC, public and private subnets in two Availability Zones, route tables, internet gateway (public subnets only), S3 and DynamoDB gateway endpoints, optional interface endpoints. No NAT gateway | GitLab pipeline |

## Ownership rule

A resource belongs to **the team that uses it**. It moves here, to the shared foundation, only when **two or more teams** need it. **Guardrails** (pipeline roles, the permissions boundary) always stay here.

## Used by

| Repository | Owns (in its own `infra/` folder) | Uses from this repository |
|---|---|---|
| [payment-fraud-platform](https://gitlab.com/cloud-engineering-lab1/payment-fraud-platform) | Its KMS key, MSK, DynamoDB tables, S3, Glue and Athena, the scoring and simulator Lambdas, the AI investigation agent, ECR repository, roles, dashboard | Network, its pipeline roles, the permissions boundary, CI templates |
| [risk-analytics-portal](https://gitlab.com/cloud-engineering-lab1/risk-analytics-portal) | The EKS cluster and node group, its ECR repository, the portal pod role (read-only on fraud data) | Network, its pipeline roles, the permissions boundary, CI templates |

Every repository's pipeline signs in with its own OIDC role, may only change its own stacks, and may only create IAM roles that carry the permissions boundary. Names and IDs are shared through SSM Parameter Store (`/pfp/<env>/<product>/...`), never hard-coded.

## Repository structure

```text
cloudformation-infra/
├── bootstrap/
│   ├── gitlab-oidc.yaml        OIDC provider, infra pipeline roles, permissions boundary
│   ├── app-pipeline-roles.yaml reusable pipeline roles for one application team (pfp-bootstrap-<app>)
│   ├── app-eks-roles.yaml      EKS roles and Kubernetes access limits for the portal
│   └── README.md               how an administrator applies and updates the bootstrap stacks
├── ci/                         shared pipeline templates (ci-v2)
├── products/
│   └── network/
│       ├── template.yaml       the CloudFormation template
│       └── metadata.yaml       catalog entry: parameters, outputs, cost
├── environments/
│   ├── dev/network.json        parameter values per environment (the only place values live)
│   ├── preprod/network.json
│   └── prod/network.json
├── docs/                       overview, index, architecture picture
├── .gitlab-ci.yml
├── PROJECT-1-Payment-Fraud-Detection.md   the whole project in diagrams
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
