# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repository is

The platform repository of the payment fraud project: guardrails and the shared foundation. It owns `bootstrap/` (GitLab OIDC provider, per-repository deploy and execution roles, permissions boundary), `ci/` (shared pipeline templates) and `products/network/`. Application infrastructure lives in the application repositories (`payment-fraud-platform/infra/`, `risk-analytics-portal/infra/`), not here.

Ownership rule: a resource belongs to the team that uses it; it comes here only when two or more teams need it. Guardrails always stay here.

## How changes reach AWS

- Feature branch, merge request, merge to `main`. Merge request pipelines only validate (yamllint, cfn-lint, parameter JSON, secret detection).
- On `main`, `deploy:<product>:dev` runs automatically; preprod and prod are manual approval jobs, chained with `needs`.
- Every deploy creates a change set, prints the plan, and stops if anything would be removed or replaced unless `ALLOW_DESTRUCTIVE_CHANGES=true` is set on a new pipeline by a maintainer.
- Destroy jobs are manual; dev and prod also need `CONFIRM_DESTROY=<stack name>`; prod has termination protection.
- `bootstrap/` is never deployed by the pipeline. It is applied by an administrator with a change set (`UsePreviousValue=true` for every parameter, `CAPABILITY_NAMED_IAM`), reviewed before execution.

## Conventions

- Stacks: `pfp-<env>-<product>`; SSM outputs: `/pfp/<env>/<product>/...`.
- Values live only in `environments/<env>/<product>.json`; templates contain no hard-coded values.
- Each product has `template.yaml` and a catalog-only `metadata.yaml`.
- Environments: dev, preprod, prod (VPC ranges 10.10, 10.30, 10.40 /16).
- No NAT gateway: private subnets reach AWS through gateway and interface endpoints.
- Never put account IDs, resource IDs, user names or secrets in committed files or docs; use placeholders.
- Never change `pfp-*` resources in the AWS console; it causes drift.

## Working style for this project

- List the exact files to create or change and wait for approval before editing.
- One purpose per merge request.
- Document each step in `docs/DEPLOYMENT-GUIDE.md` as What, Why, How, Advantages, Other options, Common problems, Interview answer.
- Validate before committing: yamllint (strict), cfn-lint with each environment's parameter file, and a predicted resource diff.
