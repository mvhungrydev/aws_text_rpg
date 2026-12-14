# 03 — Technical Design

## Architecture diagram

```
                              ┌─────────────────────┐
                              │   Player (browser)   │
                              │  responsive web app  │
                              └──────────┬───────────┘
                                         │ HTTPS
                                         ▼
                              ┌─────────────────────┐
                              │   Amazon Cognito     │
                              │  User Pool (auth)    │
                              │  + Google IdP (now;   │
                              │    Amazon/Facebook/   │
                              │    GitHub/Discord     │
                              │    deferred)           │
                              └──────────┬───────────┘
                                         │ JWT
                                         ▼
                              ┌─────────────────────┐
                              │  API Gateway (HTTP)  │
                              │  usage-plan throttle │
                              └──────────┬───────────┘
                                         │
                                         ▼
                              ┌─────────────────────┐
                              │  Lambda: game-engine  │
                              │  (container image)    │
                              │  trait-driven NPC      │
                              │  decision function     │
                              └───┬───────┬───────┬───┘
                                  │       │       │
                     ┌────────────┘       │       └────────────┐
                     ▼                    ▼                    ▼
          ┌─────────────────┐  ┌──────────────────┐  ┌──────────────────┐
          │   DynamoDB       │  │  Bedrock          │  │  Amazon SES       │
          │ Players/Ghosts/  │  │  (Nova Micro,     │  │  (verification &  │
          │ RunState/        │  │  death narration   │  │  transactional     │
          │ Telemetry/       │  │  only, budget-      │  │  email)            │
          │ BudgetCounters   │  │  gated)             │  │                    │
          └─────────────────┘  └──────────────────┘  └──────────────────┘
                     │
                     ▼
          ┌─────────────────────────────┐
          │ AWS X-Ray + CloudWatch        │
          │ (tracing + live cost          │
          │  dashboard reading            │
          │  BudgetCounters)              │
          └─────────────────────────────┘

          ┌─────────────────────────────┐
          │ AWS Budgets Action            │
          │ (backstop: Deny policy on     │
          │  Lambda role at threshold)    │
          └─────────────────────────────┘

Local development: Lambda's LLM calls route to a local Ollama server instead
of Bedrock, selected by an environment variable — no AWS credentials needed
for day-to-day dev (see "LLM provider abstraction" below).
```

## Data flow

1. Player signs up (email/password or Google SSO — the only IdP in the current build scope, per `Decisions.md` #10) via Cognito; Cognito sends a verification link through its email flow (or SES, see `03-infrastructure-spec.md`).
2. Verified player logs in; the web client receives a JWT and calls the API Gateway-fronted `game-engine` Lambda for all subsequent actions.
3. First launch: Lambda returns the ghost-recruitment notice + research opt-in prompt, then character creation (class, talent, trait budget, name/appearance — name checked against the blocklist server-side before being persisted).
4. Lambda builds the pub: reads up to 15 ghosts from the `Ghosts` table plus seeded generated NPCs to fill to 22, applying the 3 continuity exceptions from a prior `RunState` if one exists.
5. Player forms a party and the leader vote resolves numerically (NPC affinity + preference, no LLM call).
6. Each subsequent action (room choice, combat round, pub incident roll, NPC debate) is resolved by the deterministic decision function in the Lambda, reading/writing `RunState` in DynamoDB. Heat accumulates per the rules in `Game_Mechanics.md`.
7. On a death (NPC or player): Lambda checks the `BudgetCounters` table. Under ceiling → calls the LLM provider (Bedrock in deployed envs, Ollama in local dev) for the narrated death scene and increments the counter. Over ceiling → serves the templated fallback instead.
8. On player death: `RunState` is snapshotted into a new `Ghosts` record (frozen traits, cause-of-death code, author's player ID hidden from their own future pub queries), then `RunState` is cleared for a new run.
9. If the player opted in, each logged decision writes a `Telemetry` event (pseudonymous player ID, run ID, tick, event type, NPC ID/kind, experiment conditions).
10. End of run (death or quit): the skippable survey is served; answers are written to `Telemetry` only for opted-in players.
11. CloudWatch/X-Ray trace the whole request path; the cost dashboard reads `BudgetCounters` directly to show live spend vs. ceiling.

## Attachment telemetry event table

*(This project has no security "detection rules" to document — this table adapts that slot to the comparable artifact for this project: the attachment-telemetry event schema, which is the thing downstream analysis actually keys off. Full definitions in `Game_Mechanics.md`, "Attachment telemetry.")*

| Event | Data source | Description | Logged only if |
|---|---|---|---|
| Costly sacrifice | `game-engine` decision handler | Going back for a downed NPC, spending health/loot/certs on one, protecting one in a fight | Player opted in |
| Death response | Death sequence handler | Player's chosen reaction (mourn, bury, loot) and subsequent behavior | Player opted in |
| Dissent follow | Party conflict ladder | Whether the player goes with an NPC who splits off alone | Player opted in |
| Engagement | Conversation handler | Optional conversations started, time spent talking to a specific NPC | Player opted in |
| Party loyalty | Party formation handler | Re-forming the same party after a retreat, or re-recruiting a lost NPC | Player opted in |
| Survey response | Post-run survey handler | Enjoyment rating, attachment target/strength, reasons, free text | Player opted in |

## Severity rationale

Not applicable — see `01-business-requirements.md`, Severity definitions. There is no alerting/finding severity in this project; the closest analogue (in-game injury degradation and incident outcomes) is defined mechanically in `Game_Mechanics.md`, not as a severity taxonomy.

## Lambda / compute spec

- **Packaging:** container image (not zip), pushed to ECR. Chosen specifically so the CI/CD container-scan stage (trivy) and the ECR lifecycle policy are real, not a no-op — see `Decisions.md` #6.
- **Base image:** `public.ecr.aws/lambda/python:3.13` (official AWS Lambda Python base image).
- **Entry point:** `app.handler` — a single Lambda handles all game API routes (auth is handled by Cognito directly, not by this Lambda).
- **Directory structure:**
  ```
  game-engine/
  ├── app.py                  # Lambda entry point, routes by path/method
  ├── decision_engine/
  │   ├── traits.py           # trait model, scoring, softmax selection
  │   ├── encounter.py        # fight/flee/protect resolution
  │   ├── party.py            # leader vote, debate, loot split
  │   └── heat.py             # Heat accumulation and tier thresholds
  ├── narration/
  │   ├── provider.py         # LLMProvider interface
  │   ├── bedrock_provider.py # Bedrock Nova Micro implementation
  │   ├── ollama_provider.py  # local-dev implementation
  │   └── templates.py        # fallback template lines
  ├── data/
  │   ├── players.py          # Players table access
  │   ├── ghosts.py           # Ghosts table access
  │   ├── run_state.py        # RunState table access
  │   ├── telemetry.py        # Telemetry table access
  │   └── budget.py           # BudgetCounters table access, the cost gate
  ├── requirements.txt
  └── Dockerfile
  ```
- **Dependencies:** `boto3` (DynamoDB, Bedrock), `requests` (Ollama HTTP calls in local dev only — not imported in the deployed image's hot path, but present for local parity).

### LLM provider abstraction

A single interface decouples the game engine from which LLM backend is live:

```python
class LLMProvider:
    def narrate_death(self, npc_traits, cause, shared_history) -> str: ...
```

`BedrockProvider` calls `bedrock-runtime:InvokeModel` against Nova Micro. `OllamaProvider` calls a local Ollama HTTP endpoint. Selection is by an environment variable (`LLM_PROVIDER=bedrock|ollama`), read once at Lambda cold start (or at test-fixture setup locally) — nothing else in the codebase needs to know which one is active. The budget gate (`data/budget.py`) wraps *any* provider identically, so cost control doesn't depend on which backend is selected.

## IAM permissions

Least-privilege policy for the `game-engine` Lambda execution role (every wildcard commented):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "BedrockInvokeDeathNarrationOnly",
      "Effect": "Allow",
      "Action": "bedrock:InvokeModel",
      "Resource": "arn:aws:bedrock:*::foundation-model/amazon.nova-micro-v1:0"
      // No wildcard on the model ARN: scoped to the one model this
      // project is budgeted and tuned for. A different model requires
      // a deliberate policy change, not an accidental cost surprise.
    },
    {
      "Sid": "DynamoDBScopedToProjectTables",
      "Effect": "Allow",
      "Action": [
        "dynamodb:GetItem",
        "dynamodb:PutItem",
        "dynamodb:UpdateItem",
        "dynamodb:Query"
      ],
      "Resource": "arn:aws:dynamodb:*:*:table/hollowmere-*"
      // Wildcard is on the table *name prefix*, not the action or account:
      // every table this project owns is named hollowmere-<purpose>, so this
      // scopes to "every table this project owns," not "every table in the
      // account."
    },
    {
      "Sid": "SESSendVerificationAndTransactionalOnly",
      "Effect": "Allow",
      "Action": "ses:SendEmail",
      "Resource": "arn:aws:ses:*:*:identity/hollowmere.example"
      // Scoped to the one verified sending identity for this project.
    },
    {
      "Sid": "XRayTracingWrite",
      "Effect": "Allow",
      "Action": [
        "xray:PutTraceSegments",
        "xray:PutTelemetryRecords"
      ],
      "Resource": "*"
      // X-Ray's write APIs do not support resource-level scoping; this is
      // the AWS-documented minimum and is write-only (no read/query access).
    }
  ]
}
```

## Output / report format

**Death narration output** (from any `LLMProvider`, or the templated fallback):
```json
{
  "npc_id": "string",
  "cause": "poison | ogre | party_conflict | pub_collapse | ...",
  "narration": "1-3 sentences of prose",
  "source": "bedrock | ollama | template_fallback"
}
```

**Ghost record** (written to the `Ghosts` table on death — schema matches `Game_Mechanics.md`, "Ghosts"):
```json
{
  "ghost_id": "string",
  "author_player_id": "string (hidden from this player's own pub queries)",
  "class": "knight | mage | archer | swordsman | monk | barbarian",
  "gender": "male | female",
  "display_name": "string, filtered",
  "traits": { "courage": -1.0, "loyalty": 1.0, "greed": 0.0, "temper": 0.0, "trust": 0.0, "sociability": 0.0 },
  "talent": "string",
  "cause_of_death_code": "string",
  "created_at": "ISO 8601"
}
```

**End-of-run survey response** (written to `Telemetry` only if opted in):
```json
{
  "run_id": "string",
  "enjoyment": 1,
  "attachment_target": "npc_id | mike_v | none",
  "attachment_strength": 1,
  "reasons": ["saved_me", "died", "funny"],
  "free_text": "string, private to designers, never shown to other players or the narrator"
}
```
