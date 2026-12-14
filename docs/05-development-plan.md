# 06 — Development Plan

This is a living document — update it whenever the plan changes, per the project's key rules. Phase 1 stories are procedural scaffolding and don't need the full Background/Test/Implementation depth; every Phase 2+ story does, so a future conversation can pick up any story cold.

## Phase 1 — Scaffold (procedural)

1. Create `infra/modules/{auth,data,api,email,observability,budget}/` with empty `main.tf` / `variables.tf` / `outputs.tf` per module.
2. Create `infra/envs/{dev,prod}/` with `main.tf`, `backend.tf`, `terraform.tfvars.example`.
3. Create `game-engine/` directory tree per `02-technical-design.md`'s Lambda spec, with empty files.
4. Create `.github/workflows/ci.yml` matching `04-cicd-pipeline-spec.md`.
5. Create `tests/` tree per `06-pytest-guide.md`.
6. Initialize `pytest.ini`, `conftest.py` (empty fixtures to fill in Phase 2), `requirements.txt`, `requirements-dev.txt`.
7. `terraform init` in `envs/dev` to confirm the module wiring is at least syntactically valid (no resources with real config yet).

## Phase 2+ — Stories

### Story: Seeded pub roster generation

**Background**
- The pub needs up to 22 NPCs where "random each run" actually means "which seeds appear," not "regenerate traits from nothing" — a seed must deterministically reproduce the same class, appearance, and six trait values every time it's drawn (`Game_Mechanics.md`, "Memory reset and familiarity echo"). This is the mechanism that makes familiarity-echo possible: the *same* seed resurfacing is what lets the narrator say "this one seems familiar."
- Python's `random.Random(seed)` gives a reproducible stream from an integer or hashable seed — use the NPC's seed value (not the system random generator) to generate its traits/appearance, and a *separate* unseeded roll for the small per-run mood variance so repeated encounters aren't bit-for-bit identical.
- No AWS API is involved in generation itself; the only AWS-adjacent piece is reading how many of the roster are ghosts vs. generated (a `Ghosts` table query) and the generated-NPC seed pool, which can be a static list bundled with the Lambda image rather than a DynamoDB table (seeds aren't secret or mutable, so there's no reason to pay a DynamoDB read for them).

**Test**
- `test_same_seed_produces_same_traits`: generating from the same seed twice yields identical class, appearance, and base trait values — this is the whole point of the mechanic, so it's the one test that must never be allowed to regress.
- `test_mood_variance_differs_across_runs`: generating from the same seed twice with different run-level randomness produces a small, bounded trait *delta*, not identical values and not a wild swing — checks the variance is actually bounded, not just "different."
- `test_ghost_count_respects_cap`: feeding a `Ghosts` query result of N ghosts returns `min(N, 15)` ghosts in the roster, with generated NPCs filling the remainder to 22 — boundary condition at N=0, N=15, N=22+.
- `test_generated_npc_excludes_authors_own_ghosts`: a ghost authored by the requesting player never appears in that player's own roster, even if it would otherwise be selected — this is a privacy/design rule (`Game_Mechanics.md`, "Ghosts"), not just a nice-to-have, so it needs its own explicit test rather than relying on the query layer alone.

**Implementation**
1. Query `hollowmere-ghosts` via the `author_player_id` GSI with `author_player_id != current_player_id` (DynamoDB doesn't support `!=` directly in a `Query` — this needs either a `FilterExpression` after a broader query, or restructuring the GSI; decide and document which once building this, since it affects read cost).
2. Roll the ghost count for this visit (random int, capped at 15, capped at however many ghosts actually exist).
3. Select that many ghosts; for each, deserialize its frozen traits directly — no seed regeneration needed since a ghost's traits are already frozen data, not derived.
4. Fill the remainder to 22 from the static generated-NPC seed pool, using `random.Random(seed).uniform(-1, 1)` per trait axis, then add the small unseeded mood-variance delta on top.
5. Apply the three continuity exceptions (survivors stay, mourning reactions, Mike V never rebuilt) by reading the player's current `RunState` before finalizing the roster.

---

### Story: LLM budget gate

**Background**
- This is the mechanism that actually guarantees "near-zero to zero" cost under public traffic (`Decisions.md` #4) — not an estimate, a hard gate checked before every Bedrock/Ollama call.
- DynamoDB's `UpdateItem` with a `ConditionExpression` gives an atomic "increment, but only if the result would stay under the ceiling" operation in one call — this matters because under concurrent requests (two players dying at the same moment), a naive read-then-write would race and could let both through even when only one fits under budget.
- Moto mocks DynamoDB's conditional-write behavior correctly, including raising `ConditionalCheckFailedException` when the condition fails — so this can be fully tested with `@mock_aws`, no botocore patching needed for this story specifically.

**Test**
- `test_call_allowed_under_ceiling`: a counter well under its ceiling allows the call and increments the counter by the token/request cost.
- `test_call_denied_at_ceiling`: a counter already at its ceiling denies the call and does *not* increment further — this is the one that actually proves the guarantee; it must be adversarially checked (try to push just one more through).
- `test_concurrent_calls_do_not_double_spend`: two near-simultaneous calls when only one fits under the remaining budget — exactly one succeeds, the other is denied. This is the boundary condition that justifies using a conditional update instead of read-then-write, so the test should simulate the race, not just call the function twice sequentially (which wouldn't actually exercise the race).
- `test_daily_and_monthly_ceilings_both_enforced`: a call allowed by the daily ceiling but blocked by the monthly one is still denied — checks both conditions are actually ANDed, not just the first one checked.

**Implementation**
1. Read the current `period` row's `tokens_used`/`requests_used` isn't strictly necessary before the write — go straight to a conditional `UpdateItem`: `SET tokens_used = tokens_used + :cost` with `ConditionExpression: tokens_used + :cost <= :ceiling`.
2. Catch `ConditionalCheckFailedException` specifically — that's the "over budget" signal, not a generic error to retry.
3. Do this for both the daily-period row and the monthly-period row; both must succeed for the call to proceed (if the daily write succeeds but the monthly one fails, roll back the daily increment — a second conditional update subtracting the cost back out).
4. Only after both gates pass does the caller invoke the actual `LLMProvider`.
5. Ceilings themselves are read from SSM (`/hollowmere/<env>/budget/daily-token-ceiling`) at cold start and cached for the Lambda's lifetime, not re-read on every call.

---

### Story: NPC decision function (trait-weighted softmax)

**Background**
- The core rule (`Game_Mechanics.md`, "NPC decision function"): each option gets a weighted-sum score from traits/situation/relationships, scores convert to probabilities via softmax at temperature 0.5, and the NPC picks by weighted random — not always the top-scoring option. This is deliberately *not* deterministic-argmax, so a test that only checks "the best option is chosen" will pass by accident most of the time and miss a broken softmax.
- Softmax needs numerical stability (subtract the max score before exponentiating) — without it, large score gaps can overflow `math.exp`, which is a real bug risk once trait/situation weights compound (e.g., a very bold NPC in a very dangerous situation).
- No AWS or external API involved at all — this is pure Python logic, which is exactly why it has zero LLM cost per decision (the entire point of the architecture).

**Test**
- `test_scores_to_probabilities_sum_to_one`: given a set of option scores, the resulting probability distribution sums to 1.0 (within floating-point tolerance) — the basic correctness check for the softmax implementation.
- `test_higher_score_wins_more_often_not_always`: over a large number of weighted-random draws (e.g. 10,000) with one option scored clearly higher, that option wins meaningfully more often than chance but not 100% of the time — this is the test that actually validates "likelier but not certain," using a statistical tolerance band rather than an exact count (seed the RNG for reproducibility).
- `test_extreme_score_gap_does_not_overflow`: feeding a pathologically large score gap doesn't raise an OverflowError and still returns a valid probability distribution — the numerical-stability boundary case.
- `test_matches_documented_first_test_numbers`: the doc itself records a first prototype result ("a brave and greedy NPC chose to fight about 95% of the time, a timid one fled about 73%") — once real trait/weight values are chosen, a test anchored to roughly those numbers (with a tolerance band) catches an accidental weight regression during refactors.

**Implementation**
1. For each option, compute `score = sum(trait_value * weight for trait_value, weight in option.factors)`.
2. Subtract `max(scores)` from every score before exponentiating (numerical stability), then `exp(score / temperature)` per option.
3. Normalize by the sum of exponentials to get the probability distribution.
4. Draw one option via `random.choices(options, weights=probabilities)`.
5. Log the chosen option and the full probability distribution to `Telemetry` if the player opted in (useful for later tuning, not just attachment research).

---

### Story: Death narration with LLM provider abstraction

**Background**
- This is the one place an LLM call happens at all. The budget gate (previous story) runs first; only if it passes does this story's code execute.
- Bedrock's `InvokeModel` takes a model-specific request body (Nova Micro's schema differs from Claude's) and returns a model-specific response body — the `BedrockProvider` is responsible for building/parsing Nova Micro's specific format, not a generic one.
- As of writing, moto's Bedrock support does not mock `bedrock-runtime:InvokeModel`'s actual inference behavior (it's a dynamic model response, not static AWS resource state) — this means `@mock_aws` alone is **not** sufficient for testing `BedrockProvider`. Tests instead patch the boto3 `bedrock-runtime` client's `invoke_model` method directly (`unittest.mock.patch.object` on the client instance, or patching `botocore.client.BaseClient._make_api_call` if patching the instance method proves awkward) to return a canned response body. Verify this against the moto version actually pinned in `requirements-dev.txt` before relying on it — moto's AWS service coverage changes between releases.
- `OllamaProvider` calls a local HTTP endpoint (`requests.post`), which needs no AWS mocking at all — it's tested with a regular HTTP mock (e.g. `responses` or `requests_mock`), separately from the Bedrock path.

**Test**
- `test_bedrock_provider_parses_response_body`: given a canned (patched) Nova Micro response, the provider extracts the narration text from the correct nested field — response-shape tests like this exist specifically because getting the nested-field path wrong is a common, silent bug (it returns *a* string, just the wrong one, e.g. a stop-reason instead of the text).
- `test_bedrock_provider_handles_malformed_response`: a response missing the expected field falls back to the templated line rather than raising — the fallback must trigger on bad data, not just on an exception from the network call.
- `test_ollama_provider_same_interface_contract`: `OllamaProvider.narrate_death(...)` returns the same shape (`02-technical-design.md`'s death-narration JSON) as `BedrockProvider` — this is what actually proves the abstraction works; if this test passes, swapping providers via the environment variable is safe.
- `test_template_fallback_used_when_provider_raises`: the provider raising any exception (timeout, malformed response, provider unreachable) results in the templated fallback being returned, never an unhandled error reaching the player mid-death-scene.

**Implementation**
1. `narration/provider.py` defines the `LLMProvider` abstract interface (one method: `narrate_death`).
2. `BedrockProvider.narrate_death` builds the Nova Micro request body (NPC traits, cause, shared history formatted into the prompt), calls `bedrock-runtime:InvokeModel`, parses the response body's generation field, returns the standard output shape.
3. `OllamaProvider.narrate_death` builds an equivalent prompt, POSTs to the local Ollama server's `/api/generate` endpoint, returns the same output shape.
4. `app.py`'s death-sequence handler selects the provider once (via `LLM_PROVIDER` env var) and wraps the call in a `try/except`, falling back to `narration/templates.py`'s cause-keyed template line on any failure.
5. The budget gate from the previous story wraps this entire call — if it denies, the templated fallback is used directly and the provider is never invoked.

---

### Story: Cognito sign-up with email verification and Google SSO

**Background**
- Current build scope is **Google SSO only** (`Decisions.md` #10) — Login with Amazon, Facebook, and GitHub/Discord are deferred. The Terraform `auth` module and the Cognito User Pool Client are built to make adding another `aws_cognito_identity_provider` block later a config-only change, not a rearchitecture — but only the Google IdP is actually provisioned and wired up in this story.
- Cognito User Pools handle email-link verification natively as part of the sign-up flow — the application code doesn't construct or send the email itself unless SES is chosen over Cognito's built-in sender (`Decisions.md` #10 leaves this open; default to Cognito's built-in sender first since it needs no extra setup and comfortably covers this project's volume).
- Google federated sign-in is configured as a Cognito Identity Provider on the User Pool, requiring a Google OAuth client ID/secret registered in the Google Cloud Console and the secret stored in SSM (`03-infrastructure-spec.md`) — the application code never sees this secret; Cognito's hosted OAuth flow handles the token exchange.
- Moto's `cognito-idp` mocking covers User Pool and User Pool Client CRUD reasonably well, but hosted-UI/social-IdP configuration and the actual OAuth redirect flow are not something a unit test can meaningfully exercise against moto — that part is verified manually against a real (dev) Cognito User Pool, not in the automated suite.

**Test**
- `test_user_pool_created_with_email_verification_required`: the Terraform-provisioned User Pool (checked via a `terraform plan`/`validate` assertion, not pytest) requires email verification before sign-in — this is an infra-config check, not application code, so it belongs in the Terraform test tooling rather than `pytest`, but is listed here so it isn't forgotten.
- `test_jwt_claims_parsed_correctly`: given a sample Cognito-issued JWT (a fixed, fixture-provided token, not a live one), the Lambda's auth-check middleware correctly extracts `sub` (the player ID) and rejects an expired or malformed token.
- `test_new_player_gets_ghost_notice_and_opt_in_prompt`: a player with no existing `Players` record is routed to the first-launch notice/opt-in flow before character creation, per FR2 — and a returning player is not shown it again.

**Implementation**
1. Terraform (`modules/auth`) provisions the User Pool with `auto_verified_attributes = ["email"]` and the Google Identity Provider, reading its client secret from SSM. The module is structured so Amazon/Facebook can be added later as additional provider blocks with no other change.
2. The web client uses Cognito's hosted UI (or Amplify's auth helpers) for sign-up/sign-in and the Google SSO redirect — this Lambda never handles credentials directly.
3. `app.py`'s auth middleware validates the incoming JWT's signature against Cognito's public JWKS (cached, not fetched on every request) and extracts `sub` as the player ID for all subsequent calls.
4. On a request from a `sub` with no `Players` record, the handler returns the first-launch notice + opt-in prompt instead of routing into character creation directly.

---

*(Further Phase 2+ stories — combat resolution, party conflict ladder, Heat accumulation, economy/spoils exchange, the end-of-run survey, the CloudWatch cost dashboard — follow this same Background/Test/Implementation template and get added here as they're picked up, per the project's key rule to keep this document current.)*
