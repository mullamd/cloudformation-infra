# Shared CloudFormation pipeline templates

Owned by the platform team. Every repository that deploys CloudFormation uses these templates, so every team plans, checks, approves and deletes stacks the same way.

| Template | What it does |
|---|---|
| `.cfn-deploy` | Signs in with GitLab OIDC, creates a change set, prints the plan, stops if anything would be removed or replaced (unless `ALLOW_DESTRUCTIVE_CHANGES=true`), executes, prints outputs, turns on termination protection when asked |
| `.cfn-destroy` | Manual only. Checks `CONFIRM_DESTROY` when required, turns off termination protection only after a confirmed request, deletes the stack, prints failure reasons |
| `.manual-approval` | Makes a deploy wait for a maintainer to click it (the pipeline shows "blocked") |
| `.product` | Builds every name from `PRODUCT`, `TARGET_ENV` and `INFRA_ROOT` |
| `.deploy-dev`, `.deploy-preprod`, `.deploy-prod` | The environment rules: dev automatic; preprod and prod manual approval; prod locked with termination protection |
| `.destroy-dev`, `.destroy-preprod`, `.destroy-prod` | dev and prod need `CONFIRM_DESTROY=<stack name>`; preprod is one click |

## Use it from your repository

**1. Folder layout** (the same in every repository):

```
<INFRA_ROOT>/products/<product>/template.yaml
<INFRA_ROOT>/environments/<env>/<product>.json      (dev, preprod, prod)
```

`INFRA_ROOT` is `.` in `cloudformation-infra` and `infra` in application repositories.

**2. Pipeline** (application repository example):

```yaml
include:
  - project: cloud-engineering-lab1/cloudformation-infra
    ref: ci-v2                          # pin a version; upgrade when ready
    file: ci/cloudformation.yml

stages: [validate, deploy, destroy]     # plus your own build, verify ... stages

variables:
  INFRA_ROOT: infra

deploy:fraud-base:dev: {extends: .deploy-dev, variables: {PRODUCT: fraud-base}}
deploy:fraud-base:preprod: {extends: .deploy-preprod, variables: {PRODUCT: fraud-base}, needs: ["deploy:fraud-base:dev"]}
deploy:fraud-base:prod: {extends: .deploy-prod, variables: {PRODUCT: fraud-base}, needs: ["deploy:fraud-base:preprod"]}
destroy:fraud-base:dev: {extends: .destroy-dev, variables: {PRODUCT: fraud-base}}
destroy:fraud-base:preprod: {extends: .destroy-preprod, variables: {PRODUCT: fraud-base}}
destroy:fraud-base:prod: {extends: .destroy-prod, variables: {PRODUCT: fraud-base}}
```

To make one product wait for another, add it to `needs`, for example `needs: ["deploy:fraud-base:dev"]` on `deploy:fraud-data:dev`.

**3. CI/CD variables** (Settings → CI/CD → Variables, protected): `AWS_ROLE_ARN` (this repository's deploy role), `CFN_EXECUTION_ROLE_ARN` (its execution role), `AWS_DEFAULT_REGION`. Set **Minimum role to use pipeline variables** to **Maintainer** so `CONFIRM_DESTROY` and `ALLOW_DESTRUCTIVE_CHANGES` work.

## What each line produces

| From | Value for `deploy:fraud-base:preprod` |
|---|---|
| Stack | `pfp-preprod-fraud-base` |
| Template | `infra/products/fraud-base/template.yaml` |
| Parameters | `infra/environments/preprod/fraud-base.json` |
| GitLab environment | `preprod/fraud-base` |
| Rules | Manual approval; only after `needs` |

## Variables at run time

| Variable | When |
|---|---|
| `ALLOW_DESTRUCTIVE_CHANGES=true` | Approve a plan that removes or replaces resources, after reading the WARNING list. Applies to that pipeline run only |
| `CONFIRM_DESTROY=<stack name>` | Delete a dev or prod stack |

## Templates that create IAM resources

CloudFormation refuses a template that creates IAM roles or policies (`InsufficientCapabilitiesException`) until the deployer acknowledges it. Set `CAPABILITIES` on the product's deploy jobs:

| Template creates | Set |
|---|---|
| IAM roles or policies without a fixed name | `CAPABILITIES: CAPABILITY_IAM` |
| IAM roles or policies with a fixed name (`RoleName`, `PolicyName`) | `CAPABILITIES: CAPABILITY_NAMED_IAM` |

```yaml
deploy:fraud-base:dev: {extends: .deploy-dev, variables: {PRODUCT: fraud-base, CAPABILITIES: CAPABILITY_NAMED_IAM}}
```

The capability is only an acknowledgement. What the stack may actually create is still limited by the execution role and the permissions boundary.

## Versions

Releases are Git tags on `cloudformation-infra`: `ci-v1`, `ci-v2`, ... Application repositories pin a tag and upgrade when ready, so a change to these templates never breaks every pipeline at once. `cloudformation-infra` itself uses the templates from its own branch (`include: local`), so changes are tested here first.

| Version | Change |
|---|---|
| `ci-v1` | First release: deploy and destroy templates, naming convention, environment rules |
| `ci-v2` | Optional `CAPABILITIES` variable for templates that create IAM resources (added for `fraud-base`). Jobs that don't set it behave exactly as in `ci-v1` |
