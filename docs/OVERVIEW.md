# Infrastructure Overview

How the AWS foundation of the payment fraud platform is built, deployed and protected, in diagrams. Details for every step are in the [deployment guide](DEPLOYMENT-GUIDE.md); every document is listed in the [docs index](README.md).

Whole project (fraud detection flow, all three repositories): [project overview](https://gitlab.com/cloud-engineering-lab1/payment-fraud-platform/-/blob/main/docs/OVERVIEW.md).

| | |
|---|---|
| AWS region | `us-east-1` |
| Environments | dev, preprod, prod, created and deleted on demand |
| Running now | `pfp-bootstrap-gitlab-oidc`, `pfp-dev-network` |
| Monthly cost now | $0 (no NAT gateway, no EC2, no EKS yet) |
| Progress | Steps 1–12 of 13 done ([progress table](DEPLOYMENT-GUIDE.md#progress)) |

---

## 1. Where this repository fits

All AWS infrastructure is defined here. The application repositories never contain CloudFormation; they read this repository's outputs from SSM Parameter Store.

```mermaid
flowchart LR
  subgraph repos["GitLab repositories"]
    INFRA["cloudformation-infra<br/>all AWS infrastructure"]
    APP["payment-fraud-platform<br/>simulator, scoring Lambda,<br/>investigation agent, ML"]
    UI["risk-analytics-portal<br/>Streamlit, Docker, Helm"]
  end
  CI["GitLab CI/CD<br/>OIDC login, no stored AWS keys"]
  subgraph aws["AWS us-east-1"]
    direction TB
    BOOT["Bootstrap stack<br/>OIDC provider + 2 roles"]
    NET["Network product<br/>VPC, subnets, endpoints"]
    NEXT["Platform, data, streaming,<br/>containers (planned)"]
    SSM[("SSM Parameter Store<br/>outputs for other repos")]
  end
  INFRA --> CI
  APP --> CI
  UI --> CI
  CI --> NET
  CI -.-> NEXT
  NET --> SSM

  classDef built fill:#d5ecea,stroke:#0d7a73,color:#16232a
  classDef planned fill:#ffffff,stroke:#8a9aa1,stroke-dasharray:5 4,color:#4a5d66
  class INFRA,CI,BOOT,NET built
  class NEXT planned
```

| Repository | Owns | Never contains |
|---|---|---|
| `cloudformation-infra` | VPC, IAM roles, KMS, MSK, EKS cluster, data stores | Application code |
| `payment-fraud-platform` | Backend code, Lambda packages, ML | CloudFormation, Helm |
| `risk-analytics-portal` | Portal code, Docker image, Helm chart | CloudFormation |

---

## 2. How a change reaches AWS

```mermaid
flowchart LR
  MR["Merge request"] --> VAL
  MAIN["Merge to main"] --> VAL
  VAL["validate + test<br/>yamllint, cfn-lint,<br/>parameter JSON,<br/>secret detection"]
  VAL -- "main only" --> DEV["deploy dev<br/>automatic"]
  DEV --> PRE["deploy preprod<br/>manual approval"]
  PRE --> PROD["deploy prod<br/>manual, after preprod<br/>termination protection on"]

  classDef auto fill:#d5ecea,stroke:#0d7a73,color:#16232a
  classDef manual fill:#f6e6cc,stroke:#a5620a,color:#16232a
  class VAL,DEV auto
  class PRE,PROD manual
```

Deleting an environment also goes through the pipeline, so every delete is recorded. Destroy jobs are always manual and never block the pipeline:

```mermaid
flowchart LR
  CLICK["Maintainer runs<br/>a destroy job"] --> Q{"Which<br/>environment?"}
  Q -- "preprod" --> DEL["Delete stack<br/>with the execution role"]
  Q -- "dev or prod" --> C{"CONFIRM_DESTROY<br/>= stack name?"}
  C -- "no" --> REF["Refuse.<br/>Nothing deleted"]
  C -- "yes" --> L{"Termination<br/>protection on?"}
  L -- "yes (prod)" --> UN["Turn it off,<br/>logged"] --> DEL
  L -- "no" --> DEL
  DEL --> REC["Recorded: job log, GitLab environment,<br/>stack events, CloudTrail"]

  classDef lock fill:#f6dcd9,stroke:#b3372f,color:#16232a
  class C,L,UN lock
```

Every deploy job runs the same steps (`.cfn-deploy`):

```mermaid
flowchart LR
  A["Create change set"] --> B["Print the plan<br/>in the job log"]
  B --> C{"Replace or<br/>Remove?"}
  C -- "yes, not approved" --> STOP["Stop.<br/>Nothing changed"]
  C -- "no, or ALLOW_DESTRUCTIVE_CHANGES" --> D["Execute"]
  D --> E{"Success?"}
  E -- "no" --> RB["Automatic rollback<br/>to last working state"]
  E -- "yes" --> F["Show outputs,<br/>protect prod"]
```

| Pipeline status | Meaning |
|---|---|
| **Blocked** | A manual deploy (preprod or prod) is waiting for approval. Normal |
| **Warning** | Passed, but a job allowed to fail did fail, for example a destroy that refused without confirmation |
| **Canceled** | Someone cancelled a job that had not finished. Completed work is not undone |

---

## 3. Who is allowed to do what

```mermaid
flowchart LR
  ADMIN["Admin laptop<br/>rare, manual,<br/>change set reviewed"] -. "creates and updates roles" .-> BOOT
  subgraph BOOT["Bootstrap stack"]
    OIDC["GitLab OIDC provider"]
    DR["Deploy role<br/>CloudFormation only,<br/>pfp-* stacks, no IAM"]
    ER["Execution role<br/>used only by CloudFormation,<br/>network, security groups,<br/>SSM /pfp/*"]
  end
  JOB["GitLab job<br/>main branch only"] -- "ID token" --> STS["AWS STS<br/>1-hour credentials"]
  STS --> DR
  DR -- "passes only this role" --> ER
  DR --> CFN["CloudFormation"]
  ER --> CFN
  CFN --> RES["VPC, subnets,<br/>endpoints, SSM outputs"]
```

| Rule | Why |
|---|---|
| No AWS keys stored in GitLab | OIDC gives each job credentials that expire after one hour |
| Only `main` of this project can log in | The role trust policy checks project path and branch |
| The pipeline cannot change its own permissions | Neither role has IAM rights; only an admin updates the bootstrap |
| Unused permissions are removed | NAT permissions were removed with the NAT option (Step 11) |

---

## 4. The network running in dev

```mermaid
flowchart TB
  IGW["Internet gateway"]
  subgraph VPC["pfp-dev-vpc 10.10.0.0/16"]
    subgraph AZA["us-east-1a"]
      PUBA["Public subnet 10.10.0.0/24"]
      PRIA["Private subnet 10.10.10.0/24<br/>no internet route"]
    end
    subgraph AZB["us-east-1b"]
      PUBB["Public subnet 10.10.1.0/24"]
      PRIB["Private subnet 10.10.11.0/24<br/>no internet route"]
    end
    GWE["Gateway endpoints, free<br/>S3, DynamoDB"]
    IFE["Interface endpoints (13)<br/>ECR, EKS, STS, SSM, Bedrock...<br/>switched on when needed"]
  end
  IGW <--> PUBA
  IGW <--> PUBB
  PRIA --> GWE
  PRIB --> GWE
  PRIA -.-> IFE
  PRIB -.-> IFE

  classDef built fill:#d5ecea,stroke:#0d7a73,color:#16232a
  classDef planned fill:#ffffff,stroke:#8a9aa1,stroke-dasharray:5 4,color:#4a5d66
  class IGW,PUBA,PUBB,PRIA,PRIB,GWE built
  class IFE planned
```

The stack publishes five SSM parameters under `/pfp/<env>/network/` (VPC ID, VPC CIDR, private and public subnet IDs, private route table IDs), plus the endpoint security group ID while interface endpoints are on. Dashed: built in the template, off by default.

---

## 5. Environments

| Environment | VPC range | Deploy | Delete | Now |
|---|---|---|---|---|
| dev | `10.10.0.0/16` | Automatic on merge to main | Manual + `CONFIRM_DESTROY=pfp-dev-network` | Running |
| preprod | `10.30.0.0/16` | Manual approval, after dev | One click (Stop) | Not running |
| prod | `10.40.0.0/16` | Manual approval, after preprod; termination protection turned on | Manual + `CONFIRM_DESTROY=pfp-prod-network`, then unlock | Not running |
| ~~sit~~ | `10.20.0.0/16` | Removed in Step 8 | Deleted through the pipeline | Retired |

Protection layers for prod: manual approval, preprod must succeed first, typed confirmation to delete, and AWS termination protection that also blocks deletes from the console or CLI.

---

## 6. Steps

| # | Step | Status |
|---|---|---|
| 1–3 | Laptop access, bootstrap template, bootstrap deployed once by hand | Done |
| 4–6 | Reusable deploy job, network in dev, safety check and rollback | Done |
| 7 | Promote to sit | Done, later removed |
| 8 | Remove an environment through the pipeline | Done |
| 9 | preprod and prod with manual approval, destroy jobs for all | Done |
| 10 | Remove the NAT gateway; private subnets use VPC endpoints | Done |
| 11 | Bootstrap update (security groups, termination protection, NAT permissions removed); prod locked after deploy | Done |
| 12 | Interface VPC endpoints (13), off by default; tested live | Done |
| 13 | Platform product: KMS, security groups, IAM roles with a permissions boundary, Secrets Manager | Next |
