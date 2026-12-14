# Hollowmere — Project Instructions

AI-driven text dungeon crawler and social-attachment experiment, deployed to AWS at near-zero to zero cost. Global instructions in `~/.claude/CLAUDE.md` (design-first workflow, Terraform `envs/` convention, Teaching Mode, shorthand commands) apply here in full — this file adds project-specific context only.

## Where things live

- `Game_Mechanics.md` — the authoritative game design: run structure, pub, party/classes, NPC trait model and decision function, combat, dungeon/zones/hazard curve, economy, Heat system, ghosts/memory reset, attachment telemetry, survey. Treat this as the source of truth for *what the game does*; don't re-derive mechanics from code once code exists — update this file first if a mechanic changes.
- `Decisions.md` — running ADR-style log of architecture/tooling decisions (exposure level, LLM path, cost control, auth/SSO, portfolio additions) in the order they were made, each with a "why" and alternatives ruled out. Check here before re-opening a decision that was already made with reasoning.
- `UI-Design-Prompt.md` — the prompt used to generate the Hollowmere UI design system.
- `Hollowmere design system/` — output from a design-AI session (UI mockups/components); reference for visual direction, not a build artifact.
- `docs/` — the design-first docs per the global workflow: business requirements, technical design, infrastructure spec, CI/CD spec, development plan, pytest guide. (`02-value-proposition.md` was dropped — not part of this project's doc set.)

## Status gate

**No application code or Terraform until all docs under `docs/` are reviewed and approved by Mike.** They currently exist as a first complete draft (written 2026-12-01) — review them before scaffolding or implementing anything.

## Project-specific notes

- Local development uses Ollama as the LLM backend (no AWS credentials needed day-to-day); deployed environments use AWS Bedrock (Nova Micro). Both sit behind the same `LLMProvider` interface — see `docs/02-technical-design.md`.
- LLM calls are reserved for death narration only (a few per run); all other NPC behavior is deterministic/numeric — this is what keeps the cost target credible.
- Cost control is enforced in three layers (app-level DynamoDB budget gate primary, API Gateway throttling, AWS Budgets Action backstop) — the app-level gate is the one that actually guarantees the ceiling; the others are not real-time.
- `05-development-plan.md` is a living document — update it whenever the plan changes, per the global key rules.
