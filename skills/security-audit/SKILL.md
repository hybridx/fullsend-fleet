---
name: security-audit
description: OWASP-aligned PR security review. Loaded by the fleet review harness alongside the upstream security personas.
---

# Security-Audit Skill

This skill augments the upstream `security` and `security-triage` personas with a focused OWASP pass.

## What it checks

Injection, auth/authz, IDOR, SSRF, open redirect, XSS, CSRF, insecure deserialization, secrets in diff, missing access control on new routes, sensitive data in logs or responses.

## Contract

- Every finding needs file:line and the attacker path.
- At most 3 findings per run.
- Do not duplicate `security` / `security-triage` findings; add only net-new signal.

## Maintenance

Edit `agents/subagents/security-audit.md`. The fleet `preset.yaml` pins `harness/review.yaml` by SHA; re-pin after any prompt change (see README.md "Common pitfall").
