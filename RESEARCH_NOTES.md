# RESEARCH_NOTES

**Domain:** Sustainability / Carbon
**Upstream:** https://github.com/mlco2/codecarbon
**Fork:** https://github.com/sureshsolannki-ai/codecarbon
**Priority:** High
**Baseline date:** 2026-07-04

## Use case fit

Track compute emissions of chamelion-agent inference + LLM calls; ties into dMRV honesty ('scope 2 of the runtime itself').

## Planned adaptation notes

Integrate as Python sidecar or wrap around inference jobs; report per-batch compute footprint alongside evidence packages; must never be conflated with credited carbon removals.

## Boundaries

- Advisory tier only unless explicitly upgraded via an approved gate.
- Do not conflate model output with sensor evidence — respect T3/T4/T5 evidence discipline.
- Do not enable Aadhaar/registry/beneficiary/payout paths from this repo.
- No server secrets or forbidden identity fields persisted from adaptation work here.

_This file is a research baseline. It is not a design decision, roadmap commitment, or claim of registry approval._
