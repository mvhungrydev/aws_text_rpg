# 05 — CI/CD Pipeline Spec

## Overview

```
PR flow (on pull_request):
  push → gitleaks → bandit → checkov → trivy → terraform plan (dev) → (all must pass to merge)

Merge flow (on push to main):
  merge → gitleaks → bandit → checkov → trivy →
          docker build + push (ECR) → terraform apply (prod)
```

## Tooling decision: GitHub Actions

| Platform | Cost at this scale | Complexity | Fit |
|---|---|---|---|
| **GitHub Actions** | Free for public repositories (unlimited minutes on standard runners) | Low — config lives beside the code, no separate service to run | Best fit: this is a public portfolio repo, so GitHub Actions costs literally nothing and needs no separate account/tool. |
| CircleCI | Free tier capped at a limited number of credits/month | Medium | Viable, but adds a second platform/account for no benefit here. |
| GitLab CI | Free tier available, but repo would need to live on GitLab or be mirrored | Medium | Only worth it if the repo itself were hosted on GitLab. |

**When the alternative is better:** if this were a private repo needing more free minutes than GitHub Actions' private-repo allowance, or the team already standardized on GitLab/CircleCI elsewhere, those would win instead. Neither applies to a solo public portfolio project.

## Pipeline triggers

| Event | Jobs triggered |
|---|---|
| `pull_request` to `main` | gitleaks, bandit, checkov, trivy, `terraform plan` (dev) |
| `push` to `main` (post-merge) | gitleaks, bandit, checkov, trivy, docker build + push, `terraform apply` (prod) |

## Pipeline stages

### Secret scanning — gitleaks
- **Purpose:** catch committed credentials before they reach history.
- **Failure behavior:** blocks the PR/merge; no override.
```yaml
- name: gitleaks
  uses: gitleaks/gitleaks-action@v2
  env:
    GITLEAKS_ENABLE_UPLOAD_ARTIFACT: false
```

### Python SAST — bandit
- **Purpose:** static analysis of `game-engine/` for common Python security issues.
- **Failure behavior:** blocks on medium+ severity findings.
```yaml
- name: bandit
  run: |
    pip install bandit
    bandit -r game-engine/ -ll
```

### IaC security scan — checkov
- **Purpose:** scan `infra/` Terraform for misconfigurations (overly permissive IAM, unencrypted resources, etc.).
- **Failure behavior:** blocks on high+ severity findings.
```yaml
- name: checkov
  uses: bridgecrewio/checkov-action@master
  with:
    directory: infra/
```

### Container scan — trivy
- **Purpose:** scan the `game-engine` container image for OS/dependency vulnerabilities before it reaches ECR.
- **Failure behavior:** blocks on high/critical severity.
```yaml
- name: Build image for scan
  run: docker build -t hollowmere-game-engine:ci game-engine/
- name: trivy
  uses: aquasecurity/trivy-action@master
  with:
    image-ref: hollowmere-game-engine:ci
    severity: HIGH,CRITICAL
    exit-code: 1
```

### Terraform plan (PR only)
- **Purpose:** show the infra diff on every PR touching `infra/`, reviewed before merge.
- **Failure behavior:** blocks if `terraform plan` errors; the plan output itself is posted as a PR comment for human review, not auto-applied.
```yaml
- name: terraform plan
  working-directory: infra/envs/dev
  run: |
    terraform init
    terraform plan -no-color
```

### Docker build + push (merge only)
- **Purpose:** build the scanned image and push the approved tag to ECR.
- **Failure behavior:** blocks `terraform apply` if the push fails.
```yaml
- name: Configure AWS credentials (OIDC)
  uses: aws-actions/configure-aws-credentials@v4
  with:
    role-to-assume: arn:aws:iam::<account_id>:role/hollowmere-ci-deploy
    aws-region: us-east-1
- name: Build, tag, push
  run: |
    aws ecr get-login-password | docker login --username AWS --password-stdin <account_id>.dkr.ecr.us-east-1.amazonaws.com
    docker build -t <account_id>.dkr.ecr.us-east-1.amazonaws.com/hollowmere-game-engine:${{ github.sha }} game-engine/
    docker push <account_id>.dkr.ecr.us-east-1.amazonaws.com/hollowmere-game-engine:${{ github.sha }}
```

### Terraform apply (merge only)
- **Purpose:** apply the reviewed, planned infra change to prod.
- **Failure behavior:** blocks the workflow; prod stays on the last successful apply.
```yaml
- name: terraform apply
  working-directory: infra/envs/prod
  run: |
    terraform init
    terraform apply -auto-approve -var="image_tag=${{ github.sha }}"
```

## GitHub OIDC authentication

GitHub Actions authenticates to AWS via OIDC — no long-lived AWS access keys are stored as GitHub secrets. GitHub issues a short-lived OIDC token to the workflow run; AWS IAM trusts that token (scoped to this specific repo/branch) and hands back temporary credentials for the `hollowmere-ci-deploy` role.

**Trust policy (on the `hollowmere-ci-deploy` IAM role):**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Federated": "arn:aws:iam::<account_id>:oidc-provider/token.actions.githubusercontent.com" },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": { "token.actions.githubusercontent.com:aud": "sts.amazonaws.com" },
        "StringLike": { "token.actions.githubusercontent.com:sub": "repo:<github_org>/aws_text_rpg:ref:refs/heads/main" }
        // Scoped to pushes on main specifically — a PR from a fork cannot
        // assume this role, only a merge to main can.
      }
    }
  ]
}
```

**CI/CD role permissions** (least privilege, scoped to deploy actions only):
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ECRPushToThisRepoOnly",
      "Effect": "Allow",
      "Action": ["ecr:GetAuthorizationToken", "ecr:BatchCheckLayerAvailability", "ecr:PutImage", "ecr:InitiateLayerUpload", "ecr:UploadLayerPart", "ecr:CompleteLayerUpload"],
      "Resource": "arn:aws:ecr:*:*:repository/hollowmere-game-engine"
    },
    {
      "Sid": "TerraformApplyScopedResources",
      "Effect": "Allow",
      "Action": ["lambda:UpdateFunctionCode", "lambda:UpdateFunctionConfiguration"],
      "Resource": "arn:aws:lambda:*:*:function:hollowmere-game-engine"
      // Deliberately narrow: the deploy role can update the one function
      // this project owns, not create/delete arbitrary Lambdas.
    }
  ]
}
```

## Branch protection rules

`main` requires, before merge:
- gitleaks, bandit, checkov, and trivy all passing.
- `terraform plan` completing without error (reviewed in the PR, not auto-applied).
- At least one approving review (even on a solo project, this keeps the habit and the audit trail honest).
- No force-push, no direct push to `main`.

## Full workflow YAML

```yaml
name: ci

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

permissions:
  id-token: write   # required for OIDC
  contents: read

jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: gitleaks
        uses: gitleaks/gitleaks-action@v2
      - name: bandit
        run: |
          pip install bandit
          bandit -r game-engine/ -ll
      - name: checkov
        uses: bridgecrewio/checkov-action@master
        with:
          directory: infra/
      - name: Build image for scan
        run: docker build -t hollowmere-game-engine:ci game-engine/
      - name: trivy
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: hollowmere-game-engine:ci
          severity: HIGH,CRITICAL
          exit-code: 1

  plan:
    if: github.event_name == 'pull_request'
    needs: scan
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3
      - name: terraform plan
        working-directory: infra/envs/dev
        run: |
          terraform init
          terraform plan -no-color

  deploy:
    if: github.event_name == 'push'
    needs: scan
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::<account_id>:role/hollowmere-ci-deploy
          aws-region: us-east-1
      - name: Build, tag, push
        run: |
          aws ecr get-login-password | docker login --username AWS --password-stdin <account_id>.dkr.ecr.us-east-1.amazonaws.com
          docker build -t <account_id>.dkr.ecr.us-east-1.amazonaws.com/hollowmere-game-engine:${{ github.sha }} game-engine/
          docker push <account_id>.dkr.ecr.us-east-1.amazonaws.com/hollowmere-game-engine:${{ github.sha }}
      - uses: hashicorp/setup-terraform@v3
      - name: terraform apply
        working-directory: infra/envs/prod
        run: |
          terraform init
          terraform apply -auto-approve -var="image_tag=${{ github.sha }}"
```
