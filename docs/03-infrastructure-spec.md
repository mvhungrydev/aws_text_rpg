# 04 — Infrastructure Spec

## Terraform module structure

```
infra/
├── modules/
│   ├── auth/          # Cognito User Pool, App Client, IdPs (Google now; Amazon/Facebook deferred)
│   │   ├── main.tf     # all auth resources for this module's scope
│   │   ├── variables.tf
│   │   └── outputs.tf  # user_pool_id, client_id, cognito domain
│   ├── data/          # DynamoDB tables
│   │   ├── main.tf     # Players, Ghosts, RunState, Telemetry, BudgetCounters
│   │   ├── variables.tf
│   │   └── outputs.tf  # table names/ARNs
│   ├── api/           # API Gateway (HTTP API) + game-engine Lambda + ECR
│   │   ├── main.tf     # API Gateway, Lambda, ECR repo, IAM role/policy, usage plan
│   │   ├── variables.tf
│   │   └── outputs.tf  # api endpoint, lambda function name, ecr repo url
│   ├── email/         # SES identity + sending policy
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf  # (none)
│   ├── observability/ # X-Ray config + CloudWatch dashboard
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf  # dashboard_url
│   └── budget/        # AWS Budgets + Budget Action (deny policy backstop)
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf  # (none)
└── envs/
    ├── dev/
    │   ├── main.tf      # wires modules together, passes dev-sized variables
    │   ├── backend.tf   # local state
    │   └── terraform.tfvars        # gitignored; terraform.tfvars.example is committed
    └── prod/
        ├── main.tf      # wires the same modules, passes prod-sized variables
        ├── backend.tf   # S3 + DynamoDB lock
        └── terraform.tfvars        # gitignored
```

## How `envs/` works

Each module under `modules/` is reusable logic with no environment-specific values baked in. `envs/dev/main.tf` and `envs/prod/main.tf` both call the same modules, passing different variables (e.g., Cognito callback URLs, DynamoDB table name suffixes, budget ceilings) and wiring module outputs into each other (e.g., `module.data.players_table_arn` feeds `module.api`'s Lambda IAM policy). Promoting a change from dev to prod means applying the same module versions with prod's `terraform.tfvars`, not rewriting resources — all per-environment customization is values, never structure.

## Resource inventory

| Resource | Terraform type | Module | Notable config |
|---|---|---|---|
| Cognito User Pool | `aws_cognito_user_pool` | auth | Essentials tier, email verification required |
| Cognito User Pool Client | `aws_cognito_user_pool_client` | auth | OAuth flow for Google (current scope) |
| Cognito Identity Provider | `aws_cognito_identity_provider` (×1 now) | auth | Google only for now; Amazon/Facebook deferred — add as additional `aws_cognito_identity_provider` blocks later, no other change needed |
| `hollowmere-players` | `aws_dynamodb_table` | data | On-demand billing, PK `player_id` |
| `hollowmere-ghosts` | `aws_dynamodb_table` | data | On-demand billing, PK `ghost_id`, GSI on `author_player_id` |
| `hollowmere-run-state` | `aws_dynamodb_table` | data | On-demand billing, PK `run_id`, TTL on `expires_at` |
| `hollowmere-telemetry` | `aws_dynamodb_table` | data | On-demand billing, PK `run_id`, SK `tick`, TTL at 180 days |
| `hollowmere-budget-counters` | `aws_dynamodb_table` | data | On-demand billing, PK `period` (`YYYY-MM-DD` or `YYYY-MM`) |
| ECR repo `hollowmere-game-engine` | `aws_ecr_repository` | api | Immutable tags, lifecycle policy (expire untagged after 7 days) |
| Lambda `game-engine` | `aws_lambda_function` | api | Container image, least-privilege execution role |
| API Gateway HTTP API | `aws_apigatewayv2_api` | api | Usage plan throttling (rate/burst limits) |
| SES identity | `aws_ses_domain_identity` or `aws_ses_email_identity` | email | Verified sender for transactional/verification mail |
| CloudWatch Dashboard | `aws_cloudwatch_dashboard` | observability | Reads `hollowmere-budget-counters` via a custom metric or Lambda-published metric |
| AWS Budget | `aws_budgets_budget` | budget | Scoped to Bedrock spend |
| Budget Action | `aws_budgets_budget_action` | budget | Attaches Deny policy to Lambda role at 100% threshold |

## DynamoDB schema

| Table | Key schema | Notable attributes | TTL | Access pattern |
|---|---|---|---|---|
| `hollowmere-players` | PK `player_id` | `traits`, `talent`, `created_at` | none | Get/update by player_id on every action |
| `hollowmere-ghosts` | PK `ghost_id`; GSI `author_player_id` | `class`, `gender`, `display_name`, `traits`, `talent`, `cause_of_death_code` | none | Query pub roster excluding own-author ghosts via GSI |
| `hollowmere-run-state` | PK `run_id` | `pub_roster`, `party`, `heat`, `health`, `inventory` | `expires_at` (7 days idle) | Get/update once per player action |
| `hollowmere-telemetry` | PK `run_id`, SK `tick` | `event_type`, `npc_id`, `npc_kind`, `experiment_conditions` | `expires_at` (180 days, then aggregated) | Append-only writes, batch export for analysis |
| `hollowmere-budget-counters` | PK `period` | `tokens_used`, `requests_used`, `ceiling` | none | Read-then-conditional-update on every LLM call attempt |

## SSM parameter layout

| Path | Type | Description |
|---|---|---|
| `/hollowmere/<env>/cognito/google-client-secret` | SecureString | Google OAuth client secret for Cognito IdP (current build scope) |
| `/hollowmere/<env>/cognito/amazon-client-secret` | SecureString | Login with Amazon client secret — **deferred**, not provisioned yet |
| `/hollowmere/<env>/cognito/facebook-client-secret` | SecureString | Facebook client secret — **deferred**, not provisioned yet |
| `/hollowmere/<env>/budget/daily-token-ceiling` | String | Daily LLM token ceiling read by the budget gate |
| `/hollowmere/<env>/budget/monthly-token-ceiling` | String | Monthly LLM token ceiling |

## ECR config

| Setting | Value | Why |
|---|---|---|
| Repository name | `hollowmere-game-engine` | One repo for the single Lambda image |
| Tag mutability | Immutable | Each deploy gets a distinct tag; prevents silently overwriting a scanned, approved image |
| Lifecycle policy | Expire untagged images after 7 days | Keeps storage near-zero without losing the currently-deployed tagged image |

## Key Terraform variables

| Variable | Type | Default | Description |
|---|---|---|---|
| `environment` | string | — | `dev` or `prod`, passed from `envs/<env>` |
| `cognito_callback_urls` | list(string) | — | Allowed OAuth redirect URIs, differs per env |
| `bedrock_model_id` | string | `amazon.nova-micro-v1:0` | The single model the Lambda's IAM policy is scoped to |
| `daily_token_ceiling` | number | tuning value | Passed into the budget module and SSM |
| `monthly_token_ceiling` | number | tuning value | Passed into the budget module and SSM |
| `api_throttle_rate` | number | tuning value | API Gateway usage plan requests/sec |
| `api_throttle_burst` | number | tuning value | API Gateway usage plan burst capacity |

## Terraform state strategy

- **Dev:** local state (`envs/dev/backend.tf` uses the `local` backend) — single-maintainer, no need for remote locking yet.
- **Prod:** S3 backend with DynamoDB locking.

```hcl
# envs/prod/backend.tf
terraform {
  backend "s3" {
    bucket         = "hollowmere-tfstate-prod"
    key            = "prod/terraform.tfstate"
    region         = "us-east-1"
    dynamodb_table = "hollowmere-tfstate-lock"
    encrypt        = true
  }
}
```
