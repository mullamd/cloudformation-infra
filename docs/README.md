# Documents

Every document for the AWS infrastructure, and where to find the rest of the project.

## Start here

| Document | What it covers |
|---|---|
| [Infrastructure overview](OVERVIEW.md) | Diagrams: where this repository fits, the pipeline, roles and permissions, the dev network, environments, progress |
| [Deployment guide](DEPLOYMENT-GUIDE.md) | Every step in detail: what, why, how, advantages, other options, common problems, interview answers; plus concepts and interview questions |

## In this repository

| File | What it covers |
|---|---|
| [`README.md`](../README.md) | Purpose, infrastructure products, folder layout, environments |
| [`.gitlab-ci.yml`](../.gitlab-ci.yml) | The pipeline: validate, deploy and destroy jobs, with comments on each part |
| [`bootstrap/gitlab-oidc.yaml`](../bootstrap/gitlab-oidc.yaml) | GitLab OIDC provider, deploy role and execution role (applied by hand) |
| [`products/network/template.yaml`](../products/network/template.yaml) | VPC, subnets, route tables, internet gateway, gateway endpoints, SSM outputs |
| [`products/network/metadata.yaml`](../products/network/metadata.yaml) | Catalog entry: parameters, SSM outputs, cost, supported environments |
| [`environments/`](../environments/) | One parameter file per environment and product (the only place values live) |

## Rest of the project

| Repository | Documents |
|---|---|
| [payment-fraud-platform](https://gitlab.com/cloud-engineering-lab1/payment-fraud-platform) | Project overview, architecture, workflow, data contract, environments, cost, notifications, build guide (`docs/`) |
| [risk-analytics-portal](https://gitlab.com/cloud-engineering-lab1/risk-analytics-portal) | Portal README |

## Keeping documents current

| Change | Update |
|---|---|
| New or changed pipeline job | Diagram 2 in the overview, the matching step in the deployment guide |
| New product or resource | Diagram 1 or 4 in the overview, this index, the product's `metadata.yaml` |
| Permissions change | Diagram 3 in the overview, the deployment guide |
| Step finished | Progress tables in the overview and the deployment guide |
