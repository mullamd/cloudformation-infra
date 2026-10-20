# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project state

This repository is early-stage scaffolding. The `products/*/template.yaml` and
`products/*/metadata.yaml` files exist but are currently empty, and `ci/`, `docs/`,
`tests/` and `environments/*/` contain only `.gitkeep` placeholders. There is no lint, test, or build tooling
configured yet — the GitLab CI pipeline (`.gitlab-ci.yml`) has a single
`validate` stage that only echoes placeholder text. When adding real
CloudFormation content, also wire up the corresponding CI validation
(e.g. `cfn-lint`, `aws cloudformation validate-template`) rather than assuming
it already runs.

## Purpose

Reusable AWS infrastructure managed with AWS CloudFormation and deployed via
GitLab CI/CD: `GitLab → GitLab CI/CD → AWS CloudFormation → AWS`. Templates
here are meant to be reused across multiple AWS projects and environments
(dev, sit, preprod, prod), not tied to a single application. Per-environment
parameters live in `environments/<env>/`.

## Architecture

Infrastructure is organized into **products** under `products/`, each a
self-contained CloudFormation unit with exactly two files:

- `template.yaml` — the actual CloudFormation template/resources.
- `metadata.yaml` — catalog information about the product (for discovery,
  not deployed infrastructure).

Current products and their intended scope (per `README.md`):

- `products/network/` — VPC, Subnets, Route Tables, Internet Gateway, NAT
  Gateway, VPC Endpoints.
- `products/platform/` — IAM, KMS, SSM Parameter Store, AWS Secrets Manager,
  Security Groups.
- `products/data/` — S3, AWS Glue, Lambda, Step Functions, Redshift, Athena,
  DynamoDB.
- `products/observability/` — CloudWatch, Log Groups, Alarms, Dashboards,
  SNS, EventBridge.
- `products/streaming/` — Amazon MSK (Kafka).
- `products/containers/` — Amazon EKS, Amazon ECR.

Because `network` and `platform` provide the VPC/subnets and
security-groups/IAM that other products depend on, build and reason about
them before `data`, `observability`, `streaming` and `containers`.

## Security conventions

Per `README.md`, infrastructure in this repo follows:

- IAM least privilege.
- AWS KMS encryption.
- AWS Secrets Manager for secrets (never hardcode secrets in templates).
- SSM Parameter Store for non-sensitive configuration.
- GitLab OIDC for AWS authentication — no long-lived AWS credentials stored
  in GitLab.
