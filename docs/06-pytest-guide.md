# 08 — Pytest Guide

## Entry point: `pytest.ini`

```ini
[pytest]
testpaths = tests
python_files = test_*.py
env =
    AWS_ACCESS_KEY_ID=testing
    AWS_SECRET_ACCESS_KEY=testing
    AWS_SECURITY_TOKEN=testing
    AWS_SESSION_TOKEN=testing
    AWS_DEFAULT_REGION=us-east-1
    LLM_PROVIDER=ollama
addopts = --cov=game-engine --cov-report=term-missing --cov-fail-under=80
```

- `testpaths = tests` — only collect under `tests/`, so stray scripts elsewhere never get picked up as test files.
- `python_files = test_*.py` — the naming convention every test file must follow.
- The `env` block (via `pytest-env`) sets **fake** AWS credentials before any test runs. This is required because `boto3` clients raise `NoCredentialsError` at construction time if no credentials are discoverable at all — moto intercepts the *calls*, not client construction, so a client still needs something, even fake, in its environment before moto's patching takes effect.
- `LLM_PROVIDER=ollama` as the test default means tests never accidentally try to reach Bedrock; Bedrock-path tests explicitly override this env var for their own scope (see Moto section below).
- `addopts` wires in coverage with an 80% floor — a build failing under that floor is a real signal, not a round-number formality, given this codebase is mostly pure-Python decision logic that's cheap to cover thoroughly.

## Test layout

```
tests/
├── conftest.py                  # shared fixtures (see below)
├── unit/
│   ├── test_decision_engine.py # softmax scoring, option selection
│   ├── test_heat.py            # Heat accumulation/decay/thresholds
│   ├── test_party.py           # leader vote, debate, loot split
│   └── test_roster.py          # seeded pub roster generation
├── integration/
│   ├── test_budget_gate.py     # DynamoDB conditional-write gate (moto)
│   ├── test_ghosts_table.py    # ghost write/query, author-exclusion (moto)
│   └── test_narration.py       # BedrockProvider (patched) + OllamaProvider (mocked HTTP)
└── fixtures/
    └── sample_jwt.json         # fixed Cognito-shaped JWT for auth middleware tests
```

Unit tests touch no AWS services at all (pure Python). Integration tests touch moto-mocked AWS services, or a patched/mocked LLM boundary — never real AWS, ever, in the test suite.

## `conftest.py`

Fixture dependency chain:

```
aws_credentials (session-scoped, autouse)
        │
        ▼
dynamodb_mock (function-scoped, @mock_aws)
        │
        ▼
hollowmere_tables (function-scoped: creates Players/Ghosts/RunState/
                    Telemetry/BudgetCounters tables inside the mock)
        │
        ▼
sample_player, sample_ghost, sample_run_state  (function-scoped, seed data)
```

- `aws_credentials`: sets the fake env vars (belt-and-suspenders alongside `pytest.ini`'s `env` block — some CI runners don't reliably apply `pytest-env` before fixture collection, so this fixture is the guaranteed fallback). Fake credentials are required for the same reason noted under `pytest.ini`: boto3 client construction fails without *something* present, even though moto never actually validates it.
- `dynamodb_mock`: wraps `@mock_aws` and yields nothing itself — it exists purely to guarantee ordering (see Moto section below) so every test that touches DynamoDB gets the mock active *before* any client is constructed.
- `hollowmere_tables`: depends on `dynamodb_mock`, creates all five project tables with their real key schemas (matching `03-infrastructure-spec.md` exactly, so a schema drift between Terraform and tests is caught by a test failing, not by a prod surprise).
- `sample_player` / `sample_ghost` / `sample_run_state`: depend on `hollowmere_tables`, insert one realistic row each so individual tests don't all hand-roll the same fixture data.

## Moto

Moto simulates AWS service APIs in-process — no network calls, no real AWS account needed, and tests run in milliseconds instead of seconds.

- **`@mock_aws` scope:** apply it at the fixture level (`dynamodb_mock` above), not per-test, so every test in a module shares one consistently-mocked environment rather than each test file reinventing the decorator placement.
- **Why moto must activate before boto3 clients are created:** moto works by patching the HTTP layer boto3/botocore uses underneath. A boto3 client constructed *before* `@mock_aws` is active has already bound to the real (unpatched) transport internals for its lifetime — creating the client inside the mocked context (i.e., only after the fixture that applies `@mock_aws` has run) is what makes the mock actually take effect. This is why `dynamodb_mock` exists as its own fixture layer rather than folding its logic into `hollowmere_tables` — it enforces the ordering explicitly.
- **Which services this project needs from moto, and what's actually covered:**
  - **DynamoDB** — fully supported, including conditional `UpdateItem` (used by the budget gate) and GSI queries (used by ghost author-exclusion). Safe to rely on `@mock_aws` alone here.
  - **Cognito (`cognito-idp`)** — User Pool / Client CRUD is reasonably covered; hosted-UI and social-IdP OAuth flows are not meaningfully testable against moto and are instead verified manually against a real dev User Pool (see `05-development-plan.md`, Cognito story).
  - **Bedrock Runtime (`bedrock-runtime:InvokeModel`)** — **not reliably mocked** by moto as of the version pinned in `requirements-dev.txt` (check this again if upgrading moto — service coverage changes between releases). This is exactly why the next section exists.

## Botocore patching (for `BedrockProvider`)

`mock_aws()` is insufficient here because Bedrock's inference response is dynamic model output, not static AWS resource state that moto can simulate generically — there's nothing for moto to "store" and hand back.

- **When to reach for this instead of `mock_aws`:** any time the AWS API being called returns a result that depends on something moto has no model of (an LLM's generated text, here). If moto's docs/changelog confirm full `bedrock-runtime` support in a future version, re-evaluate whether this patching is still necessary — don't assume today's gap is permanent.
- **Class-level patch vs. `patch.object`:** prefer `patch.object(provider.bedrock_client, "invoke_model", return_value=canned_response)` on the specific client instance the `BedrockProvider` under test holds, rather than patching the class globally — instance-level patching means two tests in the same module can supply different canned responses without interfering with each other, which a class-level patch makes awkward.
- **The full pattern:**

```python
from unittest.mock import patch

def test_bedrock_provider_parses_response_body():
    canned_response = {
        "body": json.dumps({"results": [{"outputText": "The torch flickers out."}]})
    }
    provider = BedrockProvider(model_id="amazon.nova-micro-v1:0")
    with patch.object(provider.bedrock_client, "invoke_model", return_value=canned_response):
        result = provider.narrate_death(npc_traits={...}, cause="poison", shared_history=[])
    assert result["narration"] == "The torch flickers out."
```

This isolates the test to "does `BedrockProvider` correctly build the request and parse the response" — the actual Bedrock service and its real cost are never involved.

## TDD workflow

**Red → Green → Refactor:**
1. **Red:** write the failing test first (e.g. `test_call_denied_at_ceiling`), run it, confirm it fails for the *expected* reason (missing implementation), not an unrelated error (import error, fixture misconfiguration).
2. **Green:** write the minimum implementation that makes it pass — resist adding the next story's logic early.
3. **Refactor:** clean up with the test suite green as the safety net; re-run after every change.

- **Run a single test:** `pytest tests/integration/test_budget_gate.py::test_call_denied_at_ceiling`
- **Run with coverage:** `pytest --cov=game-engine --cov-report=term-missing` (already the default via `addopts`, so plain `pytest` does this too — the explicit flags are for when you want a different report format, e.g. `--cov-report=html` for a browsable report locally).
- **Coverage threshold:** 80%, enforced by `--cov-fail-under=80` in `pytest.ini`. A failing threshold on a new story usually means either dead code or a missing test for a boundary condition flagged in `05-development-plan.md` — check which before lowering the threshold.
