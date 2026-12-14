# Deployment Guide: Step by Step

How this repository goes from CloudFormation code to real AWS resources. One step at a time: each step explains **what** we do, **why**, **how**, the **advantages**, **other options** we could have used, common problems, and how to explain it in an interview.

| | |
|---|---|
| AWS region | `us-east-1` (N. Virginia) |
| Environments | dev, preprod, prod, created and deleted on demand to save cost (sit was removed in Step 8) |
| Deployment tool | AWS CloudFormation, run by GitLab CI/CD |
| Stacks deployed so far | `pfp-bootstrap-gitlab-oidc` (by hand; created in Step 3, updated in Step 11); `pfp-dev-network` (by the pipeline). Created and deleted by the pipeline on 2026-11-25: `pfp-preprod-network`, `pfp-prod-network` (Step 9 test); deleted: `pfp-sit-network` |

## Progress

| # | Step | Status |
|---|---|---|
| 1 | Check that your computer can talk to AWS | ✅ Done |
| 2 | Write the bootstrap template (GitLab OIDC provider + deploy and execution roles) | ✅ Done |
| 3 | Deploy the bootstrap stack once, from your computer | ✅ Done |
| 4 | Add the deploy job to the pipeline (CI/CD variables + `.cfn-deploy`) | ✅ Done |
| 5 | Deploy the network product to dev through the pipeline | ✅ Done |
| 6 | Protect existing resources (automatic rollback + pipeline safety check) | ✅ Done |
| 7 | Promote the network to sit (automatic after dev) | ✅ Done, later removed in Step 8 |
| 8 | Remove an environment through the pipeline (sit) | ✅ Done |
| 9 | preprod and prod deploy jobs with manual approval, plus destroy jobs for all environments | ✅ Done |
| 10 | Remove the NAT gateway option from the network product (use VPC endpoints) | ✅ Done |
| 11 | Bootstrap update (security groups, termination protection, NAT permissions removed); 11b: prod locked after deploy | ✅ Done |
| 12 | Interface VPC endpoints (instead of NAT), off by default; tested live; gateway endpoints restored after a console delete | ✅ Done |
| 12b | Shared CI templates in `ci/` (`ci-v1`, now `ci-v2`) included by every repository; 6 short lines per product | ✅ Done |
| 12c | Common tags set by the pipeline; templates keep only Name tags | Later (after the MVP) |
| 13 | Permissions boundary (13a), reusable per-application pipeline roles deployed for fraud (13b), fraud CI/CD variables (13c) | ✅ Done |
| 14 | `fraud-base` in `payment-fraud-platform/infra/`: KMS key, ECR, security groups, scoring role; deployed by the fraud team's own role; shared templates `ci-v2` (`CAPABILITIES`) | ✅ Done |
| 15 | `fraud-streaming`: MSK Serverless (Kafka), on demand (▶ / ■); MSK VPC endpoint permission; $20 account budget alert | ✅ Done (proven, then destroyed) |
| 16 | Backend code: fraud rules, simulator, scoring Lambda handler (27 tests); scoring image built, smoke-tested and pushed to ECR by the pipeline; OS updates took the scan from 55 findings to 0 | ✅ Done |
| 17 | `fraud-data` (DynamoDB, S3, Athena) and `fraud-processing` (scoring Lambda with its Kafka trigger, simulator Lambda, dashboard); live demo: 1,000 payments scored end to end (**MVP**) | ✅ Done (demo 2026-12-11, then destroyed) |
| 18 | `risk-analytics-portal`: pod role and ECR (`portal-base`), Streamlit page and image, EKS cluster on demand (`portal-eks`), Helm chart; laptop GitLab runner | ✅ Done (proven 2026-12-13, then destroyed) |
| 19 | Fraud Investigation Agent: an AI agent (Claude on Amazon Bedrock) that investigates REVIEW and BLOCK payments; Lambda with a narrow role; reports in the portal | ✅ Done (2026-12-14) |

The earlier plan of a central `platform` product (and central `data`, `streaming`, `containers`, `observability` products) was replaced on 2026-11-29 by app-owned infrastructure: see [Ownership model](#ownership-model-platform-team-and-app-teams).

Background concepts used in every step, and interview questions with answers, are at the end: [Concepts](#concepts) and [Interview questions](#interview-questions).

---

## Step 1: Check that your computer can talk to AWS

### What
Confirm that the AWS CLI on your computer is logged in, and to which account and identity.

### Why
- The bootstrap stack (Step 3) is deployed **from your computer**, so it must point at the right AWS account first.
- Deploying to the wrong account is a common and costly mistake. Checking first takes one second.

### How
```powershell
aws sts get-caller-identity
```

Example output:
```json
{
    "UserId": "AIDAXXXXXXXXXXXXXXXXX",
    "Account": "XXXXXXXXXXXX",
    "Arn": "arn:aws:iam::XXXXXXXXXXXX:user/<user-name>"
}
```

| Field | Meaning |
|---|---|
| `Account` | The 12-digit AWS account everything will be created in |
| `Arn` | Who you are logged in as. `user/...` is an IAM user; `assumed-role/...` is a role |
| `UserId` | Internal ID. `AIDA...` = IAM user, `AROA...` = role |

### Advantages
| Advantage | Detail |
|---|---|
| Safe | STS only answers "who am I?"; it reads and changes nothing |
| Free | No charge |
| Works everywhere | Same command on a laptop, in a pipeline, or on a server |

### Other options
| Option | How it works | Used here? |
|---|---|---|
| **IAM user access keys** (`aws configure`) | Long-lived key pair stored on the laptop | **Yes**, simplest for a personal account. Never committed, rotate regularly |
| IAM Identity Center (SSO) (`aws configure sso`) | Browser login, temporary credentials | Bank standard for people; worth switching to later |
| AWS CloudShell | A browser terminal already logged in as you | Good for quick checks; no local files or VS Code |
| Named profiles (`--profile`) | Several accounts or roles on one laptop | When there is more than one account |

### Common problems
| Message | Meaning | Fix |
|---|---|---|
| `Unable to locate credentials` | The CLI is not logged in | `aws configure` (access keys) or `aws configure sso` (SSO) |
| `ExpiredToken` | Temporary credentials expired | Log in again (`aws sso login`) |
| `InvalidClientTokenId` | Access key deleted or wrong | Create new keys or use SSO |
| Unexpected account | Wrong profile | Check `$env:AWS_PROFILE` or use `--profile <name>` |

### Good to know
- An IAM user's access keys are **long-lived** and stored in `~/.aws/credentials`. Never commit or share them (`.aws/` is in `.gitignore`).
- Banks avoid long-lived keys for people: they use **IAM Identity Center (SSO)**, which gives temporary credentials. Pipelines use **OIDC** (Step 2), also temporary.
- The account ID is not a secret, but avoid posting it publicly.

### Interview answer
> "Before any deployment I run `aws sts get-caller-identity` to confirm which account and identity my credentials resolve to. It's read-only and prevents deploying into the wrong account."

---

## Step 2: Write the bootstrap template (GitLab OIDC provider + deploy and execution roles)

### What
A small CloudFormation template, [`bootstrap/gitlab-oidc.yaml`](../bootstrap/gitlab-oidc.yaml), that creates three things:

```
┌──────────────────────────────────────────────────────────────────────┐
│ 1. GitLab OIDC provider                                              │
│    "AWS, trust identity tokens signed by https://gitlab.com"         │
├──────────────────────────────────────────────────────────────────────┤
│ 2. GitLab deploy role            <ProjectName>-gitlab-infra-deploy-role │
│    Used BY the pipeline                                              │
│    Trust:  only this GitLab project, only from branch main           │
│    Can:    run CloudFormation on <ProjectName>-* stacks, read SSM,   │
│            and hand the execution role to CloudFormation             │
│    Cannot: create VPCs, IAM roles or other resources by itself       │
├──────────────────────────────────────────────────────────────────────┤
│ 3. CloudFormation execution role <ProjectName>-cfn-execution-role    │
│    Used BY CloudFormation (only CloudFormation can assume it)        │
│    Can:    create the actual resources (networking + SSM for now)    │
└──────────────────────────────────────────────────────────────────────┘
```

| Parameter | Default | Meaning |
|---|---|---|
| `ProjectName` | `pfp` | Prefix for roles, stack names and SSM parameters the role may manage |
| `GitLabProjectPath` | `cloud-engineering-lab1/cloudformation-infra` | The only GitLab project allowed to deploy (path from the URL) |
| `AllowedBranch` | `main` | Only pipelines on this protected branch may deploy; feature branches can validate but never deploy |
| `GitLabAudience` | `https://gitlab.com` | Expected `aud` claim; must match `id_tokens` in `.gitlab-ci.yml` |

### Why two roles (separation of duties)
| | One role | Two roles (this design) |
|---|---|---|
| Pipeline credentials | Can create anything directly | Can only ask CloudFormation to deploy a reviewed template |
| If a pipeline job were compromised | Attacker gets full power | Attacker can only run CloudFormation, which is logged and visible as a stack |
| Audit | Mixed direct actions | Every resource change goes through CloudFormation |

> Analogy: the deploy role is a **manager** who approves work orders; the execution role is the **builder** who does the work, only on approved orders.

The execution role follows **least privilege**: today it can manage networking and the project's SSM parameters only. Permissions are added product by product (streaming, data, containers...) as each product is built.

### Key security details in the template
| Detail | Why |
|---|---|
| Trust condition `gitlab.com:sub` = `project_path:<project>:ref_type:branch:ref:main` | Another GitLab project, a fork, or a feature branch cannot assume the role |
| Trust condition `gitlab.com:aud` | The token must have been issued for AWS, not for another service |
| `iam:PassRole` only for the execution role, only to `cloudformation.amazonaws.com` | The pipeline cannot hand the execution role to anything else |
| CloudFormation permissions limited to stacks named `<ProjectName>-*` | The pipeline cannot touch other stacks in the account |
| SSM access limited to `/<ProjectName>/*` | Read only this project's parameters |
| Execution role trust limited by `aws:SourceAccount` | Only CloudFormation in this account can use it |
| `MaxSessionDuration: 3600` | Pipeline credentials expire after one hour at most |

### Why: the chicken-and-egg problem
The pipeline should deploy everything automatically, but to do that it needs permission in AWS, and that permission is itself an AWS resource. The pipeline cannot create its own access, so this one small stack is deployed **once, by a person**. After that, the pipeline deploys everything else.

> Analogy: when you move into a new office, someone hands you the first key. The bootstrap stack is that first key.

### Why CloudFormation, even for a one-time setup
| Clicking in the console | CloudFormation template |
|---|---|
| No record of what was created | Versioned in Git |
| No review | Reviewed in a merge request |
| Easy to mistype the trust policy (security risk) | Exact, repeatable, linted by cfn-lint |
| Hard to delete cleanly | One command deletes everything it created |

"Everything as code" includes the setup that makes the automation work.

### How the pipeline uses it (from Step 4)
```
1. A pipeline job starts on main
2. GitLab gives the job a short-lived identity token: "I am project cloudformation-infra, branch main"
3. The job asks AWS STS to assume the deploy role with that token (AssumeRoleWithWebIdentity)
4. AWS checks the trust policy; if it matches, it returns temporary credentials (about 1 hour)
5. The job deploys CloudFormation; the credentials expire on their own
```

### How (this step)
Write `bootstrap/gitlab-oidc.yaml` on a feature branch, validate it, and review it in a merge request. **Nothing is deployed in this step.**

```powershell
cfn-lint bootstrap/gitlab-oidc.yaml
yamllint --strict -c .yamllint.yml bootstrap/gitlab-oidc.yaml
# Ask AWS to check the syntax (read-only, creates nothing):
aws cloudformation validate-template --template-body file://bootstrap/gitlab-oidc.yaml --region us-east-1
```

`validate-template` reports `"Capabilities": ["CAPABILITY_NAMED_IAM"]`: AWS requires you to explicitly acknowledge templates that create named IAM roles. That flag is added when deploying in Step 3.

The pipeline's `validate:cloudformation` job lints `bootstrap/*.yaml` as well as product templates.

### Advantages
| Advantage | Detail |
|---|---|
| No stored AWS keys in GitLab | Nothing to leak, rotate, or forget |
| Short-lived credentials | A stolen token is useless after it expires |
| Least privilege | The trust policy limits which project and branch can deploy |
| Auditable | Every role assumption is recorded in AWS CloudTrail |
| Reproducible | The whole setup can be rebuilt from Git in minutes |

### Other options
| Option | How it works | Why not |
|---|---|---|
| Access keys stored as GitLab CI/CD variables | Pipeline uses an IAM user's long-lived keys | Keys can leak and must be rotated; OIDC needs no stored secret |
| Self-hosted GitLab runner on EC2 with an instance role | The runner machine itself has AWS permissions | Costs money to run, and every job on that runner gets the permissions |
| **GitLab OIDC + IAM roles** | Short-lived token exchanged for one-hour credentials | **Chosen** |
| One role that both deploys and builds | Simpler: a single role with all permissions | No separation of duties; a pipeline job could create resources directly |
| Terraform for the bootstrap | Same resources in HCL | Mixes tools; the rest of the repository is CloudFormation |

All seven ways a pipeline can sign in to AWS, and when each fits: [OIDC and the alternatives](#how-a-pipeline-signs-in-to-aws-oidc-and-the-alternatives).

### Common problems (when deployed in Step 3)
| Problem | Cause |
|---|---|
| `requires capabilities: [CAPABILITY_NAMED_IAM]` | IAM resources need explicit acknowledgement; add `--capabilities CAPABILITY_NAMED_IAM` |
| `AccessDenied` creating the role or provider | The person deploying lacks IAM permissions (usually needs administrator access) |
| `EntityAlreadyExists` for the OIDC provider | An account can have only one provider per URL; reuse the existing one |
| Pipeline later gets `Not authorized to perform sts:AssumeRoleWithWebIdentity` | Trust policy does not match the project path, branch, or audience |

### Interview answer
> "GitLab authenticates to AWS with OIDC. A bootstrap CloudFormation stack, deployed once, creates the GitLab identity provider and two roles. The deploy role's trust policy only allows our project from the main branch, and it can only drive CloudFormation and pass a separate execution role to it. The execution role, usable only by CloudFormation, creates the resources with least-privilege permissions that grow product by product. Jobs exchange GitLab's short-lived token for one-hour AWS credentials, so no access keys are stored in GitLab."

---

## Step 3: Deploy the bootstrap stack once, from your computer

### What
Create the GitLab OIDC provider, the deploy role and the execution role in the AWS account (`us-east-1`), using the Step 2 template. This is the **only** stack deployed by a person; the pipeline deploys everything else.

### Why
The pipeline cannot deploy anything until it has a way into AWS. This stack is that way in: the "first key".

### How: plan first, then apply

**3a. Create the plan (change set) without applying it**

```powershell
cd <path-to>\cloudformation-infra
aws cloudformation deploy `
  --template-file bootstrap/gitlab-oidc.yaml `
  --stack-name pfp-bootstrap-gitlab-oidc `
  --capabilities CAPABILITY_NAMED_IAM `
  --region us-east-1 `
  --no-execute-changeset
```

Output:
```
Waiting for changeset to be created..
Changeset created successfully. Run the following command to review changes:
aws cloudformation describe-change-set --change-set-name arn:aws:cloudformation:us-east-1:<account>:changeSet/...
```

**Review the plan:**
```powershell
aws cloudformation describe-change-set --change-set-name "<change-set-arn>" --region us-east-1 `
  --query "Changes[].ResourceChange.{Action:Action,LogicalId:LogicalResourceId,Type:ResourceType,Replacement:Replacement}"
```

| Action | Resource | Type |
|---|---|---|
| Add | `GitLabOidcProvider` | `AWS::IAM::OIDCProvider` |
| Add | `GitLabDeployRole` | `AWS::IAM::Role` |
| Add | `CloudFormationExecutionRole` | `AWS::IAM::Role` |

How to read any change set:

| Look for | Good sign | Warning sign |
|---|---|---|
| Action | `Add` only for a new stack | Unexpected `Modify` or `Remove` |
| Replacement | empty or `False` | `True`: the resource is deleted and recreated (data loss for databases) |
| Count | Matches the resources you expect | Extra or missing resources |

Status while waiting for review: change set `CREATE_COMPLETE` / execution `AVAILABLE`; stack `REVIEW_IN_PROGRESS`.

**3b. Apply the plan and wait**

```powershell
aws cloudformation execute-change-set --change-set-name "<change-set-arn>" --region us-east-1
aws cloudformation wait stack-create-complete --stack-name pfp-bootstrap-gitlab-oidc --region us-east-1
```

`execute-change-set` prints nothing; `wait` returns after about a minute with no output on success.

**Verify in AWS, not just in code**

```powershell
aws cloudformation describe-stacks --stack-name pfp-bootstrap-gitlab-oidc --region us-east-1 `
  --query "Stacks[0].{Status:StackStatus,Outputs:Outputs}"
aws iam get-role --role-name pfp-gitlab-infra-deploy-role `
  --query "Role.AssumeRolePolicyDocument.Statement[0].Condition"
```

| Check | Result |
|---|---|
| Stack status | `CREATE_COMPLETE` |
| OIDC provider | `arn:aws:iam::<account>:oidc-provider/gitlab.com` |
| Trust condition `gitlab.com:aud` | `https://gitlab.com` |
| Trust condition `gitlab.com:sub` | `project_path:cloud-engineering-lab1/cloudformation-infra:ref_type:branch:ref:main` |
| `MaxSessionDuration` | `3600` |

**Stack outputs, used in Step 4** (stored as GitLab CI/CD variables, not in the repository, because they contain the account ID):

| Output | GitLab variable |
|---|---|
| `GitLabDeployRoleArn` = `arn:aws:iam::<account>:role/pfp-gitlab-infra-deploy-role` | `AWS_ROLE_ARN` |
| `CloudFormationExecutionRoleArn` = `arn:aws:iam::<account>:role/pfp-cfn-execution-role` | `CFN_EXECUTION_ROLE_ARN` |

Stack status lifecycle seen in this step: `REVIEW_IN_PROGRESS` → `CREATE_IN_PROGRESS` → `CREATE_COMPLETE`.

### Advantages
| Advantage | Detail |
|---|---|
| No surprises | The change set shows exactly what will be created before anything happens |
| Same flow as production | Plan → review → apply is what the pipeline will do for prod, with an approval in the middle |
| Repeatable and reversible | The whole bootstrap can be recreated from Git, or removed with one `delete-stack` |
| Verified | Reading the trust policy back from IAM proves the security conditions are exactly right |
| Free | IAM roles and OIDC providers cost nothing |

### Other options
| Option | How it works | Why not (here) |
|---|---|---|
| AWS Console upload | Upload the template and click Create | No plan step, easy to type a wrong parameter |
| `aws cloudformation deploy` | One command: creates and runs the change set | Applies without showing the plan first |
| **Change set: create → review → execute** | Plan first, then apply | **Chosen**, same idea as the pipeline |
| StackSets | Roll the bootstrap out to many accounts at once | One account only; would fit a multi-account setup |

### Common problems
| Problem | Cause | Fix |
|---|---|---|
| `Requires capabilities: [CAPABILITY_NAMED_IAM]` | Flag missing | Add `--capabilities CAPABILITY_NAMED_IAM` |
| `AccessDenied` (iam:CreateRole, iam:CreateOpenIDConnectProvider) | The person deploying lacks IAM permissions | Use an identity with administrator access for the bootstrap |
| `EntityAlreadyExists` for the OIDC provider | The account already has a `gitlab.com` provider | Remove the provider from the template and reference the existing one |
| `No changes to deploy` | The stack already matches the template | Nothing to do |
| Stack `ROLLBACK_COMPLETE` | Creation failed and was rolled back | Read the reason with `aws cloudformation describe-stack-events`, fix, then `delete-stack` and deploy again |
| `wait` prints `Waiter StackCreateComplete failed` | Creation failed | Check `describe-stack-events` for the first `CREATE_FAILED` event |

### Interview answer
> "I deployed the bootstrap stack once from my workstation, still as CloudFormation. I created the change set first with `--no-execute-changeset`, confirmed it only added the OIDC provider and two roles with no replacements, then executed it. Afterwards I verified the trust policy directly in IAM, so only our project's main branch can assume the deploy role, and stored the role ARNs as GitLab CI/CD variables for the pipeline."

---

## Step 4: Add the deploy job to the pipeline

Two parts: **4a** store the role ARNs and region as GitLab CI/CD variables; **4b** add the deploy job to `.gitlab-ci.yml`.

### What

**4a. CI/CD variables** (GitLab project → Settings → CI/CD → Variables)

| Key | Value | Answers |
|---|---|---|
| `AWS_ROLE_ARN` | `arn:aws:iam::<account>:role/pfp-gitlab-infra-deploy-role` | Which role does GitLab log in as? |
| `CFN_EXECUTION_ROLE_ARN` | `arn:aws:iam::<account>:role/pfp-cfn-execution-role` | Which role does CloudFormation build with? |
| `AWS_DEFAULT_REGION` | `us-east-1` | Which region? |

| Option | Setting | Why |
|---|---|---|
| Visibility | Visible | Not secrets, so no masking needed |
| Protect variable | ✅ | Only pipelines on protected branches (`main`) can read them |
| Expand variable reference | ⬜ | Values contain no `$` |

**4b. Deploy job** in `.gitlab-ci.yml`: a reusable hidden template `.cfn-deploy` plus a small job per stack.

```yaml
deploy:network:dev:
  extends: .cfn-deploy
  resource_group: pfp-dev-network
  environment:
    name: dev
  variables:
    STACK_NAME: pfp-dev-network
    TEMPLATE_FILE: products/network/template.yaml
    PARAMETER_FILE: environments/dev/network.json
```

What `.cfn-deploy` does:

```
before_script  1. OIDC login: write GitLab's ID token to a file; the AWS CLI sees
                  AWS_ROLE_ARN + AWS_WEB_IDENTITY_TOKEN_FILE and assumes the deploy
                  role automatically (temporary credentials, max 1 hour)
               → prints "Logged in to AWS as: ...assumed-role/pfp-gitlab-infra-deploy-role/..."
script         2. Plan:   create-change-set (CREATE for a new stack, UPDATE otherwise)
                          --role-arn $CFN_EXECUTION_ROLE_ARN   (the "builder")
                          no changes → "already up to date", job succeeds
               3. Show:   table of planned changes in the job log
               3b. Check: stop if anything would be replaced or removed,
                          unless ALLOW_DESTRUCTIVE_CHANGES=true (added in Step 6)
               4. Apply:  execute-change-set, wait until complete
                          (a failure rolls back automatically)
               5. Result: table of stack outputs
```

### Why
| Decision | Reason |
|---|---|
| Variables instead of values in code | No account ID in Git history; the same repository works for any account; values change without a code change |
| Protected variables | Feature-branch pipelines cannot even read the role ARN (defence in depth on top of the trust policy) |
| Reusable `.cfn-deploy` template | A new stack or environment is a 6-line job; deploy logic lives in one place |
| `rules: main only` | Merge request and feature-branch pipelines validate but never deploy |
| Explicit change set, plan printed | Audit trail of exactly what changed, in every job log |
| `resource_group` | Two pipelines can never deploy the same stack at once |
| `interruptible: false` | A newer pipeline never cancels a deployment half-way |
| `environment: dev` | GitLab records deployment history under Operate → Environments |
| `amazon/aws-cli` image | Official image, nothing extra to install |

### How
1. Add the 3 variables in GitLab (Protected ✅).
2. Add `.cfn-deploy` and `deploy:network:dev` to `.gitlab-ci.yml` on a feature branch.
3. Validate locally: yamllint, YAML structure, `bash -n` on the deploy script.
4. Merge request (validation only), then merge.

Adding another stack later, for example sit:

```yaml
deploy:network:sit:
  extends: .cfn-deploy
  variables:
    STACK_NAME: pfp-sit-network
    TEMPLATE_FILE: products/network/template.yaml
    PARAMETER_FILE: environments/sit/network.json
```

### Advantages
| Advantage | Detail |
|---|---|
| No stored AWS keys | OIDC only; credentials last at most one hour |
| Reusable | One deploy template for every product and environment |
| Reviewable | Every infrastructure change goes through a merge request |
| Auditable | Change set table and outputs in every job log, plus GitLab environment history and CloudTrail |
| Safe | Main-only, one deployment at a time, never interrupted |

### Other options
| Option | How it works | Why not |
|---|---|---|
| `aws cloudformation deploy` in the job | Single command, no explicit change set | Cannot print the plan or stop on replacements before applying |
| **Explicit change set in a reusable job template** | Create, print, safety check, execute | **Chosen**: plan in the log and a safety stop |
| AWS CodePipeline | AWS-native pipeline with a CloudFormation action | A second CI tool next to GitLab |
| CloudFormation Git sync | AWS watches the repository and updates the stack | No lint, plan review or approval step |
| Copy the script into every job | One long job per stack | Duplication; `extends: .cfn-deploy` keeps one copy |

### Common problems
| Message in the job log | Cause | Fix |
|---|---|---|
| `Not authorized to perform sts:AssumeRoleWithWebIdentity` | Trust policy does not match (project path, branch, audience) | Check `gitlab.com:sub` / `aud` in the bootstrap stack and `aud` in `id_tokens` |
| `You must specify a region` | `AWS_DEFAULT_REGION` missing or not available | Add the variable; it is Protected, so it only exists on `main` |
| Job does not appear in the pipeline | Pipeline is not on `main` | Expected: deploy runs only after merge |
| `AccessDenied ... iam:PassRole` | Wrong `CFN_EXECUTION_ROLE_ARN` | Compare with the bootstrap stack output |
| `AccessDenied` for an `ec2:` or `ssm:` action during creation | Execution role lacks a permission the template needs | Add the permission to the execution role in the bootstrap template and redeploy the bootstrap |
| Stack `ROLLBACK_COMPLETE` | First creation failed | Read stack events, fix, delete the stack, then rerun the job |
| `Stopped without applying ... REPLACES or REMOVES existing resources` | The safety check found a replacement or removal | See Step 6: fix the template, or approve with `ALLOW_DESTRUCTIVE_CHANGES=true` |

### Interview answer
> "The pipeline has a reusable `.cfn-deploy` template. Each deploy job only names the stack, template and parameter file. On main, the job logs into AWS with OIDC using protected CI/CD variables for the role ARNs, creates a change set with a dedicated execution role, prints the plan, executes it and prints the outputs. It's restricted to main, uses a resource group so deployments never overlap, and is never interrupted."

---

## Step 5: Deploy the network product to dev through the pipeline

### What
The first real deployment by the pipeline: merge to `main` → `deploy:network:dev` creates stack `pfp-dev-network` in `us-east-1`.

### Why
Proves the whole chain works end to end: Git → merge request → pipeline → OIDC → CloudFormation → AWS, with nobody running a deploy command by hand.

### How
1. Merge the deploy job merge request.
2. GitLab → Build → Pipelines → the `main` pipeline → job `deploy:network:dev`. The log shows:
   - `Logged in to AWS as: arn:aws:sts::<account>:assumed-role/pfp-gitlab-infra-deploy-role/gitlab-...`
   - `Current stack status: NONE` → `Creating CREATE change set`
   - the planned changes table (all `Add`)
   - the outputs table
3. Verify in AWS (read-only):

```powershell
aws cloudformation describe-stacks --stack-name pfp-dev-network --region us-east-1 `
  --query "Stacks[0].{Status:StackStatus,RoleARN:RoleARN,Tags:Tags}"
aws ec2 describe-vpcs --region us-east-1 --filters Name=tag:Name,Values=pfp-dev-vpc
aws ssm get-parameters-by-path --path /pfp/dev/network --region us-east-1
```

Result:

| Check | Result |
|---|---|
| Stack `pfp-dev-network` | `CREATE_COMPLETE` in about 30 seconds |
| Who deployed | Tag `DeployedBy: gitlab-ci`; built with `pfp-cfn-execution-role` |
| Resources | 22, all `CREATE_COMPLETE` |
| VPC | `pfp-dev-vpc`, `10.10.0.0/16`, available |
| Subnets | public-a `10.10.0.0/24`, public-b `10.10.1.0/24`, private-a `10.10.10.0/24`, private-b `10.10.11.0/24` in us-east-1a and us-east-1b; public IPs only on public subnets |
| Gateway endpoints | S3 and DynamoDB |
| SSM | 5 parameters under `/pfp/dev/network/` |
| NAT gateways | 0 |
| Cost | $0 per month |

In the console: CloudFormation → Stacks → `pfp-dev-network`; VPC → Your VPCs → `pfp-dev-vpc` → **Resource map** tab for a diagram; Systems Manager → Parameter Store → `/pfp/dev/network/`. GitLab: Operate → Environments → dev shows the deployment history.

Do **not** change resources in the console: CloudFormation would no longer match reality (**drift**). Every change goes through Git, a merge request and the pipeline.

### Advantages
| Advantage | Detail |
|---|---|
| Fully automated | Merge is the only action a person takes |
| Traceable | Commit → pipeline → change set → stack events → resources |
| Repeatable | The same job pattern deploys sit, preprod and prod with their parameter files |
| Contract published | Later products read `/pfp/dev/network/*` from SSM instead of hard-coded IDs |

### Other options
| Option | How it works | Why not |
|---|---|---|
| Use the default VPC | Every account already has one | Public subnets only, no naming or CIDR plan, shared by everything |
| Three Availability Zones | Subnets in 3 AZs | More resilient, more subnets; 2 AZs are enough here (EKS and MSK minimum) |
| Private subnets only | No internet gateway at all | Possible later with endpoints; public subnets keep options open for load balancers |
| NAT gateway for outbound internet | Private subnets reach the internet | About $33/month per NAT; being replaced by VPC endpoints (Steps 10–12) |

### Common problems
| Problem | Cause | Fix |
|---|---|---|
| Deploy job skipped or missing | Validation failed earlier in the pipeline | Fix the failing validate job first |
| Change set fails with a permission error | Execution role missing an action | Extend the execution role in the bootstrap template |
| "No changes" on rerun | Stack already matches | Expected; the job succeeds |
| Console shows the VPC but values look wrong | Parameter file edited without merging, or console edits (drift) | Fix in Git; run drift detection on the stack |

### Interview answer
> "After merging, the main pipeline validated the change, then the deploy job authenticated with OIDC, created and printed a change set, and CloudFormation built 22 resources with the execution role: the VPC, two public and two private subnets across two AZs, route tables, free S3 and DynamoDB gateway endpoints and five SSM parameters. I verified the stack, its tags and the SSM outputs from the CLI. No NAT gateway, so it costs nothing."

---

## Step 6: Protect existing resources

### What
Make sure a deployment never leaves things broken and never destroys existing resources by accident:

1. **Automatic rollback** (CloudFormation default): a failed update returns the stack to its last working state.
2. **Pipeline safety check** (added to `.cfn-deploy`): if the change set **replaces** or **removes** an existing resource, the job stops before applying, unless a person explicitly allows it.

### Why
| Risk | Protected by |
|---|---|
| A deployment fails half-way | Automatic rollback: all-or-nothing |
| A change forces a resource to be recreated (for example a subnet CIDR change) | Safety check stops the job; replacement only happens after explicit approval |
| A resource is deleted because it was removed from the template | Safety check stops the job |
| A successful but unintended change | Change set printed in every job log, plus the safety check |

### How CloudFormation protects you by default

**Updates are all-or-nothing:**

```
Stack working (CREATE_COMPLETE / UPDATE_COMPLETE)
   │  pipeline deploys a change
   ▼
UPDATE_IN_PROGRESS
   ├── every change succeeds ──► UPDATE_COMPLETE              new version live
   └── any change fails ───────► UPDATE_ROLLBACK_IN_PROGRESS
                                 └► UPDATE_ROLLBACK_COMPLETE  old version still working
```

**Replacement is create-first, delete-last:**

```
1. Create the NEW resource            (old one still running)
2. Update everything that refers to it
3. Only after the WHOLE update succeeds → cleanup phase → delete the OLD resource
   If anything fails before step 3     → delete the new one, keep the old one
```

So existing resources remain until the new deployment has fully succeeded. The pipeline never uses `--disable-rollback`, which would leave a failed update half-applied.

**Exception:** if the very first creation of a stack fails, there is nothing to roll back to; the stack ends in `ROLLBACK_COMPLETE` with no resources. Fix the cause, delete the empty stack, and run the job again.

### How the pipeline safety check works

After creating and printing the change set, `.cfn-deploy` looks for risky changes:

```bash
aws cloudformation describe-change-set ... \
  --query "Changes[?ResourceChange.Action=='Remove' || ResourceChange.Replacement=='True' || ResourceChange.Replacement=='Conditional'].ResourceChange.[Action,LogicalResourceId,ResourceType,Replacement]"
```

| Change set contains | Meaning | Pipeline |
|---|---|---|
| Only `Add` | New resources | Applies |
| `Modify` with `Replacement: False` | Updated in place | Applies |
| `Modify` with `Replacement: True` | New resource created, old one deleted | **Stops** |
| `Modify` with `Replacement: Conditional` | May be replaced, depending on values | **Stops** |
| `Remove` | Resource deleted | **Stops** |

When it stops, the log shows the risky resources, the change set is deleted, the job fails, and **nothing in AWS changes**:

```
WARNING: this change set REPLACES or REMOVES existing resources:
Modify  PrivateSubnetA  AWS::EC2::Subnet  True
Stopped without applying. Existing resources are unchanged.
```

**To approve an intended replacement or removal:** GitLab → Build → Pipelines → **Run pipeline** → branch `main` → add variable `ALLOW_DESTRUCTIVE_CHANGES` = `true` → Run. The job log records who approved it. Only people allowed to run pipelines on the protected `main` branch can do this. Full explanation, `true` vs `false`, a decision checklist and real examples: [The ALLOW_DESTRUCTIVE_CHANGES safety switch](#the-allow_destructive_changes-safety-switch).

> **Requires:** Settings → CI/CD → Variables → **Minimum role to use pipeline variables = Maintainer**. New GitLab projects default to "No one allowed", which silently drops every variable typed in the Run pipeline form (found in Step 9).

### More safeguards, added when they are needed
| Safeguard | What it does | When |
|---|---|---|
| `DeletionPolicy: Retain` / `UpdateReplacePolicy: Retain` | The old resource is kept, not destroyed, even if CloudFormation replaces or deletes it | `data` product (DynamoDB, S3) |
| Stack policy | AWS refuses to replace or delete chosen resources unless the policy is deliberately changed | preprod and prod |
| Termination protection | The whole stack cannot be deleted by accident | preprod and prod |
| Rollback triggers | After an update, CloudFormation watches CloudWatch alarms and rolls back if one fires | When applications exist to monitor |

### Advantages
| Advantage | Detail |
|---|---|
| No half-finished deployments | All-or-nothing updates with automatic rollback |
| No accidental data or network loss | Replacements and deletions need explicit approval |
| Approval is recorded | The log shows who set `ALLOW_DESTRUCTIVE_CHANGES` |
| Zero cost | Uses CloudFormation features and one extra CLI call |

### Other options
| Option | How it works | Why not (yet) |
|---|---|---|
| Manual approval of every change set | A person approves each plan before execute | Slows every change; our check only stops risky ones |
| `--disable-rollback` | Keep failed resources for debugging | Leaves a half-built stack; never in shared environments |
| Stack policies, termination protection, Retain | AWS-level protection per resource or stack | Added when stateful resources and prod exist (see "More safeguards") |
| Policy-as-code (cfn-guard, Checkov) | Rules checked in the validate stage | Good next step for security rules |

### Common problems
| Situation | Meaning | What to do |
|---|---|---|
| Job stops with "REPLACES or REMOVES existing resources" | The plan would recreate or delete something | Check whether it is intended. If not, fix the template. If it is, run the pipeline with `ALLOW_DESTRUCTIVE_CHANGES=true` |
| Stack `UPDATE_ROLLBACK_COMPLETE` | An update failed and was rolled back; the old version is working | Read the first `UPDATE_FAILED` event, fix, deploy again |
| Stack `UPDATE_ROLLBACK_FAILED` | Rollback itself failed (rare, e.g. a resource changed outside CloudFormation) | `aws cloudformation continue-update-rollback`, after fixing the cause |
| Stack `ROLLBACK_COMPLETE` | The first creation failed | Delete the stack, fix, rerun |

### Interview answer
> "CloudFormation updates are all-or-nothing: if anything fails it rolls back automatically, and replaced resources are created first and only deleted in the cleanup phase after the whole update succeeds, so existing resources stay until the new deployment works. On top of that, our pipeline inspects every change set and stops before applying if anything would be replaced or removed. A person has to rerun it with an explicit approval variable, which is logged. For stateful resources we add Retain policies, and in preprod and prod stack policies and termination protection."

---

## Step 7: Promote the network to sit

> **Note:** sit was removed in [Step 8](#step-8-remove-an-environment-through-the-pipeline-sit); environments are now dev, preprod and prod. This step is kept as a record of how promotion with `needs` works, which Step 9 reuses for preprod and prod.

### What
A second deploy job, `deploy:network:sit`, deploys the **same network template** with **sit's parameter file**, automatically, and only after dev has succeeded.

```
merge to main
   │
   ▼
validate ──► deploy:network:dev ──(only if dev succeeded)──► deploy:network:sit
              pfp-dev-network                                  pfp-sit-network
              10.10.0.0/16                                     10.20.0.0/16
              /pfp/dev/network/*                               /pfp/sit/network/*
```

### Why
| Reason | Detail |
|---|---|
| Proves reusability | One template + a different parameter file = a new environment, with no copied code |
| Promotion order | Changes move through environments one at a time; if dev fails, sit is never touched |
| Realistic | Banks never change every environment at once; each environment is a checkpoint |
| Prepares Step 8 | preprod and prod use the same pattern, plus a manual approval |

### How
Twelve lines added to `.gitlab-ci.yml`:

```yaml
# Promotion: sit runs only after dev succeeded. Same template, sit parameters.
deploy:network:sit:
  extends: .cfn-deploy
  needs: ["deploy:network:dev"]
  resource_group: pfp-sit-network
  environment:
    name: sit
  variables:
    STACK_NAME: pfp-sit-network
    TEMPLATE_FILE: products/network/template.yaml
    PARAMETER_FILE: environments/sit/network.json
```

| Line | Purpose |
|---|---|
| `extends: .cfn-deploy` | Same OIDC login, change set, safety check and rollback as dev |
| `needs: ["deploy:network:dev"]` | Waits for dev; if dev fails, sit is skipped |
| `resource_group: pfp-sit-network` | Only one deployment of the sit stack at a time |
| `environment: sit` | GitLab keeps a separate deployment history for sit |
| `PARAMETER_FILE` | The only real difference from dev: sit's values |

No new template and no bootstrap change: the execution role can already build networks.

Checks before merging:

```powershell
cfn-lint products/network/template.yaml --parameter-files environments/sit/network.json
aws ec2 describe-vpcs --region us-east-1 --query "Vpcs[].CidrBlock"   # 10.20.0.0/16 must be free
```

After merging, the `main` pipeline showed:

```
validate ✅ → deploy:network:dev ✅ "No changes" → deploy:network:sit ✅ created pfp-sit-network
```

Result:

| Check | dev | sit |
|---|---|---|
| Stack | `pfp-dev-network`, unchanged | `pfp-sit-network`, `CREATE_COMPLETE` |
| Resources | 22 | 22 |
| VPC | `pfp-dev-vpc`, `10.10.0.0/16` | `pfp-sit-vpc`, `10.20.0.0/16` |
| Subnets | `10.10.0/1/10/11.0/24` | `10.20.0/1/10/11.0/24`, us-east-1a and 1b |
| SSM | `/pfp/dev/network/*` (5) | `/pfp/sit/network/*` (5) |
| Built by | `pfp-cfn-execution-role`, tag `DeployedBy: gitlab-ci` | same |
| NAT gateways / cost | 0 / $0 | 0 / $0 |

GitLab → Operate → Environments now lists **dev** and **sit**, each with its own deployment history.

### Advantages
| Advantage | Detail |
|---|---|
| No duplication | 12 lines of configuration, zero copied template code |
| Safe order | sit can never get ahead of dev |
| Independent environments | Separate stacks, VPCs, SSM paths, locks and histories |
| Idempotent | Re-running changes nothing when nothing changed (dev reported "No changes") |

### Other options
| Option | How it works | Why not |
|---|---|---|
| Manual promotion | A person clicks to deploy the next environment | Used for preprod and prod (Step 9) |
| Separate pipeline or repository per environment | Each environment deployed on its own | Duplication and drift between environments |
| Parent-child pipelines | A parent pipeline triggers one child per environment | Useful with many products; overkill for one |
| Branch per environment | Merging to a branch deploys there | Branches drift; one `main` plus promotion is simpler |

### Common problems
| Problem | Cause | Fix |
|---|---|---|
| sit job shows "skipped" | dev failed | Fix dev first; this is the intended behaviour |
| `needs` error: job not found | The job named in `needs` does not exist in this pipeline (renamed, or different rules) | Keep both jobs' names and rules in sync |
| Overlapping CIDR | Two environments share an address range | Keep the plan: dev 10.10, sit 10.20, preprod 10.30, prod 10.40 |
| sit values wrong | Wrong parameter file referenced | Check `PARAMETER_FILE` points to `environments/sit/` |

### Interview answer
> "We promote infrastructure through environments in order. The sit job reuses the same deploy template and network template with sit's parameter file, and uses `needs` so it only runs after dev succeeds; if dev fails, sit is never touched. Each environment has its own stack, VPC range, SSM path, lock and GitLab environment history. Preprod and prod follow the same pattern with a manual approval."

---

## Step 8: Remove an environment through the pipeline (sit)

### What
The project moved from four environments to three: **dev, preprod, prod**, created when needed and deleted when not, to save cost. sit was removed **through the pipeline**, not by hand, so the deletion is recorded like every deployment.

Four merge requests, one purpose each:

| Part | Merge request | Result |
|---|---|---|
| 8a | `ci: add reusable .cfn-destroy template and manual destroy job for sit` | New `destroy` stage, `.cfn-destroy` template, `destroy:network:sit` job |
| fix | `fix(ci): list stack resources with an action the deploy role allows` | The first run failed with AccessDenied (see Common problems) |
| 8b | (no code) a person clicked ▶ `destroy:network:sit` | `pfp-sit-network` deleted |
| 8c | `chore: remove the sit environment` | sit jobs, `environments/sit/` and every sit mention removed |
| 8d | `docs: add Step 8 to deployment guide` | This section |

### Why
| Reason | Detail |
|---|---|
| Cost | An environment that is not in use should not exist. With NAT gateways, EKS and MSK, an idle environment costs hundreds of dollars a month |
| Fewer environments | dev → preprod → prod is enough for one team; sit added cost and pipeline time without adding a different kind of test |
| Records | "We should have all records": every create **and** delete goes through Git and the pipeline, never through the console or a laptop |
| Repeatable | The same destroy template deletes any stack, so environments can be created and deleted on demand |

### Ways to delete a stack, and the one we chose
| # | Method | Record it leaves | Used here |
|---|---|---|---|
| 1 | AWS Console → Delete | CloudTrail only, under a person's name | No |
| 2 | AWS CLI `delete-stack` from a laptop | CloudTrail only | No |
| 3 | **GitLab destroy job (manual ▶)** | Merge request + job log + GitLab environment history + stack events + CloudTrail | **Yes: main method** |
| 4 | Nightly scheduled pipeline | Same as 3, triggered by a schedule | Later, for expensive stacks (EKS, MSK) |
| 5 | Parameter toggles (`Enable...=false`) | Merge request + deploy job | For optional parts (endpoints), not whole environments |
| 6 | Time-to-live tag + cleanup Lambda | CloudTrail + Lambda logs | Not needed for one team |

### How
**1. A reusable destroy template** in `.gitlab-ci.yml`:

```yaml
.cfn-destroy:
  extends: .cfn-deploy            # same image, OIDC login and main-only rule
  stage: destroy
  needs: []                       # can run even if a deploy job failed
  variables:
    GIT_STRATEGY: none            # deleting needs no repository files
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
      when: manual
      allow_failure: true         # a waiting manual job does not block the pipeline
  script:
    # 1. If the stack does not exist: "nothing to delete", exit 0 (safe to click twice)
    # 2. Print who asked:    "Deleting stack <name> (status ...), requested by <user>"
    # 3. Print what goes:    describe-stack-resources -> table of resources
    # 4. delete-stack --role-arn $CFN_EXECUTION_ROLE_ARN, then wait stack-delete-complete
    # 5. On failure: print the DELETE_FAILED events with reasons, exit 1
```

**2. One small job per stack**, linked to the environment:

```yaml
deploy:network:sit:
  ...
  environment:
    name: sit
    on_stop: destroy:network:sit     # adds a "Stop" button on the sit environment

destroy:network:sit:
  extends: .cfn-destroy
  resource_group: pfp-sit-network    # never runs at the same time as a sit deploy
  environment:
    name: sit
    action: stop                     # GitLab records the environment as "Stopped"
  variables:
    STACK_NAME: pfp-sit-network
```

| Setting | Purpose |
|---|---|
| `when: manual` | A destroy never runs by itself; a person clicks ▶ and the log names them |
| `environment: action: stop` + `on_stop` | GitLab shows a **Stop** button on the environment and records it as Stopped |
| Same `resource_group` as the deploy | A deploy and a delete of the same stack can never overlap |
| `--role-arn` execution role | CloudFormation deletes with the same least-privilege role that built the stack |
| `needs: []` | Clean-up is still possible when a deploy in the same pipeline failed |

**3. Run it:** GitLab → Operate → Environments → sit → **Stop**, or Build → Pipelines → newest `main` pipeline → ▶ `destroy:network:sit`.

**4. Verify (read-only):**

```powershell
aws cloudformation list-stacks --region us-east-1 --stack-status-filter DELETE_COMPLETE --query "StackSummaries[?StackName=='pfp-sit-network'].[StackStatus,DeletionTime]"
aws ec2 describe-vpcs --region us-east-1 --query "Vpcs[].CidrBlock"
aws ssm get-parameters-by-path --region us-east-1 --path /pfp/sit --recursive --query "length(Parameters)"
aws cloudtrail lookup-events --region us-east-1 --lookup-attributes AttributeKey=EventName,AttributeValue=DeleteStack --max-results 3 --query "Events[].[EventTime,Username]"
```

Result:

| Check | Result |
|---|---|
| `pfp-sit-network` | `DELETE_COMPLETE` |
| VPC `10.20.0.0/16` | Gone |
| SSM `/pfp/sit/*` | 0 parameters (removed with the stack) |
| dev | Untouched: `pfp-dev-network` `CREATE_COMPLETE`, 5 SSM parameters |
| CloudTrail `DeleteStack` | Made by the role session `gitlab-cloudformation-infra-<pipeline-id>`, i.e. by the pipeline, not a laptop |
| NAT / Elastic IPs | 0 / 0 |

### Where the records live
| Record | Shows | Kept |
|---|---|---|
| Git history + merge requests | **Why** and **what** changed, who approved | Permanently |
| GitLab job log | **Who** clicked ▶, **when**, the list of deleted resources | Per GitLab retention |
| GitLab environment history | sit marked **Stopped**, by whom and when | Permanently in the project |
| CloudFormation stack events | Every resource deleted, with timestamps | 90 days after deletion |
| AWS CloudTrail | Every API call (`DeleteStack`, `DeleteVpc`...) and which role made it | 90 days (free event history) |

Do not delete the stopped sit environment in GitLab: it is part of the record.

### Advantages
| Advantage | Detail |
|---|---|
| Full audit trail | Five independent records of every deletion |
| No laptop credentials | Deletes use the same OIDC role as deploys |
| Reusable | Any stack gets a destroy job in about eight lines |
| Safe to repeat | A missing stack is "nothing to delete", not an error |
| Cost control | Environments exist only while needed |

### Common problems
| Problem | Cause | Fix |
|---|---|---|
| `AccessDenied ... cloudformation:ListStackResources` | The script called an API action the deploy role is not granted (the role has `DescribeStackResources`, a different action) | Use `describe-stack-resources`. Do not widen the role when an allowed action does the same job. The job failed **before** `delete-stack`, so nothing was deleted |
| Retry still fails after the fix is merged | **Retry re-runs the old commit's script** | Run the job from the newest `main` pipeline instead |
| Paths like `/pfp/sit` rejected in Git Bash | Git Bash converts `/pfp/...` into a Windows path | Run in PowerShell, or set `MSYS_NO_PATHCONV=1` |
| `DELETE_FAILED` on the VPC | Something outside the stack still uses it (an ENI, an instance, a manually created security group) | Read the reason in the job log, remove the outside resource, run the destroy job again |
| Stop button missing on the environment | `on_stop` not set on the deploy job, or the job names do not match | Set `on_stop: <destroy job name>` exactly |

### Interview answer
> "Environments are created and deleted on demand to save cost, and both go through the pipeline so we have a full record. A shared `.cfn-destroy` template gives each stack a manual destroy job that is also the GitLab environment's stop action. It logs who asked and which resources will go, deletes with the same least-privilege CloudFormation role that built the stack, and is safe to run twice. The first run failed with AccessDenied because the script used an action the role wasn't granted; least privilege stopped it before anything was deleted, and I fixed the script instead of widening the role. Afterwards CloudTrail showed `DeleteStack` made by the pipeline's role session, not a person's laptop."

---

## Step 9: preprod and prod with manual approval, and destroy jobs for every environment

### What
Every environment now has a **deploy** job and a **destroy** job, all built from the two shared templates:

```
merge to main
  │
  ▼
validate ─► deploy:network:dev ─► ▶ deploy:network:preprod ─► ▶ deploy:network:prod
           (automatic)           (manual approval)             (manual, only after preprod)

destroy stage (all manual):
  ▶ destroy:network:dev 🔒     ▶ destroy:network:preprod     ▶ destroy:network:prod 🔒
  🔒 = needs CONFIRM_DESTROY=<stack name>
```

| Environment | Deploy | Destroy | Why |
|---|---|---|---|
| dev | Automatic on every merge to main | Manual + typed confirmation | The working environment: always up to date, hard to delete by accident |
| preprod | Manual ▶, after dev | Manual, one click (Stop button) | Temporary: created to test a release, then removed |
| prod | Manual ▶, only after preprod | Manual + typed confirmation | Most important: two explicit decisions to change, a typed name to delete |

Environments are created **on demand**: preprod and prod exist only after someone clicks ▶, and are deleted when no longer needed.

### Why
| Reason | Detail |
|---|---|
| Approval gate | Nothing reaches preprod or prod without a person deciding; the click is logged with name and time |
| Order is enforced | `needs` makes prod impossible before preprod, and preprod impossible before dev |
| Cost | Environments exist only while needed |
| Safety | Typed confirmation for the environments that matter; one click for the throw-away one |
| Reuse | Six jobs, zero copied logic: each job only sets names and files |

### How
**1. A shared approval rule** (`.manual-approval`), mixed into preprod and prod:

```yaml
.manual-approval:
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
      when: manual
      allow_failure: false        # pipeline waits ("blocked") until someone clicks

deploy:network:preprod:
  extends: [.cfn-deploy, .manual-approval]    # later entries override earlier ones
  needs: ["deploy:network:dev"]
  resource_group: pfp-preprod-network
  environment:
    name: preprod
    on_stop: destroy:network:preprod
  variables:
    STACK_NAME: pfp-preprod-network
    TEMPLATE_FILE: products/network/template.yaml
    PARAMETER_FILE: environments/preprod/network.json
```

prod is the same with `needs: ["deploy:network:preprod"]` and prod's files.

**2. An optional confirmation guard** in `.cfn-destroy`, turned on per job:

```yaml
      if [ "${REQUIRE_CONFIRMATION:-false}" = "true" ] && [ "${CONFIRM_DESTROY:-}" != "$STACK_NAME" ]; then
        echo "Refusing to delete $STACK_NAME: confirmation required. Nothing was deleted."
        exit 1
      fi
```

```yaml
destroy:network:prod:
  extends: .cfn-destroy
  ...
  variables:
    STACK_NAME: pfp-prod-network
    REQUIRE_CONFIRMATION: "true"     # must run with CONFIRM_DESTROY=pfp-prod-network
```

**3. One GitLab setting:** Settings → CI/CD → Variables → **Minimum role to use pipeline variables = Maintainer**. Without it GitLab ignores typed variables and the guard can never be satisfied.

**4. Using it:**

| To | Do |
|---|---|
| Create preprod | Newest `main` pipeline → ▶ `deploy:network:preprod` |
| Create prod | Same pipeline, after preprod succeeded → ▶ `deploy:network:prod` |
| Delete preprod | Operate → Environments → preprod → **Stop** |
| Delete dev or prod | Build → Pipelines → **New pipeline** → `main`, variable `CONFIRM_DESTROY` = `pfp-<env>-network` → Run → ■ `destroy:network:<env>` |

**5. Tested end to end on 2026-11-25:**

| Time (UTC) | Action | Result |
|---|---|---|
| 18:34 | ▶ preprod | `pfp-preprod-network` created (10.30.0.0/16, 22 resources, 5 SSM parameters) |
| 18:39 | Stop preprod | Deleted |
| 18:42 | ▶ prod (preprod had succeeded in that pipeline) | `pfp-prod-network` created (10.40.0.0/16) |
| 18:51, 19:01 | Destroy prod without confirmation | **Refused, nothing deleted** (variables were blocked by the project setting) |
| — | Setting changed to Maintainer | — |
| 19:53 | Destroy prod with `CONFIRM_DESTROY` | Deleted. dev untouched; NAT 0, Elastic IPs 0 |

### Advantages
| Advantage | Detail |
|---|---|
| Real approval gate on GitLab Free | Manual job + protected `main` + maintainers only |
| Enforced order | dev → preprod → prod, never skipped |
| Two levels of delete safety | One click for temporary preprod, typed name for dev and prod |
| Everything recorded | Who clicked, who confirmed (the variable is saved with the pipeline), CloudTrail |
| Cheap | preprod and prod cost nothing while they don't exist |

### Other options
| Option | How it works | Why not (now) |
|---|---|---|
| **Protected environments** with required approvers | GitLab blocks the job until named people approve in the UI | GitLab **Premium**. The best choice in a bank; our manual job + protected branch is the Free equivalent |
| Deploy prod from **tags** (`v1.2.0`) | prod jobs run only on tag pipelines | Good for releases; adds a release process we don't need yet |
| **Separate branches** per environment (`preprod`, `prod`) | Merge to a branch to deploy there | Branches drift apart; one `main` plus promotion is simpler and safer |
| Separate **AWS accounts** per environment | Each environment in its own account (AWS Organizations) | Bank standard for isolation; one account is enough for this project |
| **Termination protection** on prod | AWS itself refuses `DeleteStack` until protection is turned off | Planned with the Step 11 bootstrap update (the deploy role needs `UpdateTerminationProtection`) |
| `allow_failure: true` on manual deploys | Pipeline shows "passed" instead of "blocked" | "Blocked" is clearer: it shows a release is waiting for approval |

### Common problems
| Problem | Cause | Fix |
|---|---|---|
| Pipeline shows **Blocked** | A manual deploy with `allow_failure: false` is waiting | Normal: click ▶ to approve, or leave it |
| Pipeline shows **Canceled** although preprod worked | Someone pressed Cancel while prod was still waiting; the status covers **all** jobs | Nothing finished is undone. Check which job was cancelled and by whom |
| Pipeline shows **Warning** | A job with `allow_failure: true` failed (for example a refused destroy) | Open the job; for a refused destroy nothing was deleted |
| prod's ▶ is greyed out | `needs`: preprod has not succeeded in this pipeline | Run preprod first |
| Typed `CONFIRM_DESTROY` but still "Refusing to delete" | Project setting "Minimum role to use pipeline variables" was **No one allowed** | Set it to **Maintainer** |
| Clicked the job's ▶/■ icon, no variable form | The icon runs the job straight away | Set the variable on **New pipeline**, or click the job **name** |
| **Retry** still runs old code | Retry re-runs the old commit | Use the newest `main` pipeline |
| ▶ at the top of the destroy stage | "Run all manual jobs in this stage" | Never click it. dev and prod refuse without confirmation, so at most preprod is removed |
| Stop button does nothing for dev or prod | Stop cannot pass variables, so the guard refuses | Use New pipeline with `CONFIRM_DESTROY` |

### Interview answer
> "Our pipeline promotes infrastructure dev → preprod → prod. dev deploys automatically on merge; preprod and prod are manual jobs, so a maintainer has to click to approve, and `needs` guarantees prod can't run before preprod. On GitLab Premium I'd use protected environments with required approvers; on Free, a manual job on a protected main branch gives the same control. Every environment also has a manual destroy job; dev and prod refuse to delete unless the person types the stack name as a pipeline variable. While testing we found GitLab's default blocks pipeline variables, so the guard refused even correct attempts. That's the safe failure direction, and we fixed it by allowing variables for maintainers only."

---

## Step 10: Remove the NAT gateway, use VPC endpoints for private subnets

### What
The network product no longer has a NAT gateway option. **Private subnets have no route to the internet.** Everything in them reaches AWS services through **VPC endpoints**:

| Endpoint type | What it is | Services | Cost (us-east-1) | Status |
|---|---|---|---|---|
| **Gateway endpoint** | An entry in the private route tables | S3 and DynamoDB only | **Free** | In the template since Step 5 |
| **Interface endpoint** (PrivateLink) | A private network interface (ENI) with a private IP in the subnet, one per service per AZ | Almost every other AWS service | ~$0.01 per hour per AZ (~$7.30/month) + $0.01/GB | Step 12, off by default |

```
Private subnet ──► route table ──► S3 / DynamoDB gateway endpoints ──► S3, DynamoDB
      │
      └──► interface endpoints (Step 12) ──► ECR, STS, SSM, Secrets Manager, Bedrock, ...
      ✗ no 0.0.0.0/0 route: no internet
```

### Why
| Reason | Detail |
|---|---|
| Security | No internet egress from private workloads: data cannot be sent to the internet, even by compromised code. Traffic to AWS stays on the AWS network |
| Bank pattern | Regulated companies commonly run private workloads with **no internet egress, only VPC endpoints**, and add endpoint policies to restrict which resources can be reached |
| Cost control | Gateway endpoints are free. Interface endpoints are switched on only while the services that need them exist |
| Simpler template | One less option that could be switched on by mistake |

### How
**Removed** from `products/network/template.yaml`: the `EnableNatGateway` parameter, the `CreateNatGateway` condition, `NatGatewayEip`, `NatGateway`, `PrivateRouteANat`, `PrivateRouteBNat` and the `NatGatewayEnabled` output. **Removed** the parameter from all three `environments/<env>/network.json` files in the **same** merge request: CloudFormation rejects a parameter that the template does not declare. Also updated `metadata.yaml`, `README.md` and `CLAUDE.md`.

The NAT was never created in any environment (`EnableNatGateway` was always `false`), so dev keeps exactly the same 22 resources and the change set has nothing to replace or remove.

Checks before merging:

| Check | Result |
|---|---|
| yamllint, JSON, cfn-lint (template alone and with each environment's parameters) | Pass |
| dev resources before vs after | 22 → 22, none removed or added |
| Parameter files match the template's parameters | dev, preprod, prod: yes |
| Remaining `0.0.0.0/0` route | Only the **public** route table → internet gateway |

**What each component will use** (endpoints added in Step 12, only the ones a stage needs):

| Component (private subnet) | Needs to reach | Endpoint |
|---|---|---|
| Scoring Lambda | DynamoDB, S3 | Gateway (free) |
| | SSM Parameter Store, Secrets Manager | `ssm`, `secretsmanager` |
| MSK → Lambda trigger (event source mapping runs in the VPC) | Lambda, STS | `lambda`, `sts` |
| Fraud Investigation Agent | Bedrock, DynamoDB | None: it runs **outside the VPC** (design decision), protected by its narrow IAM role |
| EKS worker nodes (private subnets, design decision) | Pull images, join the cluster, logs | `ecr.api`, `ecr.dkr`, `ec2`, `eks`, `eks-auth`, `sts`, `logs` + S3 gateway (image layers are stored in S3) |
| Risk analytics portal (on EKS) | DynamoDB (Athena, Glue and Bedrock planned) | Gateway (free); `athena`, `glue`, `bedrock-runtime` for the planned features |
| Aurora, MSK brokers | Nothing outside the VPC | None |

**What no longer works without internet, and the replacement:**

| Does not work | Instead |
|---|---|
| Pulling images from Docker Hub or other public registries | Build in GitLab (the runner has internet) and push to **ECR**; pods pull only from ECR |
| `pip install` or downloads at runtime | Install everything **when building the image** |
| Calling non-AWS APIs | Not needed in this project. If ever needed: a NAT gateway or an egress proxy with an allow-list |

### NAT gateway vs VPC endpoints: comparison

| | NAT gateway | Gateway endpoint (S3, DynamoDB) | Interface endpoint |
|---|---|---|---|
| What it gives | Outbound **internet** for private subnets | Private access to S3 / DynamoDB | Private access to one AWS service |
| Reaches non-AWS sites | **Yes** | No | No |
| Hourly cost (us-east-1) | ~$0.045 per NAT | Free | ~$0.01 per endpoint per AZ |
| Data cost | ~$0.045/GB | Free | ~$0.01/GB |
| One for many services | Yes, one NAT serves everything | One per service (2 exist) | One **per service per AZ** |
| Security | Any destination on the internet unless restricted (firewall, proxy) | Traffic never leaves AWS; endpoint policies can limit buckets and tables | Same, plus security groups on the endpoint |
| Resilience | One per AZ for high availability | Regional, highly available | One per AZ you enable |

**Cost depends on how many endpoints and for how long**:

| Scenario | 1 NAT gateway | ~12 interface endpoints, 1 AZ | ~12 interface endpoints, 2 AZs |
|---|---|---|---|
| On all month | ~$33 | ~$88 | ~$175 |
| On 2 hours a day (this project) | ~$2.70 | ~$7.20 | ~$14.40 |
| Moving 100 GB | ~$4.50 | ~$1 | ~$1 |

So endpoints are **not automatically cheaper**: they win on security, on data cost, and when only a few are needed; a NAT wins on hourly cost when many services are used and on internet access. We accept a few dollars more per month for no internet egress, and keep it low by enabling only the endpoints each stage needs and deleting environments when idle.

### When to use which

| Use | When |
|---|---|
| **Gateway endpoints** | Always, for S3 and DynamoDB. Free, and they also cut NAT data charges when a NAT exists |
| **Interface endpoints only (no NAT)** | Workloads only talk to AWS services; security or compliance requires no internet egress (banks, payments, health); data volumes are high |
| **NAT gateway** | Workloads must reach the internet: third-party APIs, public package registries, software updates; or many AWS services are used 24/7 by a small team and cost matters more than isolation |
| **Both** | Endpoints for AWS traffic (cheaper per GB, private) plus a NAT for the few internet calls, usually with a network firewall or proxy allow-list in front |
| **Central egress** (large companies) | One shared NAT or firewall VPC behind a Transit Gateway serves many accounts; shared interface endpoints in a hub VPC |

### Advantages
| Advantage | Detail |
|---|---|
| No internet egress | Smaller attack surface; nothing can leave for the internet |
| Private AWS traffic | Requests to S3, DynamoDB and other services never cross the internet |
| Cheaper data | $0.01/GB or free, instead of $0.045/GB through a NAT |
| Fine-grained control | Endpoint policies and security groups per service |
| No idle NAT bill | Nothing is charged while the environment is only a VPC |

### Other options
| Option | Why not |
|---|---|
| Keep the NAT as an optional switch | Allowed internet egress by mistake is the risk we want to remove; can be re-added if a real internet need appears |
| NAT instance (an EC2 acting as NAT) | Cheaper, but we would patch, scale and secure it ourselves |
| Egress proxy or AWS Network Firewall with allow-list | The bank answer when **some** internet is required; more cost and setup than this project needs |
| IPv6 with an egress-only internet gateway | Free outbound, but many AWS services and tools still expect IPv4 |
| Run Lambdas outside the VPC | They reach AWS services over public endpoints without any VPC endpoints, but cannot reach MSK or Aurora in private subnets. **Used for the Investigation Agent**, which only calls AWS services; not possible for the Scoring Lambda, which reads from MSK |
| EKS worker node in a public subnet | No endpoints needed, but the node has a public IP and internet access. Rejected: the node stays private and uses endpoints |

### Common problems
| Problem | Cause | Fix |
|---|---|---|
| Deploy fails: parameter `EnableNatGateway` does not exist | A parameter file still sets it | Remove it from every `environments/<env>/network.json` in the same merge request |
| Pod stuck in `ImagePullBackOff` | Image is on Docker Hub, or the ECR endpoints or S3 gateway endpoint are missing | Push images to ECR; enable `ecr.api`, `ecr.dkr` and keep the S3 gateway endpoint |
| Lambda times out calling Secrets Manager or SSM | No interface endpoint, so the call has nowhere to go | Enable the endpoint, with private DNS on and a security group allowing 443 from the VPC |
| EKS nodes never join the cluster | Missing `ec2`, `eks`, `sts` or ECR endpoints | Enable the endpoints in the subnets the nodes use |
| Endpoint exists but calls still time out | Private DNS disabled, or the endpoint security group blocks 443 | Turn on private DNS; allow TCP 443 from the VPC CIDR |
| Unexpected endpoint bill | Interface endpoints left on with no workload | Switch them off (Step 12 parameter) or delete the environment |

### Interview answer
> "Our private subnets have no route to the internet. S3 and DynamoDB are reached through free gateway endpoints, and other AWS services such as ECR, STS, Secrets Manager and Bedrock through interface endpoints that we enable only when the stage needs them. That removes internet egress, which is the usual requirement in banking, and makes data transfer cheaper than through a NAT. It isn't automatically cheaper per hour: twelve interface endpoints cost more than one NAT if left on all month, so we enable only the endpoints each workload needs and delete environments when idle. Images come only from ECR and dependencies are baked in at build time. If we ever needed internet access, I'd add a NAT behind a firewall allow-list rather than open egress."

---

## Step 11: Update the pipeline's permissions (bootstrap roles)

### What
Change what the pipeline's two IAM roles may do, in `bootstrap/gitlab-oidc.yaml`, and apply the change **by hand from a workstation** with a reviewed change set.

| Role | Added | Removed | Why |
|---|---|---|---|
| Execution role (`pfp-cfn-execution-role`, used by CloudFormation) | `ec2:CreateSecurityGroup`, `DeleteSecurityGroup`, `Authorize/RevokeSecurityGroupIngress`, `Authorize/RevokeSecurityGroupEgress`; `route53:AssociateVPCWithHostedZone` | `ec2:AllocateAddress`, `ReleaseAddress`, `CreateNatGateway`, `DeleteNatGateway` | Interface endpoints (Step 12) need a security group and private DNS; the NAT option no longer exists (Step 10) |
| Deploy role (`pfp-gitlab-infra-deploy-role`, used by the pipeline) | `cloudformation:UpdateTerminationProtection` on `pfp-*` stacks | — | Lets the pipeline lock prod (Step 11b) |

**No `iam:*` action was added to either role.**

### Why
| Reason | Detail |
|---|---|
| The next steps need it | Without the security group actions, Step 12 fails with AccessDenied, as Step 8 did with `ListStackResources` |
| Least privilege | Permissions nothing uses are a risk; the NAT and Elastic IP actions were removed with the NAT option |
| The pipeline cannot do it itself | Neither role has IAM rights, on purpose, so the pipeline can never give itself more power. An administrator applies bootstrap changes |
| Enterprise pattern | Banks keep pipeline permissions in a separate, rarely changed stack owned by the platform or security team |

```
Normal change:      merge request ──► pipeline (deploy role) ──► CloudFormation (execution role) ──► resources
Permission change:  merge request ──► merge ──► administrator applies the bootstrap change set from a workstation
```

### How
**1. Change the template** on a feature branch, merge request, merge. The pipeline only **lints** `bootstrap/`; it never deploys it.

**2. Plan from the workstation** (nothing changes yet). `UsePreviousValue` keeps the four parameters exactly as they are:

```powershell
aws cloudformation create-change-set --stack-name pfp-bootstrap-gitlab-oidc --change-set-name step11-permissions --change-set-type UPDATE --template-body file://bootstrap/gitlab-oidc.yaml --parameters ParameterKey=ProjectName,UsePreviousValue=true ParameterKey=GitLabProjectPath,UsePreviousValue=true ParameterKey=AllowedBranch,UsePreviousValue=true ParameterKey=GitLabAudience,UsePreviousValue=true --capabilities CAPABILITY_NAMED_IAM --region us-east-1
```

**3. Review the plan:**

```powershell
aws cloudformation describe-change-set --stack-name pfp-bootstrap-gitlab-oidc --change-set-name step11-permissions --region us-east-1 --query "Changes[].ResourceChange.{Action:Action,Resource:LogicalResourceId,Replacement:Replacement}" --output table
```

| Action | Resource | Replacement | Changed |
|---|---|---|---|
| Modify | CloudFormationExecutionRole | False | Policies |
| Modify | GitLabDeployRole | False | Policies |

OIDC provider not in the plan; parameters unchanged; nothing removed or replaced.

**4. Apply and wait:**

```powershell
aws cloudformation execute-change-set --stack-name pfp-bootstrap-gitlab-oidc --change-set-name step11-permissions --region us-east-1
aws cloudformation wait stack-update-complete --stack-name pfp-bootstrap-gitlab-oidc --region us-east-1
```

Result: `UPDATE_COMPLETE`. Role names and ARNs did not change, so the GitLab CI/CD variables stay valid.

**5. Prove it with the IAM policy simulator** (read-only: AWS answers "would this be allowed?" without doing anything):

```powershell
aws iam simulate-principal-policy --policy-source-arn <execution-role-arn> --action-names ec2:CreateSecurityGroup ec2:CreateNatGateway iam:CreateRole --query "EvaluationResults[].[EvalActionName,EvalDecision]" --output text
```

| Role | Action | Result |
|---|---|---|
| Deploy role | `cloudformation:UpdateTerminationProtection` | allowed |
| Execution role | `ec2:CreateSecurityGroup`, `ec2:AuthorizeSecurityGroupIngress` | allowed |
| Execution role | `ec2:CreateNatGateway`, `ec2:AllocateAddress` | implicitDeny (removed) |
| Execution role | `iam:CreateRole` | implicitDeny (no IAM rights) |

Before writing the change, the deployed template was compared with Git: they matched, so the plan showed only this change.

### Advantages
| Advantage | Detail |
|---|---|
| The pipeline cannot escalate | It has no way to edit its own roles |
| Reviewed twice | Once as a merge request, once as a change set before applying |
| Proven, not assumed | The policy simulator confirms new permissions work and removed ones are gone |
| Nothing else touched | Policies only; names, ARNs, trust and GitLab variables unchanged |

### Other options
| Option | How it works | Why not (now) |
|---|---|---|
| **Bootstrap pipeline job** | A separate manual job with its own more powerful role applies the bootstrap; nothing runs from a laptop | The enterprise answer and a good future improvement. That role must itself be created by hand once, and it is a high-value target that needs tight trust rules |
| Give the deploy role IAM rights | The pipeline updates its own roles | Lets a compromised pipeline give itself any permission |
| Wildcard permissions (`ec2:*`) | Never AccessDenied again | Far more than needed; fails any security review |
| AWS Control Tower / Account Factory customizations | A central team rolls pipeline roles out to every account | Fits many accounts; this project has one |
| Console edit of the role policy | Click and save | Drift: Git no longer matches AWS, and there is no plan or review |

### Common problems
| Problem | Cause | Fix |
|---|---|---|
| `InsufficientCapabilitiesException` | Missing `--capabilities CAPABILITY_NAMED_IAM` | Add it: the stack changes named IAM roles |
| Plan shows `Replacement: True` on a role | A changed role name or path | Stop. Keep names stable; a replaced role gets a new ARN and breaks the GitLab variables |
| Parameters changed unexpectedly | Parameters not passed with `UsePreviousValue=true` | Pass every parameter with `UsePreviousValue=true` |
| Git and AWS differ before the change | Someone edited the role in the console | Compare `get-template` with Git first; fix the drift before planning |
| Pipeline still gets AccessDenied after the update | The change set was created but never executed, or the wrong action name | Check the stack is `UPDATE_COMPLETE`; test the exact action with the policy simulator |
| Simulator says denied for a resource-scoped action | Simulated against `*` instead of a `pfp-*` ARN | Pass `--resource-arns` matching the policy's resource |

### Interview answer
> "Our pipeline roles live in a separate bootstrap stack. The pipeline has no IAM rights, so it can't change its own permissions; an administrator applies bootstrap changes from a reviewed change set. When we removed the NAT gateway we also removed the unused NAT permissions, and added only what the next step needed: security group actions for VPC endpoints and termination protection for prod. I checked the deployed template matched Git first, reviewed the plan showed only policy changes with no replacement, then proved the result with the IAM policy simulator. In a larger organisation I'd move this to a separate, tightly trusted bootstrap pipeline owned by the platform team."

---

## Step 11b: Lock prod with termination protection

### What
After every successful deploy of prod, the pipeline turns on **CloudFormation termination protection** for `pfp-prod-network`. AWS then refuses **every** delete of that stack, from the pipeline, the console or the CLI, until the protection is turned off on purpose. The prod destroy job turns it off only after the typed confirmation passes.

### Why
| Without it | With it |
|---|---|
| The pipeline guard (`CONFIRM_DESTROY`) only protects deletes that go through GitLab | AWS itself blocks deletes from anywhere |
| An administrator in the console could delete prod with one click | The console shows an error; protection must be turned off first, which is a separate, logged action |

The pipeline guard is like a receptionist who asks "are you sure?"; termination protection is a lock on the door.

### How
**`.cfn-deploy`**: a small function, called after a successful deploy **and** on the "no changes" path, so prod is locked even when nothing changed:

```bash
protect_stack() {
  if [ "${TERMINATION_PROTECTION:-false}" = "true" ]; then
    aws cloudformation update-termination-protection --enable-termination-protection \
      --stack-name "$STACK_NAME" > /dev/null
    echo "Termination protection: ON for $STACK_NAME"
  fi
}
```

**`.cfn-destroy`**: after the `CONFIRM_DESTROY` check passes:

```bash
PROTECTED=$(aws cloudformation describe-stacks --stack-name "$STACK_NAME" \
  --query "Stacks[0].EnableTerminationProtection" --output text)
if [ "$PROTECTED" = "True" ]; then
  if [ "${REQUIRE_CONFIRMATION:-false}" != "true" ]; then
    echo "Refusing: termination protection is on and this job has no confirmation guard."
    exit 1
  fi
  echo "Turning OFF termination protection for $STACK_NAME (confirmed by $GITLAB_USER_LOGIN)"
  aws cloudformation update-termination-protection --no-enable-termination-protection --stack-name "$STACK_NAME"
fi
```

**`deploy:network:prod`**: `TERMINATION_PROTECTION: "true"`.

Tested before merging with a fake `aws` command (no AWS calls):

| Scenario | Result |
|---|---|
| Deploy prod with changes / with no changes | Protection on, both times |
| Deploy dev | No protection |
| Destroy prod without confirmation | Refused; protection untouched |
| Destroy prod with confirmation | Protection off (logged), then delete |
| Protected stack, job without a confirmation guard | Refused |
| Unprotected preprod | Deleted with one click |

A live test (deploy prod, try to delete it in the console, delete it with confirmation) is planned.

**Protection layers for prod now:**

| # | Layer | Stops |
|---|---|---|
| 1 | Manual approval, maintainers only | Accidental or unauthorised deploys |
| 2 | `needs`: preprod must succeed first | Skipping the rehearsal |
| 3 | Safety check on every change set | Replacing or removing resources without approval |
| 4 | `CONFIRM_DESTROY=pfp-prod-network` | Deleting prod by clicking the wrong job |
| 5 | Termination protection | Deleting prod from the console or CLI |

### Advantages
| Advantage | Detail |
|---|---|
| Protection outside the pipeline | Covers the console and CLI too |
| Self-healing | Every prod deploy turns it back on, even if someone turned it off |
| Deliberate unlock | Only a confirmed destroy job turns it off, with the person's name in the log |
| Free | No cost |

### Other options
| Option | How it works | Why not (now) |
|---|---|---|
| Stack policy | Blocks updates that replace or delete chosen resources inside the stack | Complements termination protection; added with stateful products (data) |
| `DeletionPolicy: Retain` | Keeps a resource when its stack is deleted | Used for data (DynamoDB, S3), not networks |
| IAM deny on `DeleteStack` for prod | A policy denies deletes of `pfp-prod-*` | Would also block the confirmed destroy job; harder to operate |
| AWS Config rule | Alerts when a prod stack has protection off | Good detective control in a multi-account setup |
| Service control policy (AWS Organizations) | Organisation-wide deny | Needs AWS Organizations |

### Common problems
| Problem | Cause | Fix |
|---|---|---|
| `AccessDenied ... UpdateTerminationProtection` | Deploy role missing the action | Step 11 bootstrap update |
| "Stack cannot be deleted while TerminationProtection is enabled" | Expected for prod | Use the destroy job with `CONFIRM_DESTROY` |
| prod not locked after a "no changes" run | `protect_stack` only called after execute | Call it on the "no changes" path too (done) |
| Delete failed after unlock | A resource could not be deleted; the stack is now unlocked | The next prod deploy locks it again; fix the cause and rerun the destroy |

### Interview answer
> "Prod has five layers: manual approval, a required preprod run, the change-set safety check, a typed confirmation to delete, and CloudFormation termination protection. The first four live in the pipeline; termination protection lives in AWS, so it also stops a delete from the console or CLI. The pipeline turns it on after every prod deploy, including no-change runs, and only a destroy job that passed the typed confirmation can turn it off, which is logged with the person's name. It needed one extra permission on the deploy role, which we added through the bootstrap update."

---

## Step 12: Interface VPC endpoints (off by default)

### What
The network product can now create **interface endpoints**: private network interfaces inside the VPC that let workloads in private subnets call AWS services without internet access. They are **off by default** and switched on per environment only while workloads that need them run.

| Added to `products/network/template.yaml` | Detail |
|---|---|
| `EnableInterfaceEndpoints` | `true` / `false`, default `false` |
| `InterfaceEndpointAzCount` | `1` (dev) or `2` (preprod, prod) Availability Zones |
| `InterfaceEndpointSecurityGroup` | Allows only TCP 443 from the VPC CIDR |
| 13 interface endpoints, private DNS on | `ec2`, `ecr.api`, `ecr.dkr`, `eks`, `eks-auth`, `sts`, `logs`, `lambda`, `ssm`, `secretsmanager`, `athena`, `glue`, `bedrock-runtime` |
| SSM output | `/pfp/<env>/network/endpoint-security-group-id` (only when on) |
| Name tags on every endpoint | e.g. `pfp-dev-sts-endpoint`, `pfp-dev-s3-endpoint` |

**One endpoint per AWS service, shared by everything in the VPC:**

```mermaid
flowchart LR
  subgraph vpc["Dev VPC, private subnet: no internet route"]
    EKS["EKS node<br/>portal pod inside"]
    LAM["Scoring Lambda<br/>with MSK trigger"]
    E1["Node: start and pull<br/>ec2, ecr.api, ecr.dkr, eks"]
    E2["Portal: data and AI<br/>eks-auth, athena, glue, bedrock-runtime"]
    E3["Shared by both<br/>sts, logs, ssm, secretsmanager"]
    E4["MSK trigger<br/>lambda"]
    E5["Gateway endpoints, free<br/>S3, DynamoDB"]
  end
  AWS["AWS services<br/>private AWS network"]
  AGENT["Investigation agent<br/>outside the VPC"]
  EKS --> E1
  EKS --> E2
  EKS --> E3
  EKS --> E5
  LAM --> E3
  LAM --> E4
  LAM --> E5
  E1 --> AWS
  E2 --> AWS
  E3 --> AWS
  E4 --> AWS
  E5 --> AWS
  AGENT --> AWS
```

| Endpoint | Who uses it | What breaks without it |
|---|---|---|
| `ec2` | EKS node | Node cannot read its own network details |
| `ecr.api` | EKS node | Cannot log in to ECR |
| `ecr.dkr` | EKS node | Cannot pull images (`ImagePullBackOff`); layers come through the S3 gateway endpoint |
| `eks` | EKS node | Node cannot register with the cluster |
| `eks-auth` | Portal pod (EKS Pod Identity) | Pod gets no AWS credentials |
| `sts` | EKS nodes, MSK trigger | No temporary credentials |
| `logs` | Pods and Lambdas | Logs never reach CloudWatch |
| `lambda` | MSK trigger (runs in the VPC) | Kafka records never reach the scoring Lambda |
| `ssm` | Lambdas and pods | Cannot read `/pfp/<env>/...` settings |
| `secretsmanager` | Lambdas and pods | Cannot read secrets |
| `athena` | Portal | Dashboards and Ask AI queries fail |
| `glue` | Portal, through Athena | Athena cannot find table definitions |
| `bedrock-runtime` | Portal (Ask AI, briefings) | AI features time out |

Rules: one endpoint per service (ECR needs two); one endpoint serves every workload in the VPC; one copy per Availability Zone you choose; nothing outside the VPC needs one (the Investigation Agent).

### Why
| Reason | Detail |
|---|---|
| Private subnets have no internet (Step 10) | Without endpoints, EKS nodes cannot start and the MSK trigger cannot call Lambda |
| Pay only while used | About $0.01 per endpoint per AZ per hour: ~$0.13/hour in dev (13 × 1 AZ), ~$0.26/hour in preprod and prod (13 × 2) |
| Same code everywhere | Private DNS makes the normal service names resolve to the endpoints |
| Availability in production | Two AZs in preprod and prod, so one zone failing does not cut access |

### How
**1. Merge with endpoints off.** All three parameter files set `EnableInterfaceEndpoints: false`. The dev deploy showed an empty plan: two new parameters, no resources, $0.

**2. Live test in dev (2026-11-29).** A one-line MR set dev to `true`:

| Check | Result |
|---|---|
| Plan | 15 × Add (13 endpoints, security group, SSM parameter), nothing removed |
| Endpoints | All 13 `available`, private DNS on, 1 subnet (`pfp-dev-private-a`, us-east-1a) |
| Security group | Only TCP 443 from `10.10.0.0/16` |
| Permissions from Step 11 | Confirmed, including `route53:AssociateVPCWithHostedZone` for private DNS |

**3. Switch off.** A one-line MR set dev back to `false`. The plan was 15 × Remove, so the safety check stopped the pipeline as designed; a new pipeline with `ALLOW_DESTRUCTIVE_CHANGES=true` removed them. CloudTrail shows the deletes made by CloudFormation. The test cost about $0.04.

```powershell
# Read-only checks used
aws ec2 describe-vpc-endpoints --region us-east-1 --query "VpcEndpoints[].[Tags[?Key=='Name']|[0].Value,VpcEndpointType,State,PrivateDnsEnabled]" --output table
aws ec2 describe-vpc-endpoint-services --region us-east-1 --service-names com.amazonaws.us-east-1.sts
```

**4. Drift found and fixed: gateway endpoints deleted in the console.** During the test the S3 and DynamoDB **gateway** endpoints were missing. CloudTrail showed two `DeleteVpcEndpoints` calls from the AWS console under a person's IAM user, a few minutes before the test. CloudFormation still listed both as `CREATE_COMPLETE`, so it would never recreate them, and **its drift detection reported the stack as in sync**. Fixed through the pipeline:

| MR | Change | Pipeline |
|---|---|---|
| 1 | Remove the two gateway endpoints from the template | 2 × Remove, stopped by the safety check, approved with `ALLOW_DESTRUCTIVE_CHANGES=true`; CloudFormation found them already gone and dropped them |
| 2 | Add them back, plus Name tags on all 15 endpoints | 2 × Add, applied automatically |

Result: `pfp-dev-s3-endpoint` and `pfp-dev-dynamodb-endpoint` available on both private route tables; stack back to 22 resources.

### Advantages
| Advantage | Detail |
|---|---|
| Ready for EKS and MSK | Every endpoint they need exists in the template and is proven to deploy |
| $0 when idle | One parameter switches them on or off |
| Least exposure | HTTPS only, from inside the VPC only |
| Readable | Name tags in the console |
| Every switch recorded | On and off are merge requests; removals carry a named approval |

### Other options
| Option | Why not (now) |
|---|---|
| Separate switches per group (EKS, MSK, portal) | Cheaper when only one part runs; split later when MSK and EKS exist |
| Always on | About $95/month in dev for nothing |
| `Fn::ForEach` loop over a list of services | Shorter template, but needs the `AWS::LanguageExtensions` transform, `CAPABILITY_AUTO_EXPAND` and extra pipeline permissions |
| Shared endpoints in a central hub VPC | The multi-account answer (Transit Gateway or Route 53 resolver sharing); one VPC here |
| NAT gateway | Removed on purpose in Step 10 |

### Common problems
| Problem | Cause | Fix |
|---|---|---|
| Switching off stops the pipeline | Removing endpoints is a Remove in the plan | Expected: rerun with `ALLOW_DESTRUCTIVE_CHANGES=true` after reading the list |
| Endpoint created but calls time out | Private DNS off, or the security group does not allow 443 | Private DNS is on in the template; the group allows 443 from the VPC |
| `AccessDenied` creating the security group or private DNS | Execution role missing permissions | Added in Step 11 |
| Service name not found | Not every service has an endpoint in every AZ | Check with `describe-vpc-endpoint-services` first (all 13 are in 6 AZs in us-east-1) |
| Resource deleted in the console, stack still lists it | Drift: CloudFormation does not watch resources between deployments | Remove it from the template (approved), then add it back; never edit `pfp-*` resources by hand |
| Drift detection says "in sync" although a resource is gone | Drift detection does not report every resource type or deletion | Check CloudTrail for `Delete*` calls not made by CloudFormation |

### Interview answer
> "Private subnets have no internet, so workloads reach AWS through VPC endpoints: free gateway endpoints for S3 and DynamoDB, and thirteen interface endpoints for the rest, such as ECR, EKS, STS and Bedrock. One endpoint per service is shared by everything in the VPC. They cost about a cent an hour each per zone, so they're a parameter that's off by default and switched on per environment, one zone in dev and two in production. We tested them live: all thirteen came up with private DNS, which also proved the permissions, then we switched them off, and the pipeline's safety check made us approve the removal explicitly. During the test we found someone had deleted the gateway endpoints in the console; CloudFormation's drift check missed it, CloudTrail showed it, and we fixed it through two merge requests instead of clicking it back."

---

## Step 12b: Shared CI templates (one set of rules for every repository)

### What
The deploy and destroy logic moved out of `.gitlab-ci.yml` into **`ci/cloudformation.yml`**, a set of shared GitLab CI templates that every repository uses. A product in any repository is now **six one-line jobs**.

| Template | Purpose |
|---|---|
| `.cfn-deploy`, `.cfn-destroy`, `.manual-approval` | The existing logic, moved unchanged: plan, safety switch, apply, prod lock; confirmation, unlock, delete; approval gate |
| `.product` | **Naming convention in one place**: stack, template, parameter file, resource group and GitLab environment from `PRODUCT`, `TARGET_ENV` and `INFRA_ROOT` |
| `.deploy-dev`, `.deploy-preprod`, `.deploy-prod` | Environment rules: dev automatic; preprod and prod manual approval; prod termination protection |
| `.destroy-dev`, `.destroy-preprod`, `.destroy-prod` | dev and prod need `CONFIRM_DESTROY`; preprod one click |

```mermaid
flowchart TB
  BASE[".cfn-deploy / .cfn-destroy<br/>plan, safety check, apply, delete"] --> PROD[".product<br/>names from PRODUCT + TARGET_ENV + INFRA_ROOT"]
  PROD --> DEV["dev rules<br/>automatic; confirm to delete"]
  PROD --> PRE["preprod rules<br/>approval; one-click delete"]
  PROD --> PRD["prod rules<br/>approval, lock, confirm"]
  DEV --> JOBS["Each product: six one-line jobs<br/>network, fraud-base, fraud-data, ..."]
  PRE --> JOBS
  PRD --> JOBS
```

### Why
| Reason | Detail |
|---|---|
| Model B needs it | Each application repository deploys its own stacks; without shared templates the deploy logic would be copied into every repository and drift apart |
| Less to type, fewer mistakes | The network section went from 70 lines to 6; names are derived, so a typo like `pfp-dev-netwrok` is impossible |
| One place per rule | "preprod also needs confirmation" would be one line in `.destroy-preprod`, not an edit in every product |
| Same guardrails for every team | Every repository gets the same change-set plan, safety switch, approvals and prod lock |
| Versioned | Application repositories pin the tag `ci-v1` and upgrade when ready |

### How
**1. One file holds the templates**, included locally here and by project from application repositories:

```yaml
# cloudformation-infra/.gitlab-ci.yml
include:
  - template: Jobs/Secret-Detection.gitlab-ci.yml
  - local: ci/cloudformation.yml

variables:
  INFRA_ROOT: "."

deploy:network:dev: {extends: .deploy-dev, variables: {PRODUCT: network}}
deploy:network:preprod: {extends: .deploy-preprod, variables: {PRODUCT: network}, needs: ["deploy:network:dev"]}
deploy:network:prod: {extends: .deploy-prod, variables: {PRODUCT: network}, needs: ["deploy:network:preprod"]}
destroy:network:dev: {extends: .destroy-dev, variables: {PRODUCT: network}}
destroy:network:preprod: {extends: .destroy-preprod, variables: {PRODUCT: network}}
destroy:network:prod: {extends: .destroy-prod, variables: {PRODUCT: network}}
```

```yaml
# an application repository (later)
include:
  - project: cloud-engineering-lab1/cloudformation-infra
    ref: ci-v1
    file: ci/cloudformation.yml
variables:
  INFRA_ROOT: infra
```

**2. The naming convention** (`.product`):

```yaml
.product:
  variables:
    STACK_PREFIX: pfp
    STACK_NAME: $STACK_PREFIX-$TARGET_ENV-$PRODUCT
    TEMPLATE_FILE: $INFRA_ROOT/products/$PRODUCT/template.yaml
    PARAMETER_FILE: $INFRA_ROOT/environments/$TARGET_ENV/$PRODUCT.json
  resource_group: $STACK_PREFIX-$TARGET_ENV-$PRODUCT
  environment:
    name: $TARGET_ENV/$PRODUCT
```

`INFRA_ROOT` is set by the including pipeline as a **global** variable, not in the template: job-level variables override global ones, so a default inside the template would hide the application repository's `infra`.

**3. Proof before merging.** Both pipelines were resolved the way GitLab merges `extends` (hashes merged, everything else replaced) and the six network jobs compared field by field:

| Compared | Result |
|---|---|
| Stack names, resource groups, rules, approvals, `needs` | Identical |
| `before_script` and `script` of deploy and destroy | Identical, byte for byte |
| `TERMINATION_PROTECTION`, `REQUIRE_CONFIRMATION`, `GIT_STRATEGY` | Identical |
| GitLab environment | `dev` → `dev/network` (intended); `on_stop` removed, but GitLab still shows Stop buttons (see Common problems) |

**4. Proof after merging.** The merge pipeline ran `deploy:network:dev` from the new templates: CloudTrail shows `CreateChangeSet` from that pipeline's role session, the stack was not updated ("No changes"), and the change set was cleaned up. GitLab accepted the variables in `resource_group` and the environment name.

**5. Release.** Tag `ci-v1` on `main` (Code → Tags). Application repositories pin it; `cloudformation-infra` itself uses its own branch (`include: local`), so template changes are tested here first.

### Advantages
| Advantage | Detail |
|---|---|
| Reusable across repositories | One file, three repositories, the same rules |
| Short, readable pipelines | 344 → 102 lines here; six lines per product anywhere |
| Safe upgrades | Versioned with tags; teams upgrade when ready |
| Consistent naming | Stacks, files, locks and environments can never disagree |
| Per-product environment history | GitLab shows `dev/network`, `dev/fraud-base`, ... as folders |

### Other options
| Option | Why not (now) |
|---|---|
| Separate `pipeline-templates` repository | Common in large companies; the platform repository already owns these rules, so one repository is simpler here. Can move later |
| GitLab CI/CD Components (catalog, typed `inputs`, semantic versions) | GitLab's newest approach; a good next step once the templates are stable |
| `parallel: matrix` for environments | Fewer lines, but `needs` between matrix jobs is awkward and harder to read |
| Generated child pipelines | Zero lines per product, but hard to read and debug |
| Copy the logic into each repository | Copies drift apart; fixes must be made three times |

### Common problems
| Problem | Cause | Fix |
|---|---|---|
| `TEMPLATE_FILE` points to `/products/...` | `INFRA_ROOT` not set by the including pipeline | Add `INFRA_ROOT` to its global `variables` |
| Application repository uses the wrong `infra` path | A default `INFRA_ROOT` in the template would override it | Keep `INFRA_ROOT` out of the template (done) |
| `yamllint` error on `deploy:network:dev:  {` | yamllint allows one space after a colon | Do not align the one-line jobs with extra spaces |
| Stop buttons still appear next to `dev/network`, `preprod/network` | GitLab links the destroy job (`environment: action: stop`) to the environment by name, even without `on_stop` | Nothing to fix: Stop runs the destroy job with the same guards (dev and prod refuse without `CONFIRM_DESTROY`; preprod is one click by design) |
| A template change breaks an application pipeline | The repository tracks `main` instead of a tag | Pin `ref: ci-v1`; release changes as `ci-v2` |
| Include from another project fails | The pipeline user cannot read `cloudformation-infra` | Same GitLab group and at least Reporter access |

### Interview answer
> "Once each team owned its own infrastructure, we didn't want the deploy logic copied into every repository. The platform repository publishes shared GitLab CI templates: the change-set deploy with its safety check, the destroy job with confirmation and prod lock, a naming convention, and one template per environment with its rules. A product in any repository is six one-line jobs, and every name is derived from the product and environment, so they can't disagree. Application repositories pin a tagged version and upgrade when ready. Before merging we resolved both pipelines and compared the jobs field by field, and after merging the first deploy was a no-change run proven in CloudTrail."

## Step 13: Pipeline roles for application teams and the permissions boundary

### What
Each application team gets its own way into AWS, inside guardrails. Three parts, all applied by an administrator from a workstation with reviewed change sets:

| Part | Where | Creates |
|---|---|---|
| 13a | `bootstrap/gitlab-oidc.yaml` (stack `pfp-bootstrap-gitlab-oidc`) | **Permissions boundary** `pfp-workload-boundary`: the maximum any role created by an application team can do; ARN in SSM `/pfp/shared/bootstrap/permissions-boundary-arn` |
| 13b | `bootstrap/app-pipeline-roles.yaml`, **reusable**, deployed once per application (stack `pfp-bootstrap-fraud`) | A **deploy role** for the application's pipeline and a **CloudFormation execution role** that may build only that application's resources |
| 13c | GitLab, `payment-fraud-platform` → Settings → CI/CD | Protected variables `AWS_ROLE_ARN`, `CFN_EXECUTION_ROLE_ARN`, `AWS_DEFAULT_REGION`; pipeline variables for Maintainers |

```mermaid
flowchart TB
  OIDC["GitLab OIDC provider<br/>one per account"]
  OIDC --> IP["infra pipeline"] --> ID["infra deploy role"] --> IE["infra execution role"] --> NET["network"]
  OIDC --> FP["fraud pipeline<br/>payment-fraud-platform, main"] --> FD["fraud deploy role<br/>pfp-*-fraud-* stacks only"] --> FE["fraud execution role"] --> FR["fraud resources<br/>+ workload roles"]
  B["Permissions boundary<br/>pfp-workload-boundary"] -. "caps every role created" .-> FR

  classDef existing fill:#f1efe8,stroke:#5f5e5a,color:#2c2c2a
  classDef fraud fill:#eeedfe,stroke:#534ab7,color:#26215c
  classDef guard fill:#d5ecea,stroke:#0d7a73,color:#16232a
  class OIDC,IP,ID,IE,NET existing
  class FP,FD,FE,FR fraud
  class B guard
```

### Why
| Reason | Detail |
|---|---|
| Model B cannot start without it | The fraud repository had no way into AWS |
| Self-service with guardrails | Each team changes only its own stacks; every role it creates is capped |
| No privilege escalation | A pipeline can never change its own permissions, and an application can never create a role more powerful than the boundary |
| Reusable | The portal (Step 18) and any future application reuse the same template |

### How

**13a. The permissions boundary.** A role's real permissions are the **overlap** of its own policy and the boundary.

| Allowed (only on `pfp-*` resources where the service supports it) | Always denied |
|---|---|
| Kafka (MSK IAM), DynamoDB, S3, Lambda invoke, Athena, Glue read, Bedrock invoke and guardrails, KMS **use**, SSM and Secrets Manager **read**, SNS publish, logs and metrics, VPC networking for Lambda | `iam:*`, `organizations:*`, `account:*`; stopping or changing CloudTrail; scheduling deletion of, disabling or changing the policy of KMS keys; any change to `pfp-bootstrap-*` stacks |

EKS cluster and node roles need many more EC2 and load balancer actions; they are added in a reviewed version of the boundary when the portal's EKS is built.

**13b. Reusable application roles.** Parameters: `AppName`, `GitLabProjectPath`, `AllowedBranch`, and switches `EnableMsk`, `EnableLambdaData`.

| Role | May |
|---|---|
| `pfp-gitlab-<app>-deploy-role` (OIDC, one repository, one branch) | Plan, apply and delete its own `pfp-<env>-<app>-*` stacks; pass only its own execution role to CloudFormation; push to its own ECR repositories; update its own Lambda functions; read `/pfp/*`. **No IAM** |
| `pfp-cfn-<app>-execution-role` (used by CloudFormation) | Build its own resources (managed policies `exec-base`, `exec-msk`, `exec-lambda-data`); manage only KMS keys and security groups **tagged `App=<app>`**; create IAM roles only named `pfp-<env>-<app>-*` **and only with the boundary** (`iam:PermissionsBoundary` condition); removing a boundary is denied |

Two design details:

| Detail | Why |
|---|---|
| Resources are scoped to `pfp-dev-<app>-*`, `pfp-preprod-<app>-*`, `pfp-prod-<app>-*`, not `pfp-*-<app>-*` | The looser pattern also matches `pfp-gitlab-fraud-deploy-role`: the execution role could have edited its own pipeline role |
| KMS keys and security groups are matched by tag (`App=<app>`) | Their IDs are random, so names cannot scope them; tags can |

**Proof before applying** (read-only):

| Check | Result |
|---|---|
| IAM Access Analyzer `validate-policy` on the boundary and all five application policies | 0 findings (after removing redundant ARNs and switching an ARN condition to `ArnLike`) |
| Policy simulator, a role whose own policy is "allow everything" with the boundary | Only project resources allowed; IAM, key deletion, CloudTrail, bootstrap stacks: explicitly denied |
| Policy simulator, 21 cases on the fraud policies, then 11 on the real roles | All as expected (own vs other stacks, repositories, functions, tables, keys, security groups; roles with and without the boundary; its own pipeline role) |

**Applying** (both from a workstation):

```powershell
# 13a: update the main bootstrap (plan showed 2 x Add)
aws cloudformation create-change-set --stack-name pfp-bootstrap-gitlab-oidc --change-set-name step13a-boundary --change-set-type UPDATE --template-body file://bootstrap/gitlab-oidc.yaml --parameters ParameterKey=ProjectName,UsePreviousValue=true ParameterKey=GitLabProjectPath,UsePreviousValue=true ParameterKey=AllowedBranch,UsePreviousValue=true ParameterKey=GitLabAudience,UsePreviousValue=true --capabilities CAPABILITY_NAMED_IAM --region us-east-1

# 13b: create the fraud team's roles (plan showed 7 x Add)
aws cloudformation create-change-set --stack-name pfp-bootstrap-fraud --change-set-name create --change-set-type CREATE --template-body file://bootstrap/app-pipeline-roles.yaml --parameters ParameterKey=AppName,ParameterValue=fraud ParameterKey=GitLabProjectPath,ParameterValue=cloud-engineering-lab1/payment-fraud-platform ParameterKey=EnableMsk,ParameterValue=true ParameterKey=EnableLambdaData,ParameterValue=true --capabilities CAPABILITY_NAMED_IAM --region us-east-1
```

Each plan was reviewed, executed, and both bootstrap stacks got **termination protection**. See `bootstrap/README.md`.

**13c. GitLab variables** in `payment-fraud-platform`: the two role ARNs (from the stack outputs or SSM `/pfp/shared/bootstrap/fraud/`) and the region, all **protected**; "Minimum role to use pipeline variables" = Maintainer; "Display pipeline variables" off.

### Advantages
| Advantage | Detail |
|---|---|
| Real self-service | The fraud team deploys its own infrastructure without asking the platform team |
| Escalation is impossible by design | No IAM on deploy roles; roles only with the boundary; boundary removal denied; own pipeline roles out of reach |
| Blast radius per team | Names and tags keep each team inside its own resources |
| Reusable | A new application is one more stack from the same template |
| Proven, not assumed | Access Analyzer and the policy simulator, before and after applying |

### Other options
| Option | Why not (now) |
|---|---|
| One shared execution role for every application | Any team could change any other team's resources |
| Give application pipelines IAM permissions without a boundary | A mistaken or malicious template could create an administrator role |
| Service control policies (AWS Organizations) as the guardrail | The organisation-wide answer; needs AWS Organizations and more than one account |
| A separate AWS account per application | The strongest isolation and the bank standard; more cost and setup than this project needs |
| Write each application's roles by hand | Drifts between applications; the reusable template keeps them identical |

### Common problems
| Problem | Cause | Fix |
|---|---|---|
| `AccessDenied` on `iam:CreateRole` from an application stack | The role has no `PermissionsBoundary`, or its name is not `pfp-<env>-<app>-*` | Set `PermissionsBoundary` from SSM `/pfp/shared/bootstrap/permissions-boundary-arn`; follow the naming rule |
| A workload role cannot do something its policy allows | The boundary does not allow it | Expected if the action is outside the boundary; extend the boundary through a reviewed bootstrap change |
| `AccessDenied` managing a KMS key or security group | The resource is not tagged `App=<app>` | Tag keys and security groups with `App` in the template |
| IAM policy simulator CLI rejects `--permissions-boundary-policy-input-list` | The CLI parses a JSON file as a structure | Pass the policy as a string, or use boto3 |
| Access Analyzer `SECURITY_WARNING` on a condition | `StringLike` used with an ARN condition key | Use `ArnLike` |
| Pipeline variables ignored in the new project | "Minimum role to use pipeline variables" defaults to "No one allowed" | Set Maintainer, per project |

### Interview answer
> "App teams deploy their own infrastructure, so each one gets its own pipeline roles from a reusable bootstrap template: a deploy role trusted only for that repository's main branch, and a CloudFormation execution role that can build only resources named for that app, manage only keys and security groups tagged for it, and create IAM roles only if they carry our permissions boundary. The boundary caps every workload role: project resources only, and never IAM, CloudTrail or key deletion. I scoped names per environment so an app can't edit its own pipeline roles, validated every policy with IAM Access Analyzer, and proved the behaviour with the policy simulator, including a role that asks for everything and still gets only project resources."

---

## Step 14: fraud-base, the fraud team's first stack

### What
The first stack an **application team** deploys with its **own** pipeline and roles. It lives in `payment-fraud-platform/infra/` and holds what every later fraud stack builds on:

| Resource | Name (dev) | Why |
|---|---|---|
| KMS key + alias | `alias/pfp-dev-fraud` | Encrypts fraud data (MSK, DynamoDB, S3) with a key the fraud team owns; rotation on; tagged `App=fraud` |
| ECR repository | `pfp-dev-fraud-scoring` | Holds the scoring Lambda's container image; tags can't be overwritten, scan on push, keeps the 20 newest images, only fraud Lambdas may pull |
| Security group | `pfp-dev-fraud-scoring-sg` | The scoring Lambda's identity inside the VPC |
| Security group | `pfp-dev-fraud-msk-sg` | MSK accepts Kafka (port 9098, IAM auth) **only from the scoring security group** |
| IAM role | `pfp-dev-fraud-scoring-role` | The scoring Lambda's permissions, limited to `pfp-dev-fraud-*` resources and capped by the **permissions boundary** |
| 5 SSM parameters | `/pfp/dev/fraud-base/...` | `kms/key-arn`, `ecr/fraud-scoring`, `sg/scoring`, `sg/msk`, `iam/scoring-role-arn` for the next stacks |

```mermaid
flowchart LR
  FP["payment-fraud-platform<br/>pipeline, main"] -->|OIDC| FD["fraud deploy role"] --> FE["fraud execution role"] --> FB
  subgraph FB["pfp-dev-fraud-base"]
    K["KMS key<br/>App=fraud"]
    R["ECR repository<br/>fraud-scoring"]
    SS["scoring SG"] -->|"9098 only"| MS["MSK SG"]
    ROLE["scoring role<br/>+ boundary"]
  end
  FB --> SSM["SSM /pfp/dev/fraud-base/*"] --> NEXT["fraud-streaming, fraud-data<br/>(next steps)"]
  NET["SSM /pfp/dev/network/vpc-id"] --> FB

  classDef fraudc fill:#eeedfe,stroke:#534ab7,color:#26215c
  classDef shared fill:#d5ecea,stroke:#0d7a73,color:#16232a
  classDef later fill:#ffffff,stroke:#8a9aa1,stroke-dasharray:5 4,color:#4a5d66
  class FP,FD,FE,K,R,SS,MS,ROLE,SSM fraudc
  class NET shared
  class NEXT later
```

### Why
| Reason | Detail |
|---|---|
| Proves Model B end to end | An app team deploys its own infrastructure, with its own role, inside the platform's guardrails |
| Foundation first | MSK, DynamoDB and the Lambda all need the key, the security groups and the role; building them once avoids circular dependencies |
| Nothing hard-coded | The VPC ID and boundary ARN are read from SSM; outputs are published to SSM for the next stacks |
| Cheap | About $1 per month (the KMS key); everything else is free |

### How
**Files** (`payment-fraud-platform`):

| File | Content |
|---|---|
| `infra/products/fraud-base/template.yaml` | The resources above; parameters `VpcId` and `PermissionsBoundaryArn` are of type `AWS::SSM::Parameter::Value<String>` |
| `infra/products/fraud-base/metadata.yaml` | Catalog entry: dependencies, SSM outputs, cost |
| `infra/environments/{dev,preprod,prod}/fraud-base.json` | Environment, owner, SSM path of that environment's VPC |
| `.gitlab-ci.yml` | Includes the shared templates (`ci-v2`), `INFRA_ROOT: infra`, six one-line jobs; `validate:cloudformation` lints templates only, with each environment's parameter file |

```yaml
deploy:fraud-base:dev: {extends: .deploy-dev, variables: {PRODUCT: fraud-base, CAPABILITIES: CAPABILITY_NAMED_IAM}}
```

**Checks before merging:** yamllint, cfn-lint with each parameter file (one false positive, W1030, suppressed per resource with a comment), the resolved pipeline jobs, and the **policy simulator on the real fraud roles: all 25 calls this stack makes were allowed**.

**First deploy:** three failures before success, each stopped before anything was created (see Common problems):

| Run | Error | Cause | Fix |
|---|---|---|---|
| 1 | `AssumeRoleWithWebIdentity: Request ARN is invalid` | `AWS_ROLE_ARN` had extra characters (spaces copied from the terminal) | Copy the value with PowerShell `.Trim() \| Set-Clipboard` and paste it into a cleared box |
| 2 | `CreateChangeSet: Cross-account pass role is not allowed` | `CFN_EXECUTION_ROLE_ARN` had a wrong account number | Same: copy the exact value from the `pfp-bootstrap-fraud` outputs |
| 3 | `InsufficientCapabilitiesException: Requires capabilities [CAPABILITY_NAMED_IAM]` | The template creates a role with a fixed name; the shared template never sent the flag | Shared templates got an optional `CAPABILITIES` variable, released as **`ci-v2`**; the fraud jobs set `CAPABILITY_NAMED_IAM` |

**Verified in AWS after the deploy:**

| Check | Result |
|---|---|
| Stack `pfp-dev-fraud-base` | CREATE_COMPLETE, 11 resources |
| Who deployed it (CloudTrail `CreateChangeSet`) | `pfp-gitlab-fraud-deploy-role`, the fraud team's own role |
| Security groups | Both tagged `App=fraud` at creation, so the tag-based permission works |
| MSK security group | Ingress 9098 only from the scoring security group |
| Scoring role | Permissions boundary `pfp-workload-boundary` attached |
| KMS key | Enabled, customer-managed, rotation on |
| ECR repository | Immutable tags, scan on push |
| SSM | All 5 parameters under `/pfp/dev/fraud-base/` |

preprod and prod jobs wait for manual approval and are not run until needed.

### Advantages
| Advantage | Detail |
|---|---|
| Real ownership | The fraud team built its foundation without touching the platform repository's stacks |
| Least privilege in practice | The deploy role could only touch `pfp-*-fraud-*`; the new workload role carries the boundary |
| Network isolation by identity | MSK trusts a security group, not an IP range, so only the scoring Lambda can reach Kafka |
| Ready for the next stacks | Everything they need is in SSM |

### Other options
| Option | Why not |
|---|---|
| Use an AWS-managed key (`aws/kafka`, `aws/dynamodb`) | Free, but the fraud team can't control its policy or audit its use separately |
| Let CloudFormation name the role (`CAPABILITY_IAM` only) | Random names are harder to scope in policies and to read in CloudTrail |
| Put the key, repository and security groups into each later stack | Circular dependencies between MSK and the Lambda; duplicated keys |
| Keep the security groups in the platform's network stack | Only the fraud team uses them, so by the ownership rule they belong to the fraud team |

### Common problems
| Problem | Cause | Fix |
|---|---|---|
| `Request ARN is invalid` on sign-in | The `AWS_ROLE_ARN` value has spaces, quotes or extra text | Copy with `.Trim() \| Set-Clipboard`; clear the box before pasting; check with **Reveal values** |
| `Cross-account pass role is not allowed` | The account number in `CFN_EXECUTION_ROLE_ARN` doesn't match the account the job signed in to | Compare it with the "Logged in to AWS as" line; paste the exact value from the stack outputs |
| `InsufficientCapabilitiesException` | The template creates IAM resources and the job didn't acknowledge it | Set `CAPABILITIES` on the deploy jobs (`ci-v2` or later). The policy simulator can't catch this: it's a flag, not a permission |
| A fix doesn't take effect after **Retry** | Retry reruns the **old** commit and pipeline configuration | Merge the fix and use the **new** pipeline on `main`. Retry is fine only when just a CI/CD variable changed |
| The MR pipeline fails with "reference not found" | The repository pins a tag (`ci-v2`) that hasn't been pushed yet | Merge the template change, push the tag, then push the application's change |
| Copying a second command replaces the clipboard | The terminal's copy uses the same clipboard | Run one command that copies and prints the value, then paste straight away |

### Interview answer
> "Our first application stack was the fraud team's foundation: a customer-managed KMS key, an ECR repository with immutable tags and scan on push, two security groups where MSK only accepts Kafka traffic from the scoring Lambda's security group, and the scoring role capped by our permissions boundary. It was deployed by the fraud repository's own OIDC role, which can only touch fraud stacks, and CloudTrail confirms that. The first run failed three times without creating anything: two bad CI variable values, and a missing CAPABILITY_NAMED_IAM acknowledgement. I fixed the last one in the shared pipeline templates as a new version, ci-v2, so other teams can opt in without anything changing for them."

---

## Step 15: fraud-streaming, Kafka on demand

### What
The fraud team's Kafka, **Amazon MSK Serverless**, in its own stack `pfp-<env>-fraud-streaming`. It is **on demand**: merging creates nothing; one click (▶) creates it, one click (■) deletes it.

| Resource | Name (dev) | Detail |
|---|---|---|
| MSK Serverless cluster | `pfp-dev-fraud-stream` | In both private subnets, behind `pfp-dev-fraud-msk-sg` (port 9098 only from the scoring security group); **IAM sign-in only**; TLS always on; encrypted at rest with an AWS-owned key (MSK Serverless offers no customer key) |
| VPC endpoint (created by MSK, not by our template) | tagged `AWSMSKManaged=true` | MSK's private connection into our subnets; created and deleted with the cluster |
| 2 SSM parameters | `/pfp/dev/fraud-streaming/msk/cluster-arn`, `.../cluster-name` | CloudFormation returns no broker addresses; consumers call `aws kafka get-bootstrap-brokers` with the ARN |

```mermaid
flowchart LR
  P["payment-fraud-platform<br/>▶ deploy / ■ destroy (manual)"] --> FE["fraud execution role"]
  FE -->|creates| C["MSK Serverless<br/>pfp-dev-fraud-stream"]
  C -->|"creates with the caller's permissions"| EP["VPC endpoint<br/>AWSMSKManaged=true"]
  EP --> SUB["private subnets<br/>+ msk security group"]
  FB["SSM fraud-base/sg/msk<br/>SSM network/private-subnet-ids"] --> C
  C --> SSM["SSM fraud-streaming/msk/*"] --> NEXT["scoring Lambda (Step 17)"]
  BUD["budget $20/month<br/>email alerts"] -.->|"catches a forgotten cluster"| C

  classDef fraudc fill:#eeedfe,stroke:#534ab7,color:#26215c
  classDef shared fill:#d5ecea,stroke:#0d7a73,color:#16232a
  classDef later fill:#ffffff,stroke:#8a9aa1,stroke-dasharray:5 4,color:#4a5d66
  class P,FE,C,EP,SSM fraudc
  class SUB,FB,BUD shared
  class NEXT later
```

### Why
| Reason | Detail |
|---|---|
| Kafka is the heart of the design | Payments arrive as a stream; the scoring Lambda reads them from Kafka in Step 17 |
| Serverless, not provisioned | No brokers to size or patch; IAM sign-in instead of passwords or certificates |
| On demand | About $0.75 per hour, about **$550 per month** if left running. Nothing uses it until Step 17, so it exists only while testing |
| Own stack | The expensive, short-lived part is separate from `fraud-base`, so deleting it never touches the key, ECR or roles |

### How
**Files** (`payment-fraud-platform`): `infra/products/fraud-streaming/template.yaml` and `metadata.yaml`, `infra/environments/{dev,preprod,prod}/fraud-streaming.json` (SSM paths for the subnets and the MSK security group), and six jobs in `.gitlab-ci.yml`. The dev deploy uses its own rule so it never runs by itself:

```yaml
.on-demand: &on-demand
  - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
    when: manual
    allow_failure: true
deploy:fraud-streaming:dev: {extends: .deploy-dev, variables: {PRODUCT: fraud-streaming}, rules: *on-demand}
destroy:fraud-streaming:dev: {extends: .destroy-dev, variables: {PRODUCT: fraud-streaming, REQUIRE_CONFIRMATION: "false"}}
```

`allow_failure: true` keeps the pipeline green while the job waits; dev destroy needs no typed confirmation because the stack holds no data.

**Checks before merging:** yamllint, cfn-lint (two false positives, E2900 and W1030, caused by SSM parameter paths, suppressed with comments), the resolved jobs, and the policy simulator. The simulator showed every call allowed **except `ec2:CreateVpcEndpoint`**. AWS documentation doesn't say whether MSK Serverless needs it from the caller, so we let the first dev deploy answer it: if denied, the stack rolls back and costs nothing.

**What happened:**

| Time (UTC) | Event | Result |
|---|---|---|
| 14:15 | ▶ deploy, plan 3 × Add | Cluster started, then `NotStabilized`; stack `ROLLBACK_COMPLETE`. The job log only showed the rollback |
| — | Stack events, then CloudTrail | `ec2:CreateVpcEndpoint` **denied** for `pfp-cfn-fraud-execution-role`, `invokedBy` CloudFormation; the request carried the tag `AWSMSKManaged=true` |
| 14:20 | Bootstrap update (admin, reviewed change set: 1 × Modify, no replacement) | Narrow permission added (below); Access Analyzer 0 findings, simulator 8 of 8 as expected |
| — | ■ destroy, then ↻ deploy | Failed stack removed; new deploy started |
| 14:41 | CREATE_COMPLETE | Cluster ACTIVE, IAM on 9098, MSK endpoint in both subnets with the MSK security group, 2 SSM parameters |
| 15:00 | ■ destroy | Cluster, endpoint and SSM parameters gone. **Cost of the test: about $0.25** |

**The permission** (`bootstrap/app-pipeline-roles.yaml`, policy `pfp-<app>-exec-msk`):

| May | Condition | So it can't |
|---|---|---|
| `ec2:CreateVpcEndpoint` on the endpoint | `aws:RequestTag/AWSMSKManaged = true` | Create any other endpoint |
| `ec2:CreateVpcEndpoint` with security groups | Security group tagged `App=<app>` | Attach to another team's security groups |
| `ec2:CreateTags` on endpoints | `ec2:CreateAction = CreateVpcEndpoint` | Retag existing endpoints |
| `ec2:DeleteVpcEndpoints` | `aws:ResourceTag/AWSMSKManaged = true` | Delete the network's S3 and DynamoDB endpoints |

**Budget guardrail** (same day): `bootstrap/account-budget.yaml`, stack `pfp-bootstrap-budget`, a **$20 per month** account budget emailing at 50% and 100% actual and 100% forecast. The alert email is a `NoEcho` parameter, never in the repository. A forgotten cluster passes $10 in about 13 hours.

### Advantages
| Advantage | Detail |
|---|---|
| Pay only while testing | Two clicks per session; a test costs cents |
| A record of every create and delete | Each is a pipeline job with a log and a CloudTrail entry |
| Least privilege found by evidence | The missing permission came from CloudTrail, not guessing, and was scoped by the tag MSK itself sets |
| Safety net | The budget alert catches what a person forgets |

### Other options
| Option | Why not (here) |
|---|---|
| MSK provisioned | Customer KMS key and more settings, but at least about $150 per month for two small brokers, always on |
| Amazon Kinesis Data Streams | Cheaper on demand, but the design and the interview story are Kafka; Kinesis is the usual alternative to mention |
| Self-run Kafka on EC2 or EKS | Full control; patching, storage and ZooKeeper/KRaft are ours to run |
| Give the execution role `ec2:CreateVpcEndpoint` on `*` | Simple, but it could create endpoints anywhere and delete the network's endpoints |
| Nightly scheduled destroy | Good later (a scheduled pipeline); for now the budget alert and the habit of ■ after each session |

### Common problems
| Problem | Cause | Fix |
|---|---|---|
| `NotStabilized`, `ROLLBACK_COMPLETE`, no reason in the job log | The real error is in a call MSK made with the caller's permissions | `describe-stack-events` for the failed resource, then CloudTrail `errorCode` around that time. (The shared job will print stack events on failure: planned `ci-v3`) |
| `ec2:CreateVpcEndpoint` denied | MSK Serverless creates its endpoint with the execution role's permissions | Allow it only with `aws:RequestTag/AWSMSKManaged=true` (above) |
| A stack in `ROLLBACK_COMPLETE` can't be deployed again | A failed first create can only be deleted | ■ destroy first, then deploy |
| The destroy job has no ▶ button | Destroy jobs are the environment's **stop** action, shown as ■ | Click ■; it runs the job |
| No broker address in the stack outputs | CloudFormation doesn't return it for MSK | Store the ARN in SSM; read brokers with `aws kafka get-bootstrap-brokers` |
| No customer KMS key option | MSK Serverless always uses an AWS-owned key | Accept it, or use MSK provisioned |
| A forgotten cluster | It costs about $18 per day | ■ destroy at the end of every session; the budget emails at $10 |

### Interview answer
> "Kafka was MSK Serverless with IAM authentication, in its own stack that the pipeline creates and deletes on demand, because it costs about $550 a month if left on and nothing used it yet. The first deploy rolled back with only 'did not stabilize'. Stack events and CloudTrail showed the real cause: MSK Serverless creates a VPC endpoint in our subnets using the caller's permissions, and our execution role couldn't. Instead of allowing endpoints everywhere, I allowed only endpoints carrying the tag MSK sets, `AWSMSKManaged=true`, attached to the fraud team's security groups, and deletes only of MSK-managed endpoints, so the network's endpoints stay out of reach. I validated it with Access Analyzer and the policy simulator, applied it as a reviewed bootstrap change set, and the next deploy worked. A $20 account budget with email alerts is the safety net for a forgotten cluster."

---

## Step 16: Backend code, the fraud rules and the scoring image

### What
The first **application code**, in `payment-fraud-platform`, and the pipeline that turns it into a container image in ECR. No AWS resources are created; the Lambda that runs the image comes in Step 17.

| Part | Files | What it does |
|---|---|---|
| Records | `src/pfp/models.py` | `Payment` and `Decision` (pydantic), exactly as in `docs/DATA-CONTRACT.md`; bad data is rejected |
| Fraud rules | `src/pfp/rules.py` | Velocity, amount spike, geo mismatch, new device, high-risk merchant. Each rule adds a weight and a reason; the sum is the risk score: APPROVE < 0.40 ≤ REVIEW < 0.80 ≤ BLOCK |
| Card profiles | `src/pfp/profiles.py` | What is normal for each card (average amount, known devices, last country, recent times); in memory until DynamoDB in Step 17 |
| Simulator | `src/pfp/simulator.py` | Synthetic payments from 100 cards with three injected fraud patterns: spike, impossible travel, card-testing burst |
| Lambda handler | `services/scoring/handler.py` | Decodes an MSK batch, scores each payment, rejects a broken record without failing the batch |
| Tests | `tests/` (27) | Every rule fires and doesn't fire, thresholds, the data contract, a real-shaped MSK event, detection rates on 5,000 payments |
| Image | `services/scoring/Dockerfile`, `.dockerignore` | AWS Lambda Python 3.12 base image + OS updates + pydantic + our code only |
| Pipeline | `.gitlab-ci.yml` | `lint:python`, `test:unit`, `build:scoring-image` (merge requests), `build:scoring-image:dev` (main, pushes to ECR) |

```mermaid
flowchart LR
  MR["Merge request"] --> L["lint:python<br/>ruff"] --> T["test:unit<br/>27 tests, 97%"] --> B1["build:scoring-image<br/>build + smoke test<br/>no AWS"]
  MAIN["Merge to main"] --> B2["build:scoring-image:dev<br/>OIDC, fraud deploy role"]
  B2 --> ECR[("ECR pfp-dev-fraud-scoring<br/>tag = commit SHA<br/>scan on push")]
  ECR --> NEXT["scoring Lambda<br/>(Step 17)"]

  classDef fraudc fill:#eeedfe,stroke:#534ab7,color:#26215c
  classDef later fill:#ffffff,stroke:#8a9aa1,stroke-dasharray:5 4,color:#4a5d66
  class L,T,B1,B2,ECR fraudc
  class NEXT later
```

### Why
| Reason | Detail |
|---|---|
| Rules first, model later | Rules are explainable ("US to RO in 16 minutes"), need no training data, and prove the whole pipeline. Decisions already carry `model_version` and `model_score` (null), so adding XGBoost changes no reader |
| Code tested before infrastructure | The rules, the contract and the Lambda's event handling are proven on a laptop and in CI, for free, before any AWS cost |
| One image per commit | Immutable tags and the commit SHA mean any running Lambda can be traced to exact code |
| Fail before pushing | The smoke test runs the real image; a broken image never reaches ECR |

### How
**16a: code and tests** (`feature/PFP-019-scoring-code`). ruff and pytest run locally and in CI; the existing `lint:python` and `test:unit` jobs switched on by themselves when the first `.py` files arrived. `requirements-dev.txt` holds only what the tests import, so the CI job stays fast.

**A design issue the tests caught.** The first version flagged only **63%** of injected fraud (target 90%). In a card-testing burst, the first payment was flagged REVIEW, but the card's profile then **learned the fraudster's device**, so the rest of the burst looked normal. Fix: **only approved payments update a profile**; REVIEW and BLOCK are unconfirmed or fraud. Result on 5,000 simulated payments:

| Traffic | Payments | Flagged |
|---|---|---|
| Normal | 4,416 | 0 (0%) |
| Spike | 66 | 66 (100%) |
| Impossible travel | 84 | 84 (100%) |
| Card-testing burst | 434 | 434 (100%) |

This shows the rules match the simulator's patterns, not real-world accuracy; that is the job of the ML model after the MVP.

**16b: the image** (`feature/PFP-021-scoring-image`).

| Detail | Choice |
|---|---|
| Base | `public.ecr.aws/lambda/python:3.12` (runtime and boto3 included) |
| Contents | `.dockerignore` is an allow-list: only `src/pfp`, the handler and its requirements can enter the image |
| Smoke test | The base image's runtime emulator answers Lambda calls inside the container; the job sends `sample-event.json` (3 payments, 1 broken record) and requires 3 decisions and 1 rejection. A unit test runs the same file |
| Push | `main` only, OIDC, repository URI from SSM; skips if the commit's image exists |
| Permissions | No change: the fraud deploy role could already push to `pfp-<env>-fraud-*`. Policy simulator: 12 of 12 as expected (own repository allowed; another team's repository, image deletion and repository deletion denied) |

**16c: OS updates** (`fix/PFP-022-image-os-updates`). The first image's scan found **55 vulnerabilities** (0 critical, 24 high, 23 medium, 7 low, 1 unrated), **all in Amazon Linux 2023 packages of the base image** (krb5, glibc, OpenSSL, sqlite, rpm), none in our code. Amazon Linux 2023 locks updates to the image's release, so the Dockerfile now runs `dnf upgrade -y --releasever=latest`. **The next image scanned with 0 findings** (211 MB instead of 196 MB).

**Verified:** both images in ECR, tagged with their merge commits, pushed by `pfp-gitlab-fraud-deploy-role` (CloudTrail `PutImage`), scan on push complete.

### Advantages
| Advantage | Detail |
|---|---|
| Explainable decisions | Every rule records why it fired, for analysts and auditors |
| Cheap confidence | 27 tests and a smoke test run on every merge request at no AWS cost |
| Traceable releases | Image tag = commit SHA, tags immutable, pushed only from `main` by the team's own role |
| Secure by default | Allow-list build context, OS patches at build time, scan on push |

### Other options
| Option | Why not (here) |
|---|---|
| Start with the ML model | Needs labelled training data and model hosting decisions; rules prove the pipeline first |
| Lambda zip package instead of an image | Smaller, but the ML model (XGBoost) later pushes the size past zip limits; images also scan in ECR |
| Tag images `latest` or by version number | `latest` hides what's running; the repository's immutable tags force a unique tag, and the SHA is free and exact |
| Kaniko or BuildKit without Docker-in-Docker | No privileged runner needed; Docker-in-Docker is simpler on GitLab's shared runners |
| arm64 (Graviton) image | About 20% cheaper Lambda; needs a cross-platform build. A later option |
| Amazon Inspector enhanced scanning | Also scans Python libraries; paid per image. Planned with the security gate |

### Common problems
| Problem | Cause | Fix |
|---|---|---|
| A rule stops firing after the first flagged payment | The profile learned from a suspicious payment | Update profiles from approved payments only |
| `test:unit` fails in CI but passes locally | The CI job installs only `requirements-dev.txt` | Keep test imports in that file; run the tests in a clean virtual environment |
| Smoke test gets no answer | The emulator isn't ready yet, or wrong host (with Docker-in-Docker the port is on host `docker`, not `localhost`) | Retry for up to 30 seconds; call `http://docker:9000/...` |
| Push fails with "tag already exists" | Immutable tags and a rerun for the same commit | Check `describe-images` first and skip |
| Scan shows many high findings in a fresh image | The base image lags behind OS security fixes | `dnf upgrade -y --releasever=latest` in the Dockerfile |
| The image isn't visible in the Lambda console | Images live in ECR; a Lambda function is created separately | Look in ECR → Repositories; the function comes in Step 17 |
| A Dockerfile line typed into PowerShell fails | Dockerfile instructions aren't shell commands | They run inside the image build; only run the commands given as steps |

### Interview answer
> "I wrote the fraud engine as explainable rules first: velocity, amount spike, impossible travel, new device and high-risk merchant, each adding a weight and a reason. Tests caught a real design flaw: profiles learned from flagged payments, so a card-testing burst stopped being detected after the first hit. Learning only from approved payments took detection from 63 to 100 percent on the simulator with zero false alarms, which I'm careful to say proves the pipeline, not real-world accuracy. The Lambda ships as a container image: built and smoke-tested in every merge request, pushed from main only with OIDC, tagged with the commit SHA in an immutable repository. The first scan found 55 OS vulnerabilities in AWS's base image; adding a security upgrade to the build took that to zero."

---

## Step 17: fraud-data and the running system, the first live demo (MVP)

### What
The fraud system running end to end in AWS: payments go into Kafka, a Lambda scores them, the decisions are saved and can be queried with SQL. Built in `payment-fraud-platform` in small merge requests, with two small permission changes here in the bootstrap. Proven on 2026-12-11 with 1,000 payments, then destroyed again.

| Part | Where | What it is |
|---|---|---|
| **17a** `fraud-data` (always on, about $0 idle) | `infra/products/fraud-data/` | DynamoDB `pfp-<env>-fraud-decisions` (key `payment_id`, index by card and time, stream for the agent later) and `pfp-<env>-fraud-profiles` (key `card_id`); S3 data lake; Glue table with partition projection on `dt`; Athena workgroup with a 1 GB per-query limit; fraud KMS key on everything |
| **17b** code | `src/pfp/storage.py`, `profiles.py`, `producer.py`, `src/scripts/live_feed.py` | Save decisions to DynamoDB and S3 (idempotent), card profiles in DynamoDB, the Kafka sender (IAM sign-in), a live feed that follows the scoring Lambda's logs |
| **17c-2** simulator entry point | `services/simulator/simulator_handler.py` | One image, two functions: the same image runs the simulator with another command |
| **17c-1, 17c-3, 17c-4a** permissions | `bootstrap/*.yaml` here, `fraud-base` there | Pipeline may invoke its functions, look up brokers, tag triggers; simulator role and security group (Kafka write-only); scoring role fixes |
| **17c-4b** `fraud-processing` (on demand) | `infra/products/fraud-processing/` | Scoring Lambda + its Kafka trigger (provisioned mode, 1 poller), simulator Lambda, log groups, decision counts, dashboard `pfp-<env>-fraud-live` |
| **17d** the demo | pipeline buttons | ▶ deploy Kafka, ▶ deploy processing, ▶ send payments, ■ destroy both |

```mermaid
flowchart LR
  BTN["▶ send-payments:dev<br/>(GitLab, deploy role)"] -->|invoke| SIM["simulator Lambda<br/>Kafka write-only"]
  SIM -->|"IAM sign-in, 9098"| K[("MSK Serverless<br/>topic payments.raw")]
  K --> T["Kafka trigger<br/>1 poller, batches of 100"]
  T --> SC["scoring Lambda<br/>rules + profiles"]
  SC --> DDB[("DynamoDB<br/>decisions, profiles")]
  SC --> S3[("S3 data lake<br/>dt=YYYY-MM-DD")]
  S3 --> ATH["Athena SQL"]
  SC -.logs.-> CW["CloudWatch<br/>live feed, dashboard"]

  classDef ondemand fill:#fff4e5,stroke:#b26b00,color:#4a2c00
  classDef always fill:#eeedfe,stroke:#534ab7,color:#26215c
  class SIM,K,T,SC,CW ondemand
  class DDB,S3,ATH always
```

### Why
| Decision | Reason |
|---|---|
| **DynamoDB, not Aurora**, for decisions and profiles | Every read and write is by one key (`payment_id`, `card_id`): a key-value pattern. On-demand DynamoDB costs nothing when idle, needs no VPC connection management from Lambda, and scales per request. Aurora would add a database cluster (and its hourly cost), connection pooling for Lambda (RDS Proxy) and schema migrations, for no query we need. SQL analysis is done in Athena on S3 instead |
| **S3 + Athena** for history | Cheap storage for every decision, SQL without a database server, partitioned by day so queries read only what they need |
| **Two on-demand stacks** (Kafka, processing) and two always-on stacks (base, data) | What costs money by the hour exists only during a session; the data survives |
| **Provisioned mode** for the trigger | The default (on-demand) poller needs Lambda and STS interface endpoints from private subnets without NAT (about $0.04 per hour each, per subnet). One provisioned poller works without them, at about $0.19 per hour |
| **A separate simulator role** | The sender may only write to one topic; it can't read Kafka, the tables or S3. The scoring role can't write to Kafka |
| **The pipeline passes the session values** | MSK Serverless gives CloudFormation no broker addresses, and the image changes per commit; the deploy job looks both up, prints them, and adds them to a copy of the parameter file |

### How
**17a** deployed `fraud-data` automatically after `fraud-base`. **17b** added the storage code with fake AWS in tests (moto), so saving was proven before any table existed. Writes are idempotent: a decision's key is its `payment_id`, and an S3 file's name is a hash of the batch's Kafka positions, so a retried batch overwrites instead of duplicating.

**17c, permissions, checked before they were needed.** Every role was checked with the IAM policy simulator against the calls the code really makes, including the permissions boundary. That found four problems before deployment and one only a live call could show:

| Problem | Found by | Fix |
|---|---|---|
| `kafka:GetBootstrapBrokers` scoped to the cluster never works | A live call (13 of 14 checks passed) | The action has **no resource type** in IAM; it must be on `"*"` (read-only; addresses give no access with IAM sign-in). Fixed in the deploy role, the boundary and the scoring role |
| The boundary lacked `kafka-cluster:WriteDataIdempotently` | Simulator with the boundary | Added (17c-3a). Without it, the producer's safe retries would be denied |
| The scoring role couldn't `dynamodb:BatchWriteItem` | Comparing the role with the code's calls | Added; the first real batch would have failed |
| `deploy:fraud-base:dev` rolled back: "Invalid rule description" | The deploy itself | An apostrophe in a security group rule description; EC2 allows only a few characters there and no linter checks it. Reworded, plus a test over every template |
| The execution role couldn't tag the Kafka trigger | Simulator, before the first deploy | CloudFormation tags every trigger it creates; added tag permissions on event source mappings (17c-4a) |

Network: the simulator's security group has **one outbound rule**, Kafka on 9098; the MSK security group accepts 9098 from the scoring Lambda, the simulator, and **itself** (the trigger's pollers connect with the cluster's own security group).

**17d, the demo** (dev, 2026-12-11, about 50 minutes, about $1):

| Check | Result |
|---|---|
| Sent | 1,000 payments in 66.6 s (15 per second), run `r…` with 78 injected fraud payments (65 burst, 9 spike, 4 travel) |
| Decided | **922 APPROVE, 43 REVIEW, 35 BLOCK**, exactly the local rehearsal; 0 errors |
| Saved | 1,000 decisions and 100 card profiles in DynamoDB; 312 files (545 KB) in S3 |
| Queried | Athena: the same counts, average risk 0.01 / 0.42 / 0.88 |
| Destroyed | Both on-demand stacks deleted; verified 0 clusters, Lambdas, triggers, network interfaces; decisions kept |

**A lesson from the numbers: small files.** 1,000 payments made 312 S3 files, because each small batch writes one file per day it covers. At scale, many small files make Athena slow and costly. Fixes for later: a longer batching window (fewer, bigger batches) or a daily compaction job (for example Glue or an Athena `INSERT INTO` into a Parquet table).

### Advantages
| Advantage | Detail |
|---|---|
| Cheap to keep, cheap to show | About $1 per month idle; about $1 per hour during a demo; zero when destroyed |
| Repeatable | The same code gave the same 922 / 43 / 35 locally and in AWS; every session is buttons in the pipeline |
| Least privilege, proven | Each function has its own role; each role was simulated, including the cases that must be denied |
| Nothing by hand | Every create and delete went through a pipeline job; bootstrap changes through reviewed change sets |

### Other options
| Option | Why not (here) |
|---|---|
| Aurora PostgreSQL (Serverless v2) | Hourly minimum cost, connection management from Lambda, migrations; our access is by key. Good when you need joins and transactions across tables |
| Kinesis Data Streams instead of MSK | Simpler and cheaper for AWS-only consumers; Kafka was chosen to show the industry-standard API and consumer groups |
| On-demand trigger mode | Needs Lambda and STS interface endpoints in a no-NAT VPC; provisioned mode is cheaper for a short demo |
| A NAT gateway | Removed in Step 10; about $33 per month per gateway for traffic the endpoints already handle |
| Keep everything running | MSK Serverless alone is about $550 per month |
| Firehose to S3 | Batches into bigger files automatically; one more service, and the Lambda already has each decision |

### Common problems
| Problem | Cause | Fix |
|---|---|---|
| Access denied for `GetBootstrapBrokers` although the cluster ARN is allowed | The action has no resource type | Allow it on `"*"` |
| A role is allowed in its policy but still denied | The permissions boundary doesn't allow it | Check both; the simulator takes the boundary as input |
| Stack rolls back with "Invalid rule description" | Characters EC2 rejects (an apostrophe) | Plain text; our test checks every template |
| Trigger creation fails on tagging | CloudFormation tags event source mappings | `lambda:TagResource` on `event-source-mapping:*` for the execution role |
| Decisions don't appear right after deploy | MSK Serverless creates no topics; the trigger waits | The deploy job creates the topic with the simulator; the trigger starts from the oldest message, so nothing is lost |
| A redeploy wants to replace the trigger | New Kafka cluster, new ARN | Destroy processing before Kafka; a session starts with both gone |
| Destroying processing takes 10-20 minutes | AWS removes VPC Lambdas' network interfaces slowly | Normal; no cost while waiting |
| Many tiny S3 files | Small batches | Longer batching window or compaction |

### Interview answer
> "The MVP runs a real-time fraud pipeline on AWS: a simulator Lambda sends payments to MSK Serverless, a Kafka trigger feeds a scoring Lambda, and decisions go to DynamoDB and to S3 for Athena. Everything is CloudFormation through GitLab with OIDC; the Kafka and processing stacks exist only during a demo and cost about a dollar an hour. I chose DynamoDB over Aurora because every access is by key, it's free when idle and needs no connection pooling from Lambda; SQL analysis happens in Athena. Before deploying I simulated every role against the calls the code makes, which caught a missing batch-write permission and a tagging permission the trigger needs, and a live test found that GetBootstrapBrokers can't be scoped to a cluster. The demo scored 1,000 payments in about a minute with exactly the results of the local rehearsal, then everything was torn down to zero."

---

## Step 18: the risk analytics portal on EKS

### What
The portal team's Streamlit page runs on Amazon EKS and **reads** the fraud decisions from DynamoDB. The cluster is created on demand, like Kafka. Proven on 2026-12-13 with the 1,000 real decisions from Step 17, then destroyed again.

| Part | Where | What it is |
|---|---|---|
| **18a** roles | `bootstrap/` here | The portal's pipeline roles and its EKS permissions |
| **18b** `portal-base` (always on, about $0) | portal repo, `infra/products/portal-base/` | ECR repository and the pod's read-only role. No KMS key: the portal stores no data |
| **18c** app and image | `app/` | The page, its tests, and an image that runs as a normal user (10001) |
| **18d** `portal-eks` (on demand) | `infra/products/portal-eks/` | EKS 1.37, one private t3.medium node, five add-ons, who may enter: 11 resources |
| **18e** Helm chart | `helm/portal/` | How Kubernetes runs the image; manual job `deploy:portal-app:dev` |
| **Laptop runner** | Docker Desktop | Runs the pipeline jobs without using GitLab's free minutes |

```mermaid
flowchart LR
  DEV["Push or button<br/>in GitLab"] --> RUN["Laptop runner<br/>(Docker)"]
  RUN -->|"OIDC, no keys"| CFN["CloudFormation<br/>cluster, node, access"]
  RUN -->|"helm upgrade"| POD
  CFN --> EKS
  subgraph EKS["EKS cluster, on demand"]
    POD["Portal pod<br/>namespace portal"]
  end
  ECR["ECR image"] --> POD
  POD -->|"Pod Identity, read only"| DDB[("DynamoDB<br/>decisions, profiles")]
  ME["Browser on the laptop"] -->|"kubectl port-forward"| POD

  classDef ondemand fill:#fff4e5,stroke:#b26b00,color:#4a2c00
  classDef always fill:#eeedfe,stroke:#534ab7,color:#26215c
  class CFN,POD ondemand
  class ECR,DDB always
```

### Why
| Decision | Reason |
|---|---|
| **EKS for one page** | To show Kubernetes skills. For one small page alone, a simpler service such as ECS Fargate would be the right choice; say so in an interview |
| **On demand** | About $0.28 per hour while on (cluster $0.10, node $0.04, network endpoints $0.13), about $200 if forgotten for a month |
| **CloudFormation for the cluster, Helm for the app** | The cluster changes rarely and belongs with the other AWS resources; the app changes often and needs Kubernetes features such as health checks and rollback |
| **No public address** | `kubectl port-forward` opens a private tunnel. No load balancer to pay for or protect |
| **EKS Pod Identity** | The pod gets temporary credentials for one read-only role. No AWS keys, and no role ARN in the chart |
| **Standard support policy** | The default, extended support, costs six times more per hour once a Kubernetes version is old |

### 18a: the portal's pipeline roles and EKS permissions

| | |
|---|---|
| **What** | Two bootstrap stacks applied by an administrator: `pfp-bootstrap-portal` (the reusable `app-pipeline-roles.yaml`, no MSK or Lambda permissions) and `pfp-bootstrap-portal-eks` (new `app-eks-roles.yaml`) |
| **Why** | The portal pipeline needs its own way into AWS, and EKS needs two roles (control plane, worker nodes) that an application should not be able to edit |
| **How** | The EKS cluster and node roles are **platform owned**: named `pfp-eks-portal-*`, outside the `pfp-<env>-portal-*` pattern the portal may change, so the portal can only pass them to EKS. The execution role gets `pfp-portal-exec-eks`; the deploy role gets `pfp-portal-deploy-eks` (describe its own cluster, for `helm`) |
| **Kubernetes access** | Only two principals may get an access entry: the portal deploy role and one administrator (`ClusterViewerArn`, kept in SSM, never committed). Only `AmazonEKSEditPolicy` or `AmazonEKSViewPolicy`, only in the namespace `portal` (one later exception: the administrator may view the whole dev cluster, see Common problems). The cluster must be created with `BootstrapClusterCreatorAdminPermissions: false`, so nobody holds cluster admin |
| **Why a second template** | The pipeline roles template plus EKS was 52,477 bytes, over the 51,200-byte limit of `--template-body`. A separate template keeps the fraud team's template unchanged and each file small |
| **Checked before applying** | yamllint, cfn-lint, `validate-template`, IAM Access Analyzer (0 findings), policy simulator 32/32 (allowed: own cluster, node group, pod role link, namespace access; denied: fraud cluster, other principals, cluster admin, cluster scope, other namespaces, passing roles to the wrong service, editing the EKS roles) |
| **Common problems** | `eks:CreateCluster` has **no resource type** in IAM, so a cluster name cannot limit it: the simulator showed implicitDeny on the cluster ARN. It is limited by conditions instead (`aws:RequestTag/App`, `eks:bootstrapClusterCreatorAdminPermissions`); every later action is limited by name |
| **Interview answer** | "Application teams build their own EKS clusters, but the cluster and node roles belong to the platform team, so a team can use them and never widen them. Kubernetes access is decided at creation time by IAM conditions on access entries: only the pipeline and one viewer, edit or view, in the team's own namespace. Nobody gets cluster admin, not even the role that created the cluster." |

### 18b and 18c: the portal's base, page and image
- The pod role can only **read** two tables, and only a pod in namespace `portal` with service account `portal-reader` can use it.
- The page shows totals, the riskiest payments first, why payments were stopped, and one card's history. A test found a real bug: pandas guessed the date format from the first row and silently dropped times without milliseconds.
- The pipeline builds the image, starts it, checks that it isn't root, and **draws the whole page with a made-up payment**. A health check alone isn't enough: it stays green even when the page is broken. Only then is the image pushed to ECR, tagged with the commit.

### 18d: the cluster
| Choice | Detail |
|---|---|
| Nobody is cluster admin | `BootstrapClusterCreatorAdminPermissions: false`. The pipeline and one person may change things only in namespace `portal` |
| Who creates the namespace? | Nobody has the right to. The `metrics-server` add-on is installed **into** `portal`, which makes EKS create it. The AWS documentation wasn't clear about this, so the first real run had to prove it. It worked |
| Fail early | The template reads an SSM parameter that exists only while the network endpoints are on. If they are off, the deploy stops at once instead of waiting for a node that can't join |
| Private node | No public address; it pulls images and joins through the interface endpoints of Step 12 |

**Turn it on and off.** The order matters:

| On | Off |
|---|---|
| 1. Endpoints on (`EnableInterfaceEndpoints` = `"true"`, merge) | 1. ■ `destroy:portal-eks:dev` |
| 2. ▶ `deploy:portal-eks:dev` (about 12 minutes) | 2. Endpoints off (`"false"`, merge). The pipeline **stops on purpose**: it would remove 15 resources |
| 3. ▶ `deploy:portal-app:dev` | 3. New pipeline on `main` with `ALLOW_DESTRUCTIVE_CHANGES` = `true` |

### 18e: Helm
Helm installs a *chart*: templates plus a settings file (`values.yaml`). Think of an empty apartment (the cluster) and movers with a list (Helm).

| In the chart | Why |
|---|---|
| Not root, no extra rights, read-only file system (only `/tmp` is writable) | A break-in can't change the app |
| Startup, readiness and liveness checks on `/_stcore/health` | Kubernetes ignores the Docker `HEALTHCHECK`. The page answers "the server is up", not "DynamoDB works", so a database problem doesn't restart the pod |
| Required settings (image, table names) | An empty setting stops the deploy; a pipeline check proves it |

The job installs the **newest image in ECR** (a commit that doesn't change `app/` builds no image), waits until the pod is healthy, and otherwise prints the reason, puts the previous version back and fails.

**Tested for free first.** The chart and the real job script ran against a throwaway Kubernetes 1.37 (k3s in Docker) with the pipeline's limited rights: install, update, a broken image on update (old version restored), a broken first install (removed), cluster off (clear message). Only Pod Identity and the real tables needed AWS.

### The laptop runner
**What.** A *runner* is the machine that runs pipeline jobs. GitLab Runner is a small program that lets your own computer do it.

**Why.** Only 90 of the 400 free GitLab minutes were left for the month. If they ran out while the cluster was on, the destroy button wouldn't work.

| | Way 1: GitLab's machines | Way 2: your own runner |
|---|---|---|
| Cost | 400 free minutes a month, then paid | Free |
| Setup | None | About 30 minutes, once |
| Computer must be on | No | Yes, awake, with Docker Desktop running |
| Security | A fresh machine for every job | **Jobs run on your computer**; only run code you trust |

**How** (Docker Desktop running):

1. Start the runner program:

```powershell
docker run -d --name gitlab-runner --restart unless-stopped -v gitlab-runner-config:/etc/gitlab-runner -v /var/run/docker.sock:/var/run/docker.sock gitlab/gitlab-runner:latest
```

2. In GitLab: group → **Build → Runners → Create group runner**. Leave **Tags** empty, tick **Run untagged jobs**, description `laptop-runner`. GitLab shows a token **once**.
3. Connect them; paste the token when asked:

```powershell
docker exec -it gitlab-runner gitlab-runner register --url https://gitlab.com --executor docker --docker-image python:3.12-slim --docker-privileged --docker-volumes /certs/client --docker-volumes /cache
```

4. Group → **Settings → CI/CD → Runners**: turn **instance runners** off, and allow projects to override (the backup path).

`--docker-privileged` and `/certs/client` are needed only by the image build jobs (Docker-in-Docker). AWS sign-in is still OIDC with temporary credentials, so no AWS keys are stored on the laptop.

**The token works like a password.** If it was shown in a screenshot or chat, replace it: `docker exec gitlab-runner gitlab-runner reset-token --all-runners`. **Before a repository becomes public, remove or pause this runner**: a privileged runner gives a job strong access to the computer.

### Result (dev, 2026-12-13, about 2 hours, about $0.50)
| Check | Result |
|---|---|
| Cluster | Third try: 11 resources in 12 minutes; node and five add-ons active |
| Namespace `portal` | Created by the add-on, as planned |
| Portal | Healthy; signed in as `pfp-dev-portal-reader-role`; 1,000 decisions read (922 / 43 / 35) |
| A write from the pod | Denied |
| Destroyed | 0 clusters, nodes, disks, load balancers and interface endpoints |

### Two failed tries, one missing role
The node group failed twice with `missing permissions for 'iam:GetRole'` on `AWSServiceRoleForAmazonEKSNodegroup`, the role AWS uses to manage nodes. The account had never had a node group, so the role **did not exist**.

| Try | What happened |
|---|---|
| 1 | The pipeline's role had no `iam:GetRole` on service roles. Added, limited to `role/aws-service-role/eks-nodegroup.amazonaws.com/*` |
| 2 | Same error, although the policy simulator said *allowed*. CloudTrail showed the refused request: `role AWSServiceRoleForAmazonEKSNodegroup`, **without a path**. A role that doesn't exist has no path, so a permission limited by path can't match |
| 3 | An administrator created the role once per account (`aws iam create-service-linked-role --aws-service-name eks-nodegroup.amazonaws.com`). The narrow permission then matched, with no extra rights for the pipeline |

The simulator answers the question you ask. CloudTrail shows the question AWS really asked.

### Advantages
| Advantage | Detail |
|---|---|
| Least privilege at three levels | IAM (pipeline), Kubernetes (namespace only), pod (read-only role) |
| Cheap | About $0 when off; one demo costs less than a dollar |
| Failures are handled | A bad install undoes itself; a failed cluster rolls back; removals need a "yes" |
| Repeatable | Every create and delete is a pipeline job |

### Other options
| Option | Why not (here) |
|---|---|
| ECS Fargate | Simpler and cheaper for one page; EKS was chosen to show Kubernetes |
| EKS Auto Mode or Fargate nodes | Less to manage; a managed node group shows how nodes join a private network |
| Argo CD or Flux (GitOps) | Best with many apps and an always-on cluster; this one lives for an hour |
| IRSA instead of Pod Identity | Needs an OIDC provider per cluster; this cluster is recreated every time |
| A load balancer with sign-in | Right for real users; costs money and needs a domain |
| Buying GitLab minutes | $10 per 1,000; simple, but the laptop runner was free |

### Common problems
| Problem | Cause | Fix |
|---|---|---|
| `missing permissions for 'iam:GetRole'` on the first node group | The service role doesn't exist yet | Create it once per account (above) |
| The stack is in `ROLLBACK_COMPLETE` and can't be updated | A failed first create must be deleted | ■ `destroy:portal-eks:dev`, then deploy again |
| The EKS console shows `forbidden ... at the cluster scope` | The console lists **all** namespaces; the person could only see `portal` | The person now also gets `AmazonEKSViewPolicy` for the whole dev cluster: read only, no secrets. Not `AmazonEKSAdminViewPolicy`, which can read secrets |
| `kubectl` shows an old version after an update | Docker Desktop's copy comes first on the PATH | Use the full path, or put the new one first |
| Jobs stay **Pending** | Docker Desktop is off, the laptop sleeps, or **Run untagged jobs** isn't ticked | Fix it; waiting jobs then start |
| `deploy:network:dev` is red when turning endpoints off | The safety check, working | New pipeline with `ALLOW_DESTRUCTIVE_CHANGES` = `true`; Retry would stop again |

### Interview answer
> "The portal is a Streamlit page on a private EKS cluster that I create only for demos. CloudFormation builds the cluster and Helm installs the app, both from GitLab with short-lived credentials. Nobody is cluster admin: the pipeline can only change one namespace, and the pod uses EKS Pod Identity with a role that can read two DynamoDB tables and nothing else. I tested the chart on a throwaway Kubernetes first, including failed installs. The first cluster failed because a service-linked role didn't exist; the IAM simulator said allowed, but CloudTrail showed the real request, and that led me to the fix."

---

## Step 19: the fraud investigation agent

### What
An AI agent investigates REVIEW and BLOCK payments and writes a short report for a person. Think of three people:

| Who | In the project | Job |
|---|---|---|
| **The guard** | Scoring Lambda, 5 rules | Checks every payment in milliseconds and raises an alarm. Can't explain more than which rule fired |
| **The detective** | The agent: a Lambda and Claude on Amazon Bedrock | Looks at one alarm, collects facts, writes a report |
| **The screen** | The portal | Shows the report. **A person decides** |

```mermaid
flowchart LR
  JOB["Pipeline job<br/>investigate:dev"] --> L["Agent Lambda"]
  L -->|"1. here is the case"| C["Claude<br/>Amazon Bedrock"]
  C -->|"2. look this up"| L
  L -->|"3. reads this case only"| D[("DynamoDB")]
  C -->|"4. report"| CHK{"Checked<br/>in code"}
  CHK -->|"5. saved on the payment"| D
  D --> P["Portal<br/>a person decides"]
```

| Part | Where | What it is |
|---|---|---|
| **19a** code | fraud repo, `src/pfp/agent.py`, `services/agent/` | The loop, four read-only lookups, the report check, tests |
| **19b** `fraud-agent` stack | fraud repo, `infra/products/fraud-agent/` | Lambda, its role, a log group; jobs `deploy:fraud-agent:dev` and `investigate:dev` |
| **19c** portal | portal repo, `app/` | The section **AI investigation reports** |

### Why
| Decision | Reason |
|---|---|
| **An agent, not one question to an AI** | Each case needs different facts. Claude decides what to look up next, inside fixed limits |
| **Rules decide, AI explains** | The rules are fast, cheap and repeatable. The AI is slower and can be wrong, so it never changes a decision |
| **Only REVIEW and BLOCK** | 78 of 1,000 payments. The other 922 need no report, which saves money |
| **Amazon Bedrock** | Claude is called with an IAM role: no API key to store. Calls are in the same AWS account, with the same permissions and logs |
| **Outside the VPC** | It calls only AWS services, so it needs no paid endpoints and works while Kafka and EKS are off |
| **Started by a person** | Nothing runs, and nothing costs, until someone clicks |

### How
**The loop.** The code gives Claude the case and a list of tools. Claude asks for one; the code runs it and returns the result; this repeats until Claude hands in a report. Claude never touches the database itself.

| Tool | Answers |
|---|---|
| `get_case` | What was flagged, and which rules fired? |
| `get_customer_profile` | What was normal for this customer **at that moment**? |
| `get_recent_activity` | What happened before? |
| `get_later_activity` | What happened in the next 24 hours? |

**What keeps it safe:**

| Risk | Protection |
|---|---|
| Text hidden in a merchant name gives Claude orders (*prompt injection*) | The tools take **no ID**, so Claude can only see this one case. The prompt says such text is data. The role can't do harm even if Claude were tricked |
| It changes a decision | The role may update only `investigation` and `investigation_status` on an item (`dynamodb:Attributes` condition) |
| It invents evidence | Code refuses a finding whose source wasn't really looked up |
| It never stops | At most 8 lookups, 10 model calls and 60,000 tokens per payment |
| It costs too much | At most 10 payments per run, one run at a time |
| A report becomes a link or code on the page | The portal escapes every value |

**Run it:**

1. ▶ `deploy:fraud-agent:dev`: once, and after the agent's code changes.
2. ▶ `investigate:dev`: the 3 riskiest waiting payments (`CASE_LIMIT` changes the number).
3. Open the portal: **AI investigation reports**.

### Result (dev, 2026-12-14)
| Check | Result |
|---|---|
| Reports | 7 investigated, 7 completed, all `LIKELY_FRAUD` with high confidence; 71 payments still wait |
| Cost | About 1 cent per payment (4,576 tokens in, 1,188 out for one of them) |
| Decisions | Unchanged: 922 / 43 / 35 |
| Reports compared with the data | Main facts right; a few small slips, such as 6 payments where there were 7 |

![AI investigation report for a $4.49 payment: likely fraud, with evidence and suggested next steps](images/ai-report-review.png)

### Two mistakes we found by checking the reports
Every test passed. The mistakes showed up only when we compared the reports with the data.

| | The $4.49 payment | The wrong average |
|---|---|---|
| **What we saw** | The agent said "likely legitimate" | A report said a payment was 47 times an average of $90.62. The numbers didn't fit |
| **Why** | It was the first of 7 tiny payments: a thief testing a stolen card. The agent could only look **backwards**, and nothing had happened yet | The profile was **today's**, with later payments in it. The rule had used the average of that moment |
| **What didn't help** | | Clearer wording in the prompt and in the field names |
| **Fix** | A new lookup: the 24 hours after the payment | Rebuild the profile as it was, by replaying the earlier payments |
| **Proof** | "Likely fraud" 3 times out of 3 | The rebuilt averages match the rule's numbers in 11 of 11 cases |

**Lesson:** give the AI the right data before you change its instructions.

### Advantages
| Advantage | Detail |
|---|---|
| Saves an analyst's time | The facts are already collected, with their source |
| Safe by design | Permissions limit the agent, not only the prompt |
| Cheap | About $0 when idle, about 1 cent per report |
| Easy to change | The model is one parameter |

### Other options
| Option | Why not (here) |
|---|---|
| Amazon Bedrock Agents (managed) | Less code, but less control over the loop and the checks. Writing the loop shows how an agent works |
| A framework such as LangChain | Useful with many tools or providers; here the loop is short |
| One prompt with all the data | Simpler and a good first choice when every case needs the same facts |
| Start from the table's stream | Right for production; a button keeps the cost under control in a demo |
| A larger model | Better at hard cases, several times the price. Change one parameter and compare |
| Let the AI decide | Not for money and customers: it can be wrong, and the bank must be able to explain a decision |

### Common problems
| Problem | Cause | Fix |
|---|---|---|
| `403 ... not available for this account` | The account has no access to that Claude model | Check which models the account can use; we chose Claude Haiku 4.5 |
| `AccessDenied` although the role allows the model | A `us.` inference profile can send the request to other US regions. The role needs the **profile** and the **model in every region** | Allow both, the model only through that profile |
| `investigate:dev` checked other payments | `PAYMENT_ID` didn't reach the job, so it took the riskiest ones | Read the first log line, `Asking the agent: ...`, before trusting the result |
| A finished report isn't redone | On purpose: a report a person has read must not change | |

### Not done yet
All 78 flagged payments are injected fraud, so we know the agent recognizes fraud but **not yet how often it accuses an innocent customer**. Before real use it needs a test set with normal payments, and analyst feedback. Also planned: starting automatically and Bedrock Guardrails.

### Interview answer
> "Rules score every payment in real time. For the ones they flag, I built an AI agent with Claude on Amazon Bedrock. It decides which facts to look up, using four read-only tools tied to that one case, and writes a structured report with a source for every finding. Code checks the report before it's saved. Its IAM role can write only the report, so it can't change a decision, and a person always decides. It costs about a cent per case. When I compared reports with the data, I found it had missed a card-testing attack because it could only look back in time, so I added a lookup for what happened next."

---

## Concepts

### What the bootstrap is

**What.** The small set of stacks an administrator applies **by hand** to give each GitLab pipeline its own way into AWS. Everything else is created by pipelines.

**The chicken-and-egg problem.** Every AWS resource is created by a pipeline, but a pipeline can only get into AWS through a role that already exists. That first role cannot be created by the pipeline itself, so a person creates it once. "Bootstrap" means the small first step that makes everything else possible.

```mermaid
flowchart TB
  ADMIN["Administrator<br/>workstation, reviewed change set"] --> A["gitlab-oidc.yaml<br/>once per AWS account"]
  ADMIN --> B["app-pipeline-roles.yaml<br/>once per application team"]
  A --> IP["infra pipeline can sign in"]
  B --> FP["fraud pipeline can sign in"]
  IP --> ALL["Everything else is created by pipelines"]
  FP --> ALL

  classDef manual fill:#f6e6cc,stroke:#a5620a,color:#16232a
  classDef guard fill:#d5ecea,stroke:#0d7a73,color:#16232a
  class ADMIN manual
  class A,B guard
```

| File | Stack | Creates |
|---|---|---|
| `bootstrap/gitlab-oidc.yaml` | `pfp-bootstrap-gitlab-oidc` (once per account) | GitLab OIDC provider (AWS trusts sign-ins from gitlab.com); the infra team's deploy and execution roles; the permissions boundary |
| `bootstrap/app-pipeline-roles.yaml` | `pfp-bootstrap-<app>` (once per application team) | That team's deploy role and execution role, from the same reusable template |
| `bootstrap/README.md` | — | The exact commands an administrator runs |

| Role | Used by | May |
|---|---|---|
| Deploy role | The GitLab pipeline | Ask CloudFormation to build its own stacks; no IAM rights, creates nothing directly |
| Execution role | CloudFormation | Build only that team's resources; any role it creates must carry the boundary |

**Why by hand, on purpose.**

| Reason | Detail |
|---|---|
| Chicken and egg | The pipeline cannot create its own way in |
| No self-escalation | If a pipeline could change the bootstrap it could give itself more power; the boundary even denies changes to `pfp-bootstrap-*` stacks |
| Rare and important | A few changes a year; a person reviewing the change set is the right control |
| Still recorded | Templates change through merge requests; only the apply is manual; CloudTrail records it |
| Protected | Both bootstrap stacks have termination protection |

**History in this project.**

| Step | Change |
|---|---|
| 3 | `pfp-bootstrap-gitlab-oidc` created: OIDC provider, infra roles |
| 11 | Security group permissions added, NAT permissions removed, termination protection allowed |
| 13a | Permissions boundary added |
| 13b | `pfp-bootstrap-fraud` created from the reusable template |
| 15 | MSK VPC endpoint permission (tag-scoped) added to `pfp-bootstrap-fraud`; `pfp-bootstrap-budget` created (account cost budget) |
| 18a | `pfp-bootstrap-portal` created from the reusable template; `pfp-bootstrap-portal-eks` created from the new `app-eks-roles.yaml` (EKS roles and namespace-only Kubernetes access) |
| 18d | Two reviewed updates of `pfp-bootstrap-portal-eks`: read access to the EKS service roles; read-only view of the whole dev cluster for the administrator (never the pipeline). The EKS node group service role created once for the account |

In larger organisations the same job is done by a landing zone (AWS Control Tower, Account Factory) that gives every new account its baseline roles, or by a separate, tightly trusted bootstrap pipeline owned by the platform team.

### How a pipeline signs in to AWS: OIDC and the alternatives

**How OIDC works here.** For every job, GitLab signs a short-lived ID token that says which project and branch is running. AWS checks the signature against the OIDC provider, checks the role's trust policy (this project, branch `main`, audience `https://gitlab.com`) and returns credentials that expire after one hour. Nothing is stored in GitLab.

| # | Method | How it works | Stored credentials | Verdict |
|---|---|---|---|---|
| 1 | IAM user access keys in CI/CD variables | Long-lived key pair in GitLab variables | Yes, long-lived | The old way: keys leak through logs, forks and people leaving; manual rotation. Avoid |
| 2 | Self-hosted runner on EC2 with an instance role | The runner machine has an IAM role | No | Works, but every job on that runner gets the role; a server to run and patch |
| 3 | Runner on EKS with IRSA or Pod Identity | Each runner pod gets an IAM role | No | Good at scale; needs an always-on cluster |
| 4 | IAM Roles Anywhere | X.509 certificate from your own certificate authority exchanged for temporary credentials | No long-lived keys; certificates to manage | For on-premises machines that cannot use OIDC |
| 5 | HashiCorp Vault dynamic secrets | Vault creates short-lived AWS credentials per job | Short-lived | Common where Vault already runs; one more system |
| 6 | AWS CodePipeline / CodeBuild | CI/CD runs inside AWS with a service role | No | No external sign-in, but deployments leave GitLab |
| 7 | **GitLab OIDC (chosen)** | Signed per-job token exchanged for one-hour credentials | **Nothing stored** | Modern standard: narrowest trust, nothing to rotate, every sign-in in CloudTrail |

**Why OIDC here.** Trust is per repository and per branch: the fraud deploy role accepts only tokens for `payment-fraud-platform` on `main`, so no other repository, and no feature branch of the same repository, can use it. Access keys cannot express that; whoever holds them can use them from anywhere.

| Situation | Better choice |
|---|---|
| The company already runs Vault for all secrets | Vault (5) |
| Jobs must run inside a private network | Self-hosted runner with an instance role or Pod Identity (2, 3), often combined with OIDC |
| Data-centre servers (not CI) need AWS access | IAM Roles Anywhere (4) |
| An AWS-only team | CodePipeline / CodeBuild (6) |
| Never, if it can be avoided | Long-lived access keys (1) |

### Ownership model: platform team and app teams

**What.** Infrastructure is split by owner. This repository is the **platform repository**: guardrails and the shared foundation. Each application repository owns its own infrastructure in an `infra/` folder and deploys it with its own pipeline, using the shared CI templates.

**The rule.** A resource belongs to **the team that uses it**. It moves to the platform repository only when **two or more teams** need it. **Guardrails** (pipeline roles, the permissions boundary) always stay with the platform team.

| Resource | Used by | Owner |
|---|---|---|
| Bootstrap: OIDC provider, per-repository deploy and execution roles | Every pipeline | Platform (guardrail) |
| Permissions boundary | Caps every project role | Platform (guardrail) |
| CI templates (`ci/`, versioned `ci-v1`) | Every pipeline | Platform (shared) |
| Network: VPC, subnets, endpoints | Everyone | Platform (shared) |
| KMS key for fraud data | Fraud team (the portal only reads, through a grant) | Fraud |
| MSK (Kafka) | Simulator and scoring Lambda | Fraud |
| DynamoDB, S3, Glue, Athena, scoring and agent Lambdas | Fraud team writes; the portal reads | Fraud |
| EKS cluster and node group | Only the portal runs on Kubernetes | Portal |
| Portal ECR repository, pod role | Portal | Portal |

**Why.**

| Reason | Detail |
|---|---|
| Matches modern companies | Large banks run a hybrid: a central team owns the landing zone, network and guardrails; app teams self-serve their own resources within them |
| Faster changes | An app team changes its table and its code in one merge request |
| Clear ownership | Each repository shows its full stack: infrastructure, image, deployment |
| Safe self-service | Each pipeline may only touch its own stacks and may only create roles that carry the boundary |
| Reusable | A new application (for example anti-money-laundering) reuses bootstrap, network and CI templates and adds only its own `infra/` |

**Model A versus model B.**

| | A. Central infrastructure | B. App-owned infrastructure (chosen) |
|---|---|---|
| Where an app's table lives | Platform repository | The app's repository |
| App pipeline permissions | Tiny: push image, update code | Larger, but limited to its own stacks and the boundary |
| One app change | Two merge requests | One merge request |
| Pipeline logic | Written once | Written once in `ci/`, included everywhere |
| Fits | Small teams, strict central control | Many teams, self-service within guardrails |

**Why EKS belongs to the portal and MSK to fraud.** Each has exactly one user today. If a second team needed Kubernetes or the payment stream, that resource would move to the platform repository as a shared service.

**What stays out of scope here.** Separate AWS accounts per application and environment (AWS Organizations, Control Tower) are the production answer for isolation; this project uses one account and isolates by stack names, roles and the boundary.

**Interview answer.** "The platform repository holds only guardrails and shared foundations: the bootstrap with each pipeline's role, the permissions boundary, the network and versioned CI templates. Each app team owns its own infrastructure, including keys and security groups, deployed by its own pipeline using the shared templates. A resource moves to the platform only when a second team needs it. That's why EKS belongs to the portal and Kafka to the fraud team."

### Who deploys what

Each tool deploys a different kind of thing. Helm cannot create AWS infrastructure, and CloudFormation does not install apps inside Kubernetes.

| Tool | Deploys | Examples | Repository |
|---|---|---|---|
| **AWS CloudFormation** | AWS resources (the "building") | Shared: bootstrap, network. App-owned: MSK, DynamoDB, Lambda functions (fraud); the EKS cluster (portal) | `cloudformation-infra` for shared; each app repository's `infra/` for its own |
| **AWS CLI** | New code into existing Lambda functions | `aws lambda update-function-code`, publish version, move alias | `payment-fraud-platform` |
| **Helm** | Applications inside a Kubernetes cluster (the "furniture") | Portal pods, service, config inside EKS | `risk-analytics-portal` |

Order on a new environment:

```
1. CloudFormation → bootstrap (by hand), network                  cloudformation-infra
2. CloudFormation → fraud key, ECR, MSK, tables, Lambdas          payment-fraud-platform/infra
   (ECR first, then the first images, then the Lambda functions)
3. AWS CLI        → Lambda code                                   payment-fraud-platform
4. CloudFormation → portal key, ECR, EKS cluster, pod role        risk-analytics-portal/infra
5. Helm           → portal app into EKS                           risk-analytics-portal
```

> Analogy: CloudFormation builds the house; Helm moves the furniture in. You cannot move furniture into a house that has not been built.

### Deployment tools vs authentication

| | What it is | Answers |
|---|---|---|
| CloudFormation, AWS CLI, Helm | **Tools** that deploy | "How do I create or update this?" |
| GitLab OIDC | **Authentication** | "Is this pipeline allowed into the AWS account, and as which role?" |

Every pipeline that touches AWS needs OIDC, whichever tool it uses. Helm needs it too: the job uses OIDC credentials to push the image to ECR and to get access to EKS (`aws eks update-kubeconfig`, allowed by an EKS access entry) before running `helm upgrade`.

> Analogy: the tools are what a worker carries; OIDC is the ID badge that lets the worker into the building.

The **OIDC provider** for `gitlab.com` is created once per AWS account and shared. **Each repository gets its own role** with only the permissions it needs:

| Role | Repository | Can |
|---|---|---|
| `<ProjectName>-gitlab-infra-deploy-role` | `cloudformation-infra` | Drive CloudFormation on the shared stacks, pass the infra execution role |
| fraud deploy and execution roles (Step 13) | `payment-fraud-platform` | Deploy its own `pfp-*-fraud-*` stacks, create roles only with the permissions boundary, push its images, update its Lambda functions |
| portal deploy and execution roles (Step 13) | `risk-analytics-portal` | Deploy its own `pfp-*-portal-*` stacks (including EKS), create roles only with the boundary, push its image, run Helm in its namespace |

### How CloudFormation is deployed

**Bootstrap (once, by a person):**

```
Your computer (your AWS credentials)
   │  aws cloudformation deploy --template-file bootstrap/gitlab-oidc.yaml ...
   ▼
CloudFormation ──creates──► OIDC provider + deploy role + execution role
```

**Everything else (by the pipeline, on every merge to main):**

```
① Merge to main
② GitLab issues an ID token: "I am <group>/cloudformation-infra, branch main"
③ Job calls STS AssumeRoleWithWebIdentity for the deploy role
   → AWS checks the trust policy (project ✓ branch ✓) → temporary credentials (1 hour)
④ Job runs: aws cloudformation create-change-set
     --stack-name     pfp-dev-network
     --template-body  file://products/network/template.yaml
     --parameters     file://environments/dev/network.json
     --role-arn       <execution role>
⑤ CloudFormation builds the change set (the plan: add / modify / remove); the job prints it
⑥ Safety check: stop if anything would be replaced or removed (unless approved)
⑦ Job runs execute-change-set; CloudFormation assumes the execution role and builds
⑧ Stack reaches CREATE_COMPLETE / UPDATE_COMPLETE (or rolls back automatically);
   outputs are written to SSM (/pfp/dev/network/*)
```

| Step | Actor | Uses |
|---|---|---|
| Prove identity | GitLab | OIDC ID token (`id_tokens` in `.gitlab-ci.yml`) |
| Get AWS access | GitLab job | Deploy role ("manager") |
| Request a deployment | GitLab job | AWS CLI + template + parameter file |
| Build the resources | CloudFormation | Execution role ("builder") |

The GitLab job never creates a resource itself; it only asks CloudFormation, which builds with its own role.

### Change sets: preview before applying

A **change set** is CloudFormation's plan: which resources it will add, modify or delete. Reviewing it before applying is how teams avoid surprises, for example an unexpected replacement of a database.

```powershell
# Create the plan only
aws cloudformation deploy ... --no-execute-changeset
# Review it
aws cloudformation describe-change-set --change-set-name <name> --stack-name <stack>
# Apply it
aws cloudformation execute-change-set --change-set-name <name> --stack-name <stack>
```

### The ALLOW_DESTRUCTIVE_CHANGES safety switch

**What it is.** A pipeline variable that decides whether a deploy job may apply a plan that **removes** or **replaces** existing resources. The deploy job (`.cfn-deploy`) reads the change set before applying it:

```mermaid
flowchart LR
  P["Change set<br/>(the plan)"] --> Q{"Any Remove, or<br/>Replacement True<br/>or Conditional?"}
  Q -- "no: only Add or<br/>in-place Modify" --> A["Apply automatically"]
  Q -- "yes" --> V{"ALLOW_DESTRUCTIVE_CHANGES"}
  V -- "false (default)" --> S["Stop.<br/>Nothing changed.<br/>Job fails on purpose"]
  V -- "true (set by a maintainer)" --> L["Log who approved,<br/>then apply"]
```

**`false` vs `true`:**

| Value | How it is set | What the job does | Log line |
|---|---|---|---|
| `false` | Default. Nothing to set: every merge runs this way | Stops before applying if anything would be removed or replaced; deletes the change set; existing resources unchanged | `Stopped without applying. Existing resources are unchanged.` |
| `true` | A maintainer runs **New pipeline** on `main` and adds the variable | Applies the plan, including the removals | `ALLOW_DESTRUCTIVE_CHANGES=true was set by <user>: applying.` |

It applies to **that one pipeline run only**. The next merge is back to `false`.

**Why we need it.**

| Without it | With it |
|---|---|
| A template mistake (for example a changed VPC CIDR) could delete and recreate the VPC on merge, taking everything inside it down | The job stops and lists exactly what would be removed |
| A replaced table or bucket means lost data | A person decides, after reading the list |
| No record of who allowed a deletion | The job log names the approver |

CloudFormation would roll back a *failed* update by itself, but a *successful* update that deletes the wrong thing cannot be undone. This switch protects against the second case.

**How to run it.**
1. Read the `WARNING: this change set REPLACES or REMOVES existing resources` list in the failed job.
2. If every line is intended: **Build → Pipelines → New pipeline**, branch `main`, variable `ALLOW_DESTRUCTIVE_CHANGES` = `true`, **Run pipeline**.
3. Check the log shows the approval line and the stack ends `UPDATE_COMPLETE`.

Requires **Settings → CI/CD → Variables → Minimum role to use pipeline variables = Maintainer** (see Step 9).

**Decision checklist before typing `true`:**

| Question | If the answer is no |
|---|---|
| Is every resource in the WARNING list something I meant to remove or replace? | Do not approve. Fix the template |
| Does any line remove or replace data (table, bucket, database)? | Stop: back up first or use `DeletionPolicy: Retain` |
| Is anything else still using these resources? | Move that first |
| Was this plan produced by the merge request I expect? | Check the commit on the pipeline |

**Real uses so far:**

| Date | Plan | Intended? | Decision |
|---|---|---|---|
| 2026-11-29 | 15 × Remove: switching interface endpoints off in dev | Yes, to stop their cost | Approved with `true` |
| 2026-11-29 | 2 × Remove: gateway endpoints already deleted in the console | Yes, so CloudFormation forgets them | Approved with `true` |
| Any time | `Replace Vpc` or a table, unexpectedly | No | Do not approve; fix the template |

**How it fits with the other safeguards:**

| Safeguard | Protects against | Where |
|---|---|---|
| `ALLOW_DESTRUCTIVE_CHANGES` | An update that removes or replaces resources **inside** a stack | Every deploy job |
| `CONFIRM_DESTROY=<stack name>` | Deleting a **whole stack** (dev, prod) | Destroy jobs |
| Termination protection | Deleting the prod stack from **anywhere**, including the console | AWS, prod |
| Automatic rollback | A **failed** update leaving a half-changed stack | CloudFormation |

### The project prefix (`pfp`)

`pfp` stands for **Payment Fraud Platform**. It is the value of the `ProjectName` parameter (default `pfp`) and appears in every name, so it is clear which project a resource belongs to.

| Where | Example |
|---|---|
| Stack names | `pfp-dev-network`, `pfp-bootstrap-gitlab-oidc` |
| Resource names | `pfp-dev-vpc`, `pfp-dev-private-a` |
| IAM roles | `pfp-gitlab-infra-deploy-role`, `pfp-cfn-execution-role` |
| SSM paths | `/pfp/dev/network/vpc-id` |
| Tags | `Project: pfp` |

Because it is a parameter and not hard-coded, another project can reuse the same templates with its own prefix, for example `ProjectName: fdp` gives `fdp-dev-network` and `/fdp/dev/network/...`. Short prefixes also help with AWS name length limits (IAM role names: 64 characters) and make filtering in the console easy.

### Ways to deploy CloudFormation

| # | Method | How it works | Typical use |
|---|---|---|---|
| 1 | AWS Console | Upload a template, fill in parameters, click Create | Learning and one-off tests; not repeatable, no review |
| 2 | **AWS CLI** | `aws cloudformation deploy`, `create-stack`, change sets | Scripts and one-time setups. **Used for the bootstrap** |
| 3 | **CI/CD pipeline running the CLI** | GitLab CI, GitHub Actions, Jenkins, Azure DevOps | **Used for everything else** (GitLab + OIDC) |
| 4 | AWS CodePipeline | AWS's own pipeline with a CloudFormation deploy action | AWS-only teams without GitLab or Jenkins |
| 5 | CloudFormation Git sync | AWS watches a Git repository (GitHub, GitLab, Bitbucket) and updates the stack when the file changes | Simple GitOps without a full pipeline; fewer checks |
| 6 | StackSets | One template to many accounts and regions at once | Organizations with many accounts (e.g. logging or guardrails everywhere) |
| 7 | AWS Service Catalog | Templates published as approved products that teams launch themselves | Self-service for many teams |
| 8 | Tools that generate CloudFormation | AWS CDK (Python, TypeScript...), AWS SAM (serverless shorthand) | Teams preferring code over YAML; SAM for Lambda |
| 9 | Helper tools | Rain, Sceptre and similar wrappers | Teams managing many stacks with dependencies |

In banks, application and platform teams most often use **#3 (CI/CD pipeline)**; central cloud teams use **#6 StackSets** and **#7 Service Catalog** across many accounts.

### Why this project does not use StackSets or Service Catalog (yet)

**StackSets** push the same template to many accounts and regions.

| StackSets is built for | This project |
|---|---|
| Many AWS accounts in an AWS Organization | One account |
| Many regions at once | One region (`us-east-1`) |
| The same settings everywhere | Different settings per environment (dev `10.10.x`, prod `10.40.x`), each deployed at a different time with its own approval |

It also needs an administration role, execution roles in each target account, and usually AWS Organizations. **When it would fit:** with a separate AWS account per environment (the bank setup), StackSets could roll out the bootstrap (OIDC provider + roles) to every account at once.

**Service Catalog** lets other teams launch approved infrastructure themselves from a menu.

| Service Catalog is built for | This project |
|---|---|
| Many teams that should not write CloudFormation | One team writing the templates |
| Self-service: "click to get an approved VPC" | Changes go through merge requests and the pipeline, which already give review and control |
| Portfolios, access controls, launch roles | Extra setup with no benefit for one team |

The repository already follows the catalog idea: `products/<name>/template.yaml` plus `metadata.yaml`. **When it would fit:** if other teams (for example `financial-data-platform`) want to use these products without writing CloudFormation, the products can be published to Service Catalog, and `metadata.yaml` maps across naturally.

| Tool | Use when | Here now | Possible later |
|---|---|---|---|
| StackSets | Same template to many accounts or regions | No: one account and region, different settings per environment | Roll out the bootstrap to per-environment accounts |
| Service Catalog | Self-service for many teams | No: one team, merge request workflow | If other teams consume the products |
| GitLab pipeline | Reviewed, tested, approved deployments per environment | **Yes** | Remains the main method |

---

## Interview questions

**Q1. How does your pipeline authenticate to AWS without storing keys?**
> With OIDC. GitLab issues each job a short-lived signed ID token. An IAM OIDC provider in the account trusts gitlab.com, and the deploy role's trust policy accepts tokens only from our project on the main branch. The job exchanges the token for one-hour credentials with `AssumeRoleWithWebIdentity`. Nothing long-lived is stored, and every assumption is in CloudTrail.

**Q2. What is a bootstrap stack and why is it deployed manually?**
> It creates the pipeline's own access: the OIDC provider and deploy roles. The pipeline cannot create its own access, so a person deploys this one small stack once, still as CloudFormation so it is versioned, reviewed and repeatable. Everything after that is deployed by the pipeline.

**Q3. Why use two roles (deploy role and execution role)?**
> Separation of duties. The deploy role can only drive CloudFormation and pass one specific execution role to it; it cannot create resources directly. The execution role can only be assumed by CloudFormation. A compromised pipeline job can therefore only run CloudFormation, which is visible and logged, and the execution role's permissions are least-privilege per product.

**Q4. What is the difference between CloudFormation and Helm?**
> CloudFormation provisions AWS resources such as VPCs, IAM roles, MSK and the EKS cluster. Helm installs and upgrades applications inside a Kubernetes cluster. In our setup CloudFormation builds EKS and Helm deploys the portal into it, from separate repositories.

**Q5. Does Helm need AWS credentials?**
> Yes. Helm talks to Kubernetes, but on EKS the job first needs AWS credentials, through OIDC, to push the image to ECR and to get cluster access via `aws eks update-kubeconfig` and an EKS access entry. Each repository has its own least-privilege role.

**Q6. What is a trust policy versus a permissions policy?**
> The trust policy says **who** may assume a role, for example only our GitLab project on main. The permissions policy says **what** the role can do once assumed, for example only CloudFormation actions on our stacks.

**Q7. What does `CAPABILITY_NAMED_IAM` mean?**
> CloudFormation requires explicit acknowledgement when a template creates IAM resources with custom names, because they grant permissions. Without the flag the deployment is refused.

**Q8. What is a change set and why use one?**
> It is CloudFormation's preview of what a deployment will add, modify or delete. Our pipeline creates one for every deployment, prints it in the job log, and stops automatically if it would replace or remove anything. For preprod and prod we are adding a manual approval after the change set is created.

**Q9. Where do you keep configuration, outputs and secrets?**
> Values we choose, such as CIDRs, live in Git as per-environment parameter files and go through merge requests. Values AWS generates, such as VPC and subnet IDs, are published to SSM Parameter Store for other stacks and pipelines. Real secrets go in Secrets Manager. Most components need no secrets at all because they use IAM roles.

**Q10. How do you make one template work for many environments and projects?**
> Templates contain no hard-coded values: environment, project name, CIDRs and options are parameters, and each environment has its own parameter file. Names follow `<project>-<env>-<product>`, and outputs go to `/<project>/<env>/<product>/` in SSM, so another project can reuse the same product with its own parameters.

**Q11. How are your CloudFormation templates deployed?**
> By the GitLab pipeline. Merge requests run validation only. When a change is merged to main, the job authenticates to AWS with OIDC, creates a change set, logs the plan, stops if anything would be replaced or removed, and otherwise executes it with a dedicated CloudFormation execution role. The only manual deployment was the one-time bootstrap that gives the pipeline its access.

**Q12. What ways are there to deploy CloudFormation, and why did you choose yours?**
> The console, the CLI, any CI/CD tool, CodePipeline, Git sync, StackSets for multi-account rollouts, and Service Catalog for self-service; CDK and SAM generate CloudFormation too. We use the CLI once for the bootstrap and GitLab CI with OIDC for everything else, because it gives review, validation, change set previews and approvals without stored credentials.

**Q13. Why not StackSets or Service Catalog?**
> We have one account and one region, and each environment needs different parameters and its own approval, which a per-environment pipeline handles well. StackSets fit pushing the same template across many accounts; in a multi-account setup I would use them to roll out the OIDC bootstrap to every account. Service Catalog fits self-service for many teams; our products and metadata are already catalog-ready if other teams need to consume them.

**Q14. What does your naming prefix mean and why is it a parameter?**
> `pfp` is our project prefix, Payment Fraud Platform. It is the `ProjectName` parameter, used in stack, resource and role names, SSM paths and tags. Keeping it a parameter means another project can deploy the same templates with its own prefix without changing any code.

**Q15. What happens if a CloudFormation deployment fails half-way?**
> Updates are all-or-nothing. CloudFormation rolls back automatically to the last working state, so the stack ends in `UPDATE_ROLLBACK_COMPLETE` with the old version still running. We never use `--disable-rollback`.

**Q16. If a resource has to be replaced, is there a moment when it does not exist?**
> No. CloudFormation creates the new resource first, updates references, and deletes the old one only in the cleanup phase after the whole update succeeds. If anything fails before that, it deletes the new one and keeps the old one.

**Q17. How do you prevent accidental replacement or deletion of resources?**
> The pipeline checks every change set and stops before applying if any resource would be replaced (`Replacement: True` or `Conditional`) or removed. Someone with rights on the protected main branch must rerun it with `ALLOW_DESTRUCTIVE_CHANGES=true`, which is logged. For data we use `DeletionPolicy` and `UpdateReplacePolicy: Retain`, and for preprod and prod stack policies and termination protection.

**Q18. How do you promote infrastructure between environments?**
> The same template is deployed to each environment with that environment's parameter file. In GitLab each environment is its own deploy job extending one shared deploy template; `needs` chains them so a later environment runs only after the earlier one succeeds, and preprod and prod add a manual approval. Each environment has its own stack, non-overlapping VPC range, SSM path, resource group and deployment history.

**Q19. How do you tear down an environment safely?**
> Through a manual destroy job in the pipeline, never the console. It is the GitLab environment's stop action, logs who started it and which resources will be deleted, deletes with the same CloudFormation execution role that built the stack, and shares a resource group with the deploy job so they can never overlap. If the stack is already gone it exits cleanly. For prod we add termination protection and a confirmation variable.

**Q20. How do you audit who deleted infrastructure?**
> Five records: the merge request says why, the GitLab job log says who clicked and what was listed for deletion, the GitLab environment history shows it as stopped, CloudFormation stack events show each resource deleted, and CloudTrail shows `DeleteStack` with the role session name, which includes the pipeline ID. That links the AWS action back to the exact pipeline.

**Q21. Tell me about a time least privilege stopped something.**
> My first pipeline delete failed with AccessDenied on `ListStackResources`. The deploy role allowed `DescribeStackResources`, a similar but separate action. Because the listing ran before the delete, nothing was removed. I changed the script to use the allowed action rather than add a permission, merged the fix, and ran the job from the new pipeline, since Retry would have re-run the old script.

**Q22. How do you keep non-production environments cheap?**
> They exist only while needed. Every environment is code plus a parameter file, so we can create it from the pipeline and delete it with a destroy job, with records both times. Expensive parts like EKS and MSK can be deleted nightly by a scheduled pipeline, Networking follows the same rule: interface endpoints are switched on only while the services that need them exist (they cost about $0.01 per hour each, so leaving many on all month can cost more than a NAT gateway).

**Q23. How do you implement deployment approvals in GitLab?**
> On Premium, protected environments with required approvers. On Free, preprod and prod deploy jobs are `when: manual` with `allow_failure: false` on the protected main branch, so only maintainers can click them, the pipeline shows "blocked" until they do, and the click is logged. `needs` enforces the order dev → preprod → prod.

**Q24. How do you stop someone deleting production by accident?**
> Several layers: the destroy job is manual, only maintainers can run it, and it refuses unless the person passes `CONFIRM_DESTROY` equal to the stack name. CloudFormation termination protection on prod adds an AWS-level block, and stateful resources use `DeletionPolicy: Retain`.

**Q25. What does a "blocked" or "warning" pipeline mean?**
> Blocked means a manual job with `allow_failure: false` is waiting, which is our approval gate. Warning means the pipeline passed but a job allowed to fail did fail, for example a destroy job that refused because confirmation was missing. Canceled means someone cancelled a job that hadn't finished; work that already completed is not undone.

**Q26. How do private resources reach AWS services without a NAT gateway?**
> Through VPC endpoints. Gateway endpoints for S3 and DynamoDB are route-table entries and free. Interface endpoints put a private IP for a service such as ECR, STS or Secrets Manager inside the subnet; with private DNS on, the normal service hostname resolves to that IP, so application code doesn't change. The endpoint's security group must allow HTTPS from the VPC.

**Q27. NAT gateway or VPC endpoints: which would you choose?**
> It depends on the requirement. If workloads only need AWS services and compliance wants no internet egress, endpoints only. If they need third-party APIs or public package registries, a NAT, ideally behind a firewall allow-list, plus gateway endpoints to keep S3 and DynamoDB traffic off the NAT. Cost depends on numbers: one NAT is about $33 a month; each interface endpoint about $7.30 per AZ, so a dozen left on all month costs more than a NAT, but data through endpoints is cheaper.

**Q28. How do EKS nodes pull images without internet access?**
> Images live in ECR. Nodes need the `ecr.api` and `ecr.dkr` interface endpoints for authentication and the registry API, and the S3 gateway endpoint because ECR stores image layers in S3. They also need `ec2`, `eks` and `sts` endpoints to join the cluster. Nothing comes from Docker Hub; dependencies are baked into images in the GitLab pipeline.

**Q29. How do you change the permissions of your pipeline itself?**
> Not through the pipeline. Its roles live in a separate bootstrap stack and neither role has IAM rights, so the pipeline can't escalate. A change goes through a merge request, then an administrator creates a change set, checks it only modifies policies with no replacement, applies it, and verifies with the IAM policy simulator. At larger scale that becomes a separate bootstrap pipeline owned by the platform team.

**Q30. What is the difference between termination protection, a stack policy and DeletionPolicy?**
> Termination protection stops the whole stack from being deleted. A stack policy stops chosen resources from being replaced or deleted during a stack update. `DeletionPolicy: Retain` keeps a resource, such as a table or bucket, when its stack is deleted. We use termination protection on prod stacks and Retain on stateful resources.

**Q31. How do you prove a least-privilege change worked?**
> With the IAM policy simulator: `simulate-principal-policy` against the role, for the new actions and for the ones we removed. New actions return allowed, removed ones implicitDeny, and anything we never granted, such as `iam:CreateRole`, stays denied. It's read-only, so it's safe to run any time.

**Q32. Do you need a VPC endpoint for every AWS service?**
> For every service called from inside the VPC, yes: one interface endpoint per service, and ECR needs two. But one endpoint serves every workload in the VPC, you only create them for services you actually call, and anything running outside the VPC needs none. S3 and DynamoDB use free gateway endpoints instead. Each interface endpoint is billed per Availability Zone, so dev uses one zone and production two.

**Q33. How does your pipeline stop a deployment from deleting resources by accident?**
> Every deploy reads its change set first. If anything would be removed or replaced, the job stops without applying and lists those resources. A maintainer can approve by rerunning with `ALLOW_DESTRUCTIVE_CHANGES=true`, which applies to that run only and is logged with their name. Plans that only add or modify in place go straight through. We used it to switch off VPC endpoints, and it would block an accidental VPC replacement.

**Q34. What is drift and how did you find and fix it?**
> Drift is when real resources no longer match what CloudFormation deployed, usually because someone changed them by hand. Someone deleted two gateway endpoints in the console; the stack still listed them, so CloudFormation would never recreate them, and drift detection even reported the stack in sync. CloudTrail showed the console deletes. We fixed it through Git: one merge request removed them from the template so CloudFormation dropped its record, and a second added them back so it created fresh ones. The rule since then: never edit `pfp-*` resources by hand.

**Q35. How do you share CI/CD logic across many repositories without copy-paste?**
> A platform repository publishes reusable pipeline templates, and every repository includes them, pinned to a tag. Ours hold the CloudFormation deploy with its change-set safety check, the destroy job with confirmation and termination protection, a naming convention, and one template per environment. A product is six short jobs that only say their name. New template versions are tagged, and teams upgrade when they're ready. GitLab's CI/CD Components with typed inputs are the next step.

**Q36. How did you make sure refactoring the pipeline didn't change what it deploys?**
> We resolved the old and new pipelines the way GitLab merges `extends` and compared each job field by field: stack names, resource groups, rules, `needs`, scripts and variables were identical; only the environment names changed, on purpose. After merging, the first run was a no-change deployment, confirmed by CloudTrail and the stack's last-updated time.

**Q37. What is a permissions boundary and when do you use one?**
> An IAM policy attached to a role that sets the maximum it can ever do; the role's real permissions are the overlap of its own policy and the boundary. We use it when a pipeline is allowed to create roles: the pipeline may only create roles that carry the boundary, so even a mistaken template can't create an administrator. Ours allows project resources only and explicitly denies IAM, CloudTrail changes and key deletion.

**Q38. How do you let application teams create IAM roles safely?**
> Their CloudFormation execution role may call `iam:CreateRole` only with the condition `iam:PermissionsBoundary` equal to our boundary, only for role names with their prefix, and is denied removing the boundary. Their deploy role has no IAM permissions at all. I also scope names per environment so the pattern can't match the team's own pipeline roles.

**Q39. How do you scope permissions for resources with random IDs, like KMS keys or security groups?**
> With tags. Creating them requires a request tag such as `App=fraud`, and managing them requires the same resource tag, so a team can only touch keys and security groups it created. It's attribute-based access control.

**Q40. How do you check IAM policies before applying them?**
> IAM Access Analyzer `validate-policy` for errors, security warnings and redundancies, then the IAM policy simulator for concrete allow and deny cases, including what a role with a boundary can still do when its own policy allows everything. After applying, the same simulator runs against the real roles.

**Q41. What is a bootstrap stack and why is it applied by hand?**
> It's the small set of stacks that gives each pipeline its way into AWS: the GitLab OIDC trust, each team's deploy and execution roles, and the permissions boundary. A pipeline can't create its own way in, and if it could change these stacks it could give itself more power, so an administrator applies them from a reviewed change set. The templates still go through merge requests, the stacks have termination protection, and the boundary denies any change to them from workloads.

**Q42. What are the alternatives to OIDC for CI/CD access to AWS?**
> Long-lived IAM access keys in CI variables, which we avoid; self-hosted runners with an EC2 instance role or EKS Pod Identity, useful when jobs must run inside the network; IAM Roles Anywhere with certificates for on-premises machines; Vault issuing short-lived credentials; or AWS CodePipeline. OIDC gives the narrowest trust, one repository and one branch per role, with nothing stored and nothing to rotate.

**Q43. Your pipeline failed with `InsufficientCapabilitiesException`. What is it and how did you fix it for every team?**
> CloudFormation refuses a template that creates IAM resources until the deployer acknowledges it with `CAPABILITY_IAM`, or `CAPABILITY_NAMED_IAM` for fixed names. Our shared templates never sent it because the network creates no IAM. I added an optional `CAPABILITIES` variable and released it as a new tag, `ci-v2`; jobs that don't set it behave exactly as before, and teams upgrade when they're ready. The flag only acknowledges; the execution role and the permissions boundary still decide what can be created.

**Q44. A pipeline can't sign in to AWS with "Request ARN is invalid". How do you debug it?**
> It means the role ARN itself is malformed, before any permission check: usually hidden spaces, quotes or extra text in the CI variable. Reveal the value, compare it with the stack output, and paste a trimmed copy into a cleared box. If the next error is "Cross-account pass role", the account number in the execution role ARN doesn't match the account the job signed in to.

**Q45. How do you prove which identity deployed a stack?**
> CloudTrail: the `CreateChangeSet` event's `userIdentity` shows the assumed role and the session name, which our pipeline sets to the project and pipeline ID. For `fraud-base` it showed the fraud team's own deploy role, which proves each team deploys with its own scoped role.

**Q46. MSK Serverless rolled back with only "did not stabilize". How did you find the cause?**
> The job log and even the stack event only said the resource didn't stabilize, because the failing call wasn't made by CloudFormation directly. I searched CloudTrail around that time for `errorCode` on calls by our execution role and found `ec2:CreateVpcEndpoint` denied: MSK Serverless creates its endpoint with the caller's permissions. The request in CloudTrail also showed the tag MSK puts on it, which I then used to scope the fix.

**Q47. How do you let a service create a VPC endpoint without letting it touch other endpoints?**
> With tag conditions. Create is allowed only when the request carries `AWSMSKManaged=true`, tagging only during creation (`ec2:CreateAction`), security groups only if tagged with the team's `App`, and delete only on resources tagged `AWSMSKManaged=true`. The network's gateway endpoints don't carry that tag, so the role can neither create nor delete anything else. Access Analyzer and the policy simulator, including the cases that must be denied, proved it before it was applied.

**Q48. How do you stop an expensive resource from costing money when nobody uses it?**
> Put it in its own stack and make it on demand: a manual deploy job and a one-click destroy job, so creating and deleting are both recorded. Keep it separate from long-lived resources so deleting it is safe. Add a safety net: an account budget emailing at 50% and 100% actual and 100% forecast, and later a scheduled pipeline that destroys dev every night.

**Q49. Your fraud rules missed most of a card-testing burst. Why, and how did you fix it?**
> After the first payment of the burst was flagged REVIEW, the card's profile learned the fraudster's new device, so the next payments looked normal. A profile should describe confirmed normal behaviour, so only approved payments update it now; flagged ones only count toward velocity. Detection on the simulator went from 63 to 100 percent with no false alarms.

**Q50. How do you test a Lambda container image before it reaches AWS?**
> The AWS Lambda base images include a runtime interface emulator, so the container answers Lambda invocations locally. The pipeline builds the image, starts it, posts a sample MSK batch with three payments and one broken record, and requires three decisions and one rejection. A unit test uses the same sample file so the expected numbers can't drift. Only then does `main` push the image to ECR.

**Q51. Your new image has 24 high vulnerabilities but your code has none. What do you do?**
> Check where they are: all were OS packages in the AWS base image, which lags behind security releases. I added an OS upgrade to the Dockerfile; Amazon Linux 2023 locks updates to the image's release, so it needs `--releasever=latest`. The next scan was clean. I'd also block deploys on critical findings, use enhanced scanning to cover language packages, and rebuild regularly so patches arrive even without code changes.

**Q52. Why DynamoDB and not Aurora for the fraud decisions?**
> Every access is by one key: a decision by `payment_id`, a profile by `card_id`. That's a key-value pattern, and on-demand DynamoDB costs nothing when idle, scales per request and needs no connection pooling from Lambda. Aurora would add an hourly cluster, RDS Proxy for Lambda connections and schema migrations, for queries we don't run. History goes to S3 and is queried with Athena. If we needed joins and transactions across many tables, Aurora would be the right choice.

**Q53. Your Lambda role allows `kafka:GetBootstrapBrokers` on the cluster ARN, but the call is denied. Why?**
> That action has no resource type in IAM, so a statement scoped to a cluster never matches; it must be granted on `"*"`. It's read-only, and with IAM sign-in the addresses give no access by themselves. I check the AWS service authorization reference for any action that's denied despite a matching ARN, and I check the permissions boundary too, because both must allow it.

**Q54. A CloudFormation update rolled back with "Invalid rule description". What happened?**
> A security group rule description contained an apostrophe; EC2 accepts only letters, numbers, spaces and a few symbols there, and neither cfn-lint nor template validation checks it. The rollback left the stack exactly as before. I reworded it and added a unit test that checks every security group description in every template, proved by running it against the broken version.

**Q55. How does a Lambda read from MSK in a private subnet without NAT?**
> With an event source mapping. In the default on-demand mode, its pollers need Lambda and STS interface endpoints when there's no NAT. In provisioned mode, the pollers run with the cluster's own network setup, so the MSK security group must accept traffic from itself. I used one provisioned poller: about 19 cents an hour, no extra endpoints. The function's role needs the Kafka read actions, `DescribeClusterV2`, `GetBootstrapBrokers` and the network interface permissions.

**Q56. How do you make a retried Kafka batch safe?**
> Make every write idempotent. Each decision is stored under its `payment_id`, so a rewrite replaces the same item, and the S3 file name is a hash of the batch's Kafka positions, so the same batch produces the same file. A failed save raises an error so Kafka redelivers the batch, while one unreadable record is logged and skipped so it can't block the partition. The producer uses idempotent writes too.

**Q57. 1,000 payments produced 312 files in S3. Is that a problem?**
> At demo size, no; at scale, yes. Athena pays per file opened and per byte scanned, so many tiny files make queries slow and costly. Each small batch wrote one file per day it covered. Options: a longer batching window for bigger batches, Firehose to buffer into larger objects, or a daily compaction job into Parquet.

**Q58. Why did you use EKS for one small page?**
> To show Kubernetes, and I say that openly. For one internal page, ECS Fargate would be simpler and cheaper. EKS pays off with many services, teams that already use Kubernetes, or a need for its ecosystem. I kept the cost down by creating the cluster only for demos, about 28 cents an hour.

**Q59. How does your pod get AWS permissions without keys?**
> With EKS Pod Identity. An association links the namespace and service account to an IAM role, and an agent on the node gives the pod temporary credentials. The role can read two DynamoDB tables and decrypt their key, nothing else. I checked from inside the pod: it read 1,000 decisions, and a write was denied.

**Q60. The IAM policy simulator said "allowed", but AWS denied the call. How did you debug it?**
> I looked at the real request in CloudTrail. EKS was checking whether its node group service role existed. It didn't, so IAM evaluated the request against the role's name without a path, and my permission was limited by path. The simulator only tested the ARN I typed. I created the service-linked role once for the account instead of widening the pipeline's permission.

**Q61. Who can do what in your cluster?**
> Nobody is cluster admin, not even the role that created it. EKS access entries give the pipeline and one administrator edit rights in one namespace. The administrator can also view the rest of the dev cluster, without secrets. IAM conditions on the execution role enforce this, so a changed template can't grant more.

**Q62. How do you handle a bad Helm release?**
> The deploy job waits until the pod passes its health checks. If it doesn't, the job prints the pod's events and logs, rolls back to the last good revision, or removes a failed first install, and then fails so we notice. I tested each case on a local Kubernetes before using AWS.

**Q63. How did you test Kubernetes changes without paying for a cluster?**
> With k3s in Docker, on the same Kubernetes version as EKS. I ran the real pipeline script against it with a user that had only the pipeline's rights, in a namespace enforcing the restricted pod security standard. Only AWS-specific parts, Pod Identity and the private node, needed the real cluster.

**Q64. Why does your health check not test the database?**
> If it did, a short DynamoDB problem would make Kubernetes restart healthy pods and make things worse. The probe answers "is the web server alive". Database errors are shown on the page instead. The pipeline covers the gap: before the image is pushed, it draws the whole page with test data, because the health check stays green even when the page is broken.

**Q65. You ran out of free CI minutes. What did you do?**
> I registered a self-hosted GitLab runner on my own machine with the Docker executor and turned off the shared runners, keeping an override as a backup. Jobs still use OIDC, so no AWS keys are stored there. The trade-off is security: image builds need privileged mode, so the runner must only run trusted code, and I remove it before the repositories become public.

**Q66. Why does your pipeline fail when you turn the endpoints off?**
> On purpose. The deploy job reads the change set and stops if it would remove or replace anything. To continue, someone starts a new pipeline with an explicit variable, so the decision is recorded. A failed job is cheaper than a deleted resource nobody meant to delete.

**Q67. What is an AI agent, and how is it different from a chatbot?**
> A chatbot answers from one prompt. An agent works in a loop: the model chooses a tool, my code runs it and returns the result, and the model decides what to do next until it's finished. Mine investigates a flagged payment with four read-only lookups and ends by handing in a report.

**Q68. Why don't you let the AI approve or block payments?**
> Rules are fast, cheap, repeatable and easy to explain, so they decide in real time. A language model is slower, costs money per call and can be wrong. It's good at collecting facts and explaining them, so it helps the analyst, and a person makes the final decision.

**Q69. How do you protect the agent from prompt injection?**
> I assume the model can be tricked, so the limits are outside the prompt. The tools take no card or payment ID, so it can only read the one case. The IAM role can write only the report fields. The report is checked in code, and the portal escapes everything it shows. The prompt also says that payment text is data, but that's the weakest layer.

**Q70. How do you stop an agent from making things up?**
> Every finding must name the lookup it came from, and code refuses a report that names one that never ran. That proves the source, not that the sentence is right, so I also compared reports with the data. I found small slips, such as a wrong count, which is one reason a person decides.

**Q71. Tell me about a time your AI gave a wrong answer.**
> A $4.49 payment was judged likely legitimate. It was really the first of seven tiny payments, a thief testing a stolen card. The agent could only look back in time, and nothing had happened yet. I added a lookup for the next 24 hours, and it was right three times out of three. The model wasn't the problem; the data I gave it was.

**Q72. You changed the prompt and it still made the mistake. What then?**
> A report mixed two averages. I tried clearer wording and clearer field names, and it didn't help. The real cause was that the profile included later payments. I rebuilt it as it was at the time of the payment, and the numbers matched the rule's in all 11 cases. Now I check the data before I change the prompt.

**Q73. How do you control the cost of an AI feature?**
> Only flagged payments are investigated, about 8 percent. Each one has limits on lookups, model calls and tokens, each run has a maximum number of payments, and a person starts it. I chose a small model and save the token counts with every report. It's about one cent per case.

**Q74. How does your Lambda call Claude without an API key?**
> Through Amazon Bedrock with its IAM role. The role allows one model through one inference profile. The profile can route a request to several US regions, so the policy needs both the profile and the model in those regions, with a condition that the model may only be called through that profile.

**Q75. How would you test this agent before real use?**
> With a fixed set of cases where I know the answer, including normal payments that were flagged by mistake. I'd measure how often it misses fraud and how often it accuses an innocent customer, and run the set again after every change to the prompt, tools or model. So far it has only seen injected fraud, so I don't claim an accuracy number.
