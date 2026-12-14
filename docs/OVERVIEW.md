# Infrastructure Overview

How the AWS foundation of the payment fraud platform is built, deployed and protected, in diagrams. Details for every step are in the [deployment guide](DEPLOYMENT-GUIDE.md); every document is listed in the [docs index](README.md).

Whole project (fraud detection flow, all three repositories): [project overview](https://gitlab.com/cloud-engineering-lab1/payment-fraud-platform/-/blob/main/docs/OVERVIEW.md).

| | |
|---|---|
| AWS region | `us-east-1` |
| Environments | dev, preprod, prod, created and deleted on demand |
| Always on | Bootstrap stacks (OIDC, permissions boundary, fraud and portal pipeline roles, $20 cost alert), `pfp-dev-network`, `pfp-dev-fraud-base`, `pfp-dev-fraud-data`, `pfp-dev-fraud-agent`, `pfp-dev-portal-base` |
| On demand | `fraud-streaming` (Kafka), `fraud-processing` (Lambdas), interface endpoints and `portal-eks` (EKS): only during a demo |
| Cost | About $1 a month when idle (the fraud KMS key). During a demo, per hour: Kafka and its trigger about $1, EKS with the endpoints about $0.28. The AI agent: about 1 cent per payment it investigates. No NAT gateway |
| Progress | Steps 1–19 done: the fraud system scored 1,000 payments end to end, the portal showed them from EKS, and the AI agent investigates the risky ones ([progress table](DEPLOYMENT-GUIDE.md#progress)) |

---

## 1. Who owns what

This repository is the **platform repository**: guardrails and the shared foundation. Each application team owns its own infrastructure in its own repository, inside those guardrails.

**Ownership rule:** a resource belongs to the team that uses it; it moves to this repository only when two or more teams need it. Guardrails (pipeline roles, the permissions boundary) always stay here.

```mermaid
flowchart TB
  subgraph platform["cloudformation-infra: platform team"]
    BOOT["Bootstrap<br/>OIDC, pipeline roles,<br/>permissions boundary"]
    CIT["CI templates ci-v2<br/>used by all 3 repos"]
    NET["Network<br/>VPC, subnets, endpoints"]
  end
  subgraph fraud["payment-fraud-platform: fraud team"]
    FK["KMS key"]
    MSK["MSK (Kafka)"]
    FD["DynamoDB, S3, Athena"]
    FL["Scoring + simulator Lambdas"]
    FA["AI investigation agent"]
    FE["ECR, roles, dashboard"]
  end
  subgraph portal["risk-analytics-portal: portal team"]
    EKS["EKS + node group"]
    PE["ECR repository"]
    PR["Pod role:<br/>reads fraud data"]
  end
  platform --> fraud
  platform --> portal

  classDef shared fill:#d5ecea,stroke:#0d7a73,color:#16232a
  classDef fraudc fill:#eeedfe,stroke:#534ab7,color:#26215c
  classDef portalc fill:#faece7,stroke:#993c1d,color:#4a1b0c
  class BOOT,CIT,NET shared
  class FK,MSK,FD,FL,FA,FE fraudc
  class EKS,PE,PR portalc
```

| Repository | Owns | Shared from this repository |
|---|---|---|
| `cloudformation-infra` | Bootstrap (OIDC, pipeline roles, permissions boundary), CI templates, network | — |
| `payment-fraud-platform` | `infra/`: KMS key, MSK, DynamoDB, S3, Glue, Athena, scoring, simulator and investigation agent Lambdas, ECR, roles, dashboard; plus the backend code | Network, its pipeline roles, the boundary, CI templates |
| `risk-analytics-portal` | `infra/`: EKS cluster and node group, ECR, pod role (read-only on fraud data); plus the portal code and Helm chart | Network, its pipeline roles, the boundary, CI templates |

Each pipeline signs in with its own OIDC role, changes only its own stacks, and can only create IAM roles that carry the permissions boundary. Names and IDs are shared through SSM Parameter Store.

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

Every repository's pipeline gets its own way into AWS from the bootstrap stacks, which only an administrator applies with a reviewed change set. Each column can touch only its own stacks, and every role an application team creates is capped by the permissions boundary.

```mermaid
flowchart TB
  ADMIN["Admin laptop<br/>rare, manual,<br/>change set reviewed"] -. "applies" .-> BOOT
  subgraph BOOT["Bootstrap stacks (termination protection on)"]
    OIDC["GitLab OIDC provider<br/>one per account"]
    BND["Permissions boundary<br/>pfp-workload-boundary"]
  end
  OIDC --> IJ["cloudformation-infra pipeline<br/>main only"]
  OIDC --> FJ["payment-fraud-platform pipeline<br/>main only"]
  OIDC --> PJ["risk-analytics-portal pipeline<br/>main only"]
  IJ --> ID["infra deploy role<br/>shared stacks, no IAM"] --> IE["infra execution role"] --> IR["network"]
  FJ --> FD["fraud deploy role<br/>pfp-*-fraud-* stacks, no IAM"] --> FE["fraud execution role"] --> FR["fraud resources<br/>+ roles with boundary"]
  PJ --> PD["portal deploy role<br/>pfp-*-portal-* stacks, no IAM"] --> PE["portal execution role"] --> PR["portal resources<br/>+ roles with boundary"]
  BND -. "caps" .-> FR
  BND -. "caps" .-> PR

  classDef shared fill:#d5ecea,stroke:#0d7a73,color:#16232a
  classDef fraudc fill:#eeedfe,stroke:#534ab7,color:#26215c
  classDef portalc fill:#faece7,stroke:#993c1d,color:#4a1b0c
  class OIDC,BND,IJ,ID,IE,IR shared
  class FJ,FD,FE,FR fraudc
  class PJ,PD,PE,PR portalc
```

| Rule | Why |
|---|---|
| No AWS keys stored in GitLab | OIDC gives each job credentials that expire after one hour |
| Each role trusts one repository's `main` branch | The trust policy checks project path and branch |
| No pipeline can change its own permissions | Deploy roles have no IAM rights; only an administrator applies the bootstrap stacks |
| Application roles always carry the permissions boundary | Execution roles may create roles only with the boundary attached, and removing it is denied |
| Each team touches only its own resources | Names (`pfp-<env>-<app>-*`) and tags (`App=<app>`) scope every permission |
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
| 12b | Shared CI templates in `ci/` (`ci-v1`, now `ci-v2`), 6 short lines per product | Done |
| 12c | Common tags set by the pipeline, templates keep only Name tags | Later (after the MVP) |
| 13 | Permissions boundary and reusable per-application pipeline roles (fraud and portal deployed) | Done |
| 14 | `fraud-base`: KMS key, ECR, security groups, scoring role; deployed by the fraud team's own role | Done |
| 15 | `fraud-streaming`: MSK Serverless (Kafka), on demand; $20 account budget alert | Done (proven, then destroyed) |
| 16 | Backend code: simulator, fraud rules, scoring Lambda image (built by the pipeline, scan clean) | Done |
| 17 | `fraud-data` + `fraud-processing`; live demo of 1,000 payments (MVP) | Done (2026-12-11) |
| 18 | `risk-analytics-portal`: pod role, Streamlit page, EKS on demand, Helm chart | Done (2026-12-13) |
| 19 | Fraud investigation agent in `payment-fraud-platform` (Claude on Bedrock), reports in the portal | Done (2026-12-14) |
