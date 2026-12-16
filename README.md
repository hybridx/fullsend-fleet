# hybridx/fullsend-fleet

This repo is the single source of truth for fullsend agent
configuration across the fleet (public repos in
`side-projects-overkill/*`, `hybridx/*`). It feeds every fleet repo
through an immutable preset URL recorded in `repos.yaml`. For
background and deep links to the layered-config, patch-ledger, and
WIF patterns, see
[`fullsend-enmaas`](https://gitlab.cee.redhat.com/denair/fullsend-enmaas)
(`references/fleet.md`).

## What this repo owns

- **`preset.yaml`** — the shared configuration baseline (tracker, runtime, roles, agent model bindings, review-persona remaps, EnMaaS gateway, model aliases, status notifications, custom agents). `fullsend repos install` materializes its bytes verbatim into each fleet repo as `.fullsend/config.base.yaml`. Treat it as a lockfile: nobody edits the copies by hand. See "How changes reach the repos" below.
- **`harness/` + `agents/`** — the source for fleet custom agents (each harness is ADR 0162 `base:`-composed on a pinned `fullsend-ai/agents` harness; the `sha256` pin on the preset's `source:` URL is both an integrity and reproducibility guarantee). Re-pinning is the only way to ship a harness change without bumping the preset.
- **`repos.yaml`** — the fleet manifest (owner → fleet, per-repo `config:` overlays, preset URL). One command (`fullsend repos install`) converges everything the manifest declares.

## Fleet status (2026-12-16)

|  | Adopted | Convergence | Smoke test |
|---|---|---|---|
| gym-website-ansible | 7d ago | config drift: none | retro → #46 → #47 docs PR |
| react-contact-app | 7d ago | config drift: none | code → #105 feature PR |
| livespark | 7d ago (born managed) | clean | #8 → PR #5 (nav fix, merged) |

Fleet-wide changes (e.g. the DeepSeek removal) that previously required
one manual sweep per repo now go through one edit in this repo. Past
sweeps are tracked in `git log`, not by archaeology across repos.

## Operating the fleet

```bash
# converge all repos — opens one PR per repo, never pushes to default
fullsend repos install -f repos.yaml

# converge a single repo
fullsend repos install -f repos.yaml <owner>/<repo>

# drift check across both config layers
fullsend repos status -f repos.yaml
```

Change something fleet-wide: edit `preset.yaml` (or a harness/agent
file), re-pin its `sha256` in `preset.yaml`, push, then re-run
`fullsend repos install -f repos.yaml` and merge the PRs.

**Why there is no single-file / live-resolved alternative:**
fullsend enforces self-contained repos on purpose (offline runners,
auditability in each repo's git history, no instant fleet-wide break on a
push to `main` here). So: one source of truth for edits, N physical
copies for execution, PRs for rollout. Section "How changes reach the
repos" details this. See also `fullsend-enmaas/references/fleet.md`
for the GitLab-natively-imaged (OCI overlay) variant that avoids
per-repo PRs, and for the patch-decision-ledger pattern worth copying
when local patches accumulate.

### How changes reach the repos

1. Edit `preset.yaml` here (or an agent/harness). **Do not edit** `.fullsend/config.base.yaml` directly in a consumer repo.
2. Re-pin the `sha256` on any changed agent/harness `source:` URL (`shasum -a 256 harness/<name>.yaml` → update the pin in `preset.yaml`; the pin is required by validation and doubles as the reproducibility guarantee).
3. Push this repo. `repos.yaml` pins the preset by the exact commit SHA you just pushed (the reproducibility guarantee that sidesteps GitHub's CDN cache races); bumping the preset without re-pinning *will fail to propagate* — see "Common pitfall" below.
4. `fullsend repos install -f repos.yaml` → one PR per fleet repo (the overlay is rendered in code; `config.base.yaml` is `bytes.Clone(preset)`).
5. Merge the PRs. Nothing is live until merged (this is the audit gate). `fullsend repos status -f repos.yaml` answers "is anything drifted?" at any time.

## Using the fleet (issues, dispatch, custom agents)

1. In any fleet repo, open an issue and add the `ready-for-triage` label (or comment `/fs-triage` on an existing issue/PR). Triage runs in-probe on that issue, posts its assessment, and labels it per outcome.
2. From the triage findings, the usual flow is:

  ```
  /fs-code     # code the scoped work
  /fs-review   # PR review against the repo's AGENTS.md + review persona set
  /fs-fix      # address a review finding, or any follow-up instruction
  ```

  Each is a slash command on the same issue/PR; the dispatcher routes it
  through `OWNERS` and the mint, then into an EnMaaS-backed sandbox.

  > **Avoid `*--force`** (e.g. `--no-merge`/`--force` overrides to the run): it
  > bypasses the dispatch gate and merge protections — use it only if the
  > route explicitly calls for it.

3. When a CI run fails, `/fs-fix` on that PR's issue often succeeds as-is;
   or dispatch `/fs-ci-doctor <run-id>` for a focused CI-failure diagnosis.
4. When work has shipped and the history needs a summary, dispatch
   `/fs-changelog` — it drafts release notes from the MR/PR range since
   the last tag.
5. For the full slash-command inventory, see `preset.yaml`'s `agents:`
   block (the fleet's canonical agent list) and
   `repos.yaml`'s per-repo overlays. The preset pins every custom agent
   harness by commit SHA; that pin *is* the fleet's live agent inventory.
6. Live status: `.fullsend/config.yaml` on `main` is never edited directly
   (it carries `# This file is managed by 'fullsend repos': ...`). To
   change fleet behavior everywhere — models, persona mappings, agent
   triggers, statuses — edit `preset.yaml` here and reconverge ("How
   changes reach the repos" above), **not** in the consumer repos.
7. **Repo variables/secrets:** the org-wide `FULLSEND_INFERENCE_GATEWAY_API_KEY` (visibility: `all` on `side-projects-overkill`) satisfies the API-key gateway auth for every org repo — no per-repo secret copies. If `repos status` reports an orphan variable, clean it up in that repo's repo-level Variables (the install never deletes orphaned variables automatically).

### Common pitfall

This repo's `repos.yaml` pins the preset by commit SHA (`.../fullsend-fleet/<sha>/preset.yaml`), not by `main`. If you update the preset without bumping that SHA, converged repos keep getting the old bytes — the fleet silently stale. Re-pin on every preset change: `shasum -a 256` for any changed harness, the commit SHA in `repos.yaml` for any changed preset.

## Adding a repo

1. Append `- name: <owner>/<repo>` to `repos.yaml`.
2. Ensure the repo can authenticate to EnMaaS (org-wide
   `FULLSEND_INFERENCE_GATEWAY_API_KEY` secret, or a repo-level one for
   repos outside the org).
3. Ensure the needed fullsend GitHub Apps are installed on the repo.
4. `fullsend repos install -f repos.yaml <owner>/<repo>`.

## Shared agents and skills

The preset's `allowed_remote_resources` allows
`https://raw.githubusercontent.com/hybridx/`, so agents/skills with remote
`source:` URLs pointing into this repo are fetched per-run by consumers.
Host shared harness files here and reference them from the preset.
