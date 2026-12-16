---
name: code-quality
description: Enforce KISS / DRY / SOLID during PR review via three focused sub-agents. Loaded by the fleet review harness.
---

# Code-Quality Skill

This skill is loaded by `harness/review.yaml` for every PR review in the fleet. It owns the KISS, DRY, and SOLID checks in addition to the upstream review personas.

## Personas

- `code-quality-kiss`  - over-engineering, speculative abstraction, dead complexity.
- `code-quality-dry`   - copy-paste and near-duplicates that should share one helper.
- `code-quality-solid` - single-responsibility, open/closed, Liskov, interface segregation, dependency inversion.

Each persona runs with the same model as the other review personas (cap-exempt, EnMaaS-gated) and reports at most 3 findings with file:line, one-sentence rationale, and the smallest fix.

## When to add exclusions

If a persona repeatedly flags a deliberate trade-off (e.g. intentional duplication to keep bounded contexts separate), document the exception in that repo's `AGENTS.md` under `## Code-Quality Exceptions` so reviewers - human and agent - share the same context.

## Maintenance

Edit the prompts in `agents/subagents/code-quality-*.md`. The fleet `preset.yaml` pins `harness/review.yaml` by SHA; re-pin after any prompt change (see README.md "Common pitfall").
