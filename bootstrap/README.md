# Bootstrap (guardrails)

The stacks that give each GitLab pipeline its way into AWS. They are **never deployed by a pipeline**: an administrator applies them from a workstation with a reviewed change set, because no pipeline may change its own permissions.

| Template | Stack | Creates |
|---|---|---|
| `gitlab-oidc.yaml` | `pfp-bootstrap-gitlab-oidc` (once per account) | GitLab OIDC provider; deploy and execution roles for `cloudformation-infra`; the permissions boundary `pfp-workload-boundary` |
| `app-pipeline-roles.yaml` | `pfp-bootstrap-<app>` (once per application) | A deploy role for the application's pipeline and a CloudFormation execution role that may only build `pfp-<env>-<app>-*` resources and may only create IAM roles carrying the permissions boundary |
| `account-budget.yaml` | `pfp-bootstrap-budget` (once per account) | Monthly cost budget `pfp-account-monthly-cost` ($20): emails at 50% and 100% actual spend and 100% forecast. Catches a forgotten on-demand stack (MSK Serverless is about $0.75 per hour) within about a day |

| Application | Stack | Parameters |
|---|---|---|
| Fraud backend | `pfp-bootstrap-fraud` | `AppName=fraud`, `GitLabProjectPath=cloud-engineering-lab1/payment-fraud-platform`, `EnableMsk=true`, `EnableLambdaData=true` |
| Portal | `pfp-bootstrap-portal` (Step 18) | `AppName=portal`, `GitLabProjectPath=cloud-engineering-lab1/risk-analytics-portal`, EKS permissions added then |

## First deployment of an application's roles

Plan (creates nothing):

```powershell
aws cloudformation create-change-set --stack-name pfp-bootstrap-fraud --change-set-name create --change-set-type CREATE --template-body file://bootstrap/app-pipeline-roles.yaml --parameters ParameterKey=AppName,ParameterValue=fraud ParameterKey=GitLabProjectPath,ParameterValue=cloud-engineering-lab1/payment-fraud-platform ParameterKey=EnableMsk,ParameterValue=true ParameterKey=EnableLambdaData,ParameterValue=true --capabilities CAPABILITY_NAMED_IAM --region us-east-1
```

Review, then apply:

```powershell
aws cloudformation describe-change-set --stack-name pfp-bootstrap-fraud --change-set-name create --region us-east-1 --query "Changes[].ResourceChange.{Action:Action,Resource:LogicalResourceId}" --output table
aws cloudformation execute-change-set --stack-name pfp-bootstrap-fraud --change-set-name create --region us-east-1
aws cloudformation wait stack-create-complete --stack-name pfp-bootstrap-fraud --region us-east-1
aws cloudformation update-termination-protection --enable-termination-protection --stack-name pfp-bootstrap-fraud --region us-east-1
```

Then set the application repository's protected CI/CD variables from the stack outputs (also in SSM under `/pfp/shared/bootstrap/<app>/`): `AWS_ROLE_ARN` = `DeployRoleArn`, `CFN_EXECUTION_ROLE_ARN` = `ExecutionRoleArn`, `AWS_DEFAULT_REGION` = `us-east-1`.

## The cost budget

The alert email is a `NoEcho` parameter given when the stack is applied, so it is never stored in this repository or shown in the stack's parameters. The application pipelines have no Budgets permissions, so an administrator applies it like the other bootstrap stacks:

```powershell
aws cloudformation create-change-set --stack-name pfp-bootstrap-budget --change-set-name create --change-set-type CREATE --template-body file://bootstrap/account-budget.yaml --parameters ParameterKey=AlertEmail,ParameterValue=<your email> ParameterKey=MonthlyLimitUsd,ParameterValue=20 --region us-east-1
```

Then review, execute and turn on termination protection as above. To change the limit later: `--change-set-type UPDATE` with `ParameterKey=AlertEmail,UsePreviousValue=true`. AWS Budgets is free for the first two budgets in an account.

## Updating

Same as creating, with `--change-set-type UPDATE` and `ParameterKey=<name>,UsePreviousValue=true` for every parameter you do not change. Review the plan: policies should show **Modify** with **Replacement False**; a replaced role gets a new ARN and breaks the CI/CD variables.

## Rules

- Naming: every application resource is `pfp-<env>-<app>-*` (Glue: `pfp_<env>_<app>*`). The pipeline roles themselves (`pfp-gitlab-<app>-deploy-role`, `pfp-cfn-<app>-execution-role`) do not match that pattern, so an application can never edit its own pipeline roles.
- Keys and security groups are tag-based: an application can only manage those tagged `App=<app>`.
- Before applying, validate policies with IAM Access Analyzer (`aws accessanalyzer validate-policy`) and test them with the IAM policy simulator.
