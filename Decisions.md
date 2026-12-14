# Decisions

Running log of architecture/project decisions, in the order they were made. Each entry: what was decided, why, and what alternatives were ruled out.

---

## 1. Exposure level: public link

**Decision:** The game will be reachable via a public, shareable link — anyone with the URL can play.

**Why:** The core value of the project is a social experiment on player attachment to party members; a public link lets it actually be shared and tested, rather than only run manually.

**Consequence:** Highest cost-risk tier. Every downstream cost decision assumes anonymous/stranger traffic, not a trusted small group.

---

## 2. LLM path: AWS Bedrock (not direct Anthropic API)

**Decision:** NPC dialogue and narration are generated via AWS Bedrock, called from the app's Lambda execution role.

**Why:**
- No API key/secret lives in a publicly-reachable code path. Bedrock auth rides the Lambda's IAM role — nothing to leak.
- Everything (compute, LLM spend, billing alerts) stays inside one AWS account/bill, which is simpler to monitor and cap.

**Alternative considered:** Direct Anthropic API. Ruled out for a public-facing app specifically because it requires managing a bearer secret outside AWS's IAM boundary — not worth the risk for the token-cost difference at this scale.

---

## 3. Model: Amazon Nova Micro (default), Claude Haiku 4.5 (selective escalation)

**Decision:** Default model for NPC dialogue/narration is Amazon Nova Micro. Claude Haiku 4.5 may be used for a small number of "big moment" calls (e.g. party leader vote, final dungeon boss) where prose quality matters more.

**Why:** Nova Micro is the cheapest text model on Bedrock — $0.035/1M input tokens, $0.14/1M output tokens, vs. $1/$5 per 1M for Claude Haiku 4.5 (~30x more). Estimated cost: ~50 LLM calls per 1-hour session, ~500 input + ~150 output tokens each ≈ 25K input / 7.5K output tokens ≈ **$0.002 per full playthrough** on Nova Micro. Quality is sufficient for flavor dialogue; reserving Haiku for a handful of key moments barely moves total cost.

**Alternative considered:** Claude Haiku for everything. Ruled out as the default — ~30x the cost for volume dialogue that doesn't need it. Kept as an option for select moments only.

---

## 4. Cost control: three layers, app-level gate is primary

**Decision:** Cost ceiling is enforced in this order:

1. **App-level budget gate (primary, instant).** A DynamoDB counter tracks tokens/requests per day and per month, checked *before* every Bedrock call. Once the ceiling is hit, the app serves a "try again later" state instead of calling the model. This is the only layer with zero lag.
2. **API Gateway usage plan throttling (abuse blunt).** Caps requests/sec and burst per client so a script can't outrun the budget gate.
3. **AWS Budgets Action (backup, laggy).** A budget scoped to Bedrock spend auto-attaches a Deny IAM policy to the Lambda role at threshold, as a backstop if layer 1 has a bug.

**Why:** AWS Budgets/billing alarms are monitoring/notification tools — the underlying spend data updates only a few times a day, so they cannot be the primary defense against a public-facing cost blowout. The app-level gate is the only mechanism that reacts before the next request, so it carries the actual "cost cannot exceed $X" guarantee.

**Alternative considered:** Relying on AWS Budgets Actions alone. Ruled out as primary control due to evaluation lag; kept as a backstop.

---

## 5. Observability: AWS X-Ray

**Decision:** Instrument the request path (API Gateway → Lambda → Bedrock `InvokeModel` → DynamoDB) with AWS X-Ray tracing.

**Why:** Free tier covers 100K traces recorded/month and 1M retrieved/scanned/month — at projected volume (~50 traced segments per playthrough), ~2,000 sessions/month before any cost, so it doesn't conflict with the near-zero-cost goal. For a portfolio project, end-to-end tracing of latency/cost per NPC turn is a strong, demoable signal of production-observability thinking, and it visualizes the budget-gate design directly.

**Alternative considered:** CloudWatch Logs only (no tracing). Simpler, but doesn't show request-level visibility across services — weaker portfolio signal for the same near-zero cost.

---

## 6. Engineering rigor: Terraform `envs/` pattern + full CI/CD scanning + TDD

**Decision:** Infrastructure is managed with Terraform using the `envs/` (modules/ + envs/) pattern. CI/CD runs secret scanning (gitleaks), Python SAST (bandit), IaC scanning (checkov), and container scanning (trivy) on every PR. All application code is developed TDD (Red → Green → Refactor) with pytest + moto for AWS mocking.

**Why:** For a portfolio project, this is the baseline that signals the code was built the way production code is built, not just "made to work." It also matches the project's existing design-first/IaC conventions, so there's no extra decision cost — just discipline in following them.

---

## 7. Observability: CloudWatch dashboard for live budget-gate spend

**Decision:** In addition to X-Ray tracing (decision 5), publish a CloudWatch dashboard that surfaces the app-level budget-gate counters (tokens/requests used vs. ceiling, daily and monthly) in near real time.

**Why:** The project's core cost claim is "near-zero cost, guaranteed, even under public load." A dashboard that visibly shows the guardrail working — spend tracked against a hard ceiling — is a much rarer and more credible artifact than a generic Lambda invocation dashboard, and it ties directly back to the cost-control design in decision 4.

---

## 8. Security hardening: least-privilege IAM + GitHub OIDC

**Decision:** Every IAM policy is scoped to least privilege, with every wildcard permission commented to explain why it's needed. CI/CD authenticates to AWS via GitHub OIDC; no long-lived AWS credentials are stored anywhere (repo, CI secrets, or otherwise).

**Why:** This is already a Key Rule in the project's global conventions. Calling it out explicitly here ties it to the portfolio goal: a reviewer checking IAM policies and CI/CD auth is a near-universal part of how senior engineers evaluate a candidate's AWS project.

---

## 9. Demoability: public playable link, README demo, and anonymized findings write-up

**Decision:**
- Ship a real, playable public link (not just a repo) — consistent with decision 1.
- README includes a short demo clip/gif of a session and the architecture diagram from `02-technical-design.md`.
- README includes a findings section summarizing anonymized, aggregate stats from actual play sessions relevant to the project's social-experiment premise (e.g. decisions made around injured/familiar party members).

**Why:** A playable, demoable project with real (even small-scale) experimental results is a materially stronger portfolio artifact than a tech stack description alone — it turns the project from "a game I built" into "an experiment I ran and have data on."

---

## 10. Auth: AWS Cognito User Pools, with email verification and SSO

**Decision:** User accounts are managed with AWS Cognito User Pools (Essentials tier). Sign-up includes a verification link email. SSO federation for the initial build is scoped to:
- Google (native Cognito IdP) — **implement now**

Deferred, not removed — all still intended, just not part of the current implementation scope:
- Login with Amazon (native Cognito IdP) — deferred
- Facebook (native Cognito IdP) — deferred
- GitHub and/or Discord as a stretch goal (not native Cognito IdPs — require a custom OIDC provider configuration; which one(s) to build, if either, still to be decided) — deferred

Sign-in with Apple is explicitly **not** included at all: it requires enrolling in the Apple Developer Program ($99/year), which conflicts with the project's near-zero-cost goal (decision 4).

**Why:** Cognito's free tier covers 10,000 MAU/month (then $0.015/MAU) — $0 at this project's scale. It handles sign-up, email verification, and social federation as a managed service rather than custom auth code, which is both the safer choice and a stronger portfolio signal (correct use of a managed identity service). Google alone is enough to validate the whole auth flow end to end; Amazon and Facebook are native Cognito buttons and can be added later with no architecture change (just another Identity Provider block in the `auth` Terraform module). GitHub/Discord remain an optional stretch goal since they require real additional engineering (custom OIDC setup) for a smaller cost/complexity payoff; Apple is excluded outright because its $99/year fee directly contradicts the project's core cost constraint.

**Verification email:** can be sent via Cognito's built-in email (free, capped at 50/day — comfortably covers projected volume) or via Amazon SES for a custom branded template ($0.10/1,000 emails as of mid-2026 — still negligible at this scale). Which to use is still to be decided.
