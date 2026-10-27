# Deployment Guide: Step by Step

How this repository goes from CloudFormation code to real AWS resources. One step at a time: each step explains **what** we do, **why**, **how**, the **advantages**, common problems, and how to explain it in an interview.

| | |
|---|---|
| AWS region | `us-east-1` (N. Virginia) |
| Environments | dev, sit, preprod, prod |
| Deployment tool | AWS CloudFormation, run by GitLab CI/CD |

## Progress

| # | Step | Status |
|---|---|---|
| 1 | Check that your computer can talk to AWS | ✅ Done |
| 2 | Write the bootstrap template (GitLab OIDC provider + deploy role) | ✅ Done |
| 3 | Deploy the bootstrap stack once, from your computer | ⏳ Next |
| 4 | Add the deploy job to the pipeline | |
| 5 | Deploy the network product to dev | |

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

## Step 2: Write the bootstrap template (GitLab OIDC provider + deploy role)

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

### How the pipeline will use it (Step 4)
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

### Common problems (when deployed in Step 3)
| Problem | Cause |
|---|---|
| `requires capabilities: [CAPABILITY_NAMED_IAM]` | IAM resources need explicit acknowledgement; add `--capabilities CAPABILITY_NAMED_IAM` |
| `AccessDenied` creating the role or provider | The person deploying lacks IAM permissions (usually needs administrator access) |
| `EntityAlreadyExists` for the OIDC provider | An account can have only one provider per URL; reuse the existing one |
| Pipeline later gets `Not authorized to perform sts:AssumeRoleWithWebIdentity` | Trust policy does not match the project path, branch, or audience |

### Interview answer
> "GitLab authenticates to AWS with OIDC. A bootstrap CloudFormation stack, deployed once, creates the GitLab identity provider and two roles. The deploy role's trust policy only allows our project from the main branch, and it can only drive CloudFormation and pass a separate execution role to it. The execution role, usable only by CloudFormation, creates the resources with least-privilege permissions that grow product by product. Jobs exchange GitLab's short-lived token for one-hour AWS credentials, so no access keys are stored in GitLab."
