# 01 — Business Requirements

Project working title: **Hollowmere**.

## Problem statement

There is no cheap, deployable platform for studying how players emotionally attach to AI-driven party members across short, repeated, high-stakes sessions. Existing text-adventure and RPG tooling either requires expensive always-on compute, relies on LLM calls for every interaction (making public deployment cost-prohibitive), or isn't instrumented to capture attachment data at all. Separately, there's a need for a single project that demonstrates full-stack AWS engineering (IaC, CI/CD security scanning, observability, cost governance) end to end, in a way that's actually deployable and demoable, not just described.

## Goals

- A playable, publicly-reachable text RPG, live on AWS, where a full run takes roughly 80 minutes.
- Cost stays near-zero to zero at low-to-moderate public traffic (see NFR-Cost), with a provable hard ceiling rather than an optimistic estimate.
- Attachment-relevant player behavior is logged and comparable across runs, consented to via opt-in, and checked against an end-of-run survey.
- The build demonstrates portfolio-grade engineering practice: Terraform IaC, CI/CD with security scanning, least-privilege IAM, GitHub OIDC (no long-lived AWS keys), observability (X-Ray + a live cost dashboard), and TDD.

## Functional requirements

Full mechanical detail lives in `Game_Mechanics.md`; this table is the index of what the system must do.

| ID | Requirement |
|---|---|
| FR1 | Players sign up with email/password or Google SSO, and verify their email via a sent link before playing. Login with Amazon, Facebook, and GitHub/Discord (stretch) are deferred — same architecture, added later as additional Cognito Identity Providers. |
| FR2 | On first launch, the player sees a ghost-recruitment notice and a research opt-in toggle (default off) before character creation. |
| FR3 | Character creation lets the player choose a class (Knight, Mage, Archer, Swordsman, Monk, Barbarian; any gender), pick a talent, allocate a fixed trait-point budget across six axes, and set appearance/name (filtered before display). |
| FR4 | The pub presents up to 22 recruitable NPCs (generated and/or ghosts) plus the persistent Guild Representative, Mike V, and rebuilds from the pool on each return visit except for three defined continuity exceptions. |
| FR5 | The player can form a party of up to 4 (including themselves), and the party votes for a leader before departing. |
| FR6 | A random pub incident (~10% opening visit, ~4% on returns) can injure or kill the player or an NPC before the party even departs. |
| FR7 | NPCs make independent decisions (fight/flee/protect, debate push-on-vs-retreat, loot splits, conversation, morale) via a deterministic, numeric trait-driven decision function — no LLM calls for routine behavior. |
| FR8 | The dungeon has 4 zones × 2 floors, with room-type mix, monster archetypes, and a depth-based hazard curve as defined in Game_Mechanics.md. |
| FR9 | Combat runs in rounds with front/back positioning, class special abilities, a lethality cap (except pub incidents), wounds, downed/rescue, and poison. |
| FR10 | A hidden Heat counter rises with player actions and guarantees every run eventually forces an ending (Last Stand), regardless of how cautiously the player plays. |
| FR11 | Players exchange spoils for certs with Mike V and spend certs on gear/consumables/party perks; certs are lost on death. |
| FR12 | On death, the character becomes a read-only "ghost" (class, appearance, name, six traits, cause of death) recruitable by other players, never shown to its own author. |
| FR13 | On restart after death, in-fiction memory pseudo-resets, but the narrator may hint at familiarity when the player re-encounters a previously-met NPC — flavor only, never decision-altering. |
| FR14 | Death scenes (NPC and player) are narrated via a sparing LLM call with a templated fallback; all other dialogue is templated or decision-based (no free text from the player). |
| FR15 | Player behavior relevant to attachment (costly sacrifice, death response, following a dissenter, engagement time) is logged for opted-in players, alongside experiment conditions. |
| FR16 | At the end of every run (death or quit), an opted-in player is offered a short, skippable survey on enjoyment and attachment. |
| FR17 | Every LLM call is gated by an app-level budget check (tokens/requests per day and month) before it executes; exceeding the ceiling serves a fallback instead of calling the model. |

## Non-functional requirements

| Category | Requirement |
|---|---|
| Cost | Near-zero to zero at the traffic levels in `Decisions.md`; a provable hard ceiling via the three-layer cost control (app-level gate, API throttling, AWS Budgets Action backstop), not just a favorable average. |
| Latency | Templated/numeric responses return in well under 1s; LLM-narrated death scenes may take a few seconds and should show a loading state. |
| Availability | Best-effort. This is a single-maintainer hobby/portfolio project, not a commercial SLA target — brief downtime is acceptable, data loss is not. |
| Security | No long-lived AWS credentials anywhere (GitHub OIDC only); least-privilege IAM with every wildcard commented; Cognito-managed auth; no free-text player input reaches the LLM or other players unfiltered. |
| Scalability | Must survive a traffic spike from being shared publicly without a cost blowout — throttling and the budget gate take priority over raw throughput. |

## Severity definitions

Not applicable. This project does not generate security findings or alerts; severity-style classification instead applies to in-game injury/incident outcomes, which are defined under FR6/FR9 and detailed in `Game_Mechanics.md`.

## Out of scope

- Real-money transactions or any real-currency economy.
- Native mobile apps (responsive web only, per `Decisions.md`).
- Free-text chat with NPCs or other players (all player speech is multiple-choice, per FR14).
- Live concurrent multiplayer — other "parties" encountered are NPCs/ghosts, never other live players in real time.
- Content moderation beyond the name filter — no reporting system, no moderation model (noted as a possible future addition, not in this build).
- Sign in with Apple (excluded due to the $99/year developer program fee conflicting with the near-zero-cost goal; see `Decisions.md` #10).
- Localization / multi-language support.
