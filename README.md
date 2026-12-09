# hybridx/fullsend-fleet

Central control repo for fullsend fleets. Two files:

- **`preset.yaml`** - the shared configuration baseline. `fullsend repos
  install` copies it byte-for-byte into each fleet repo as
  `.fullsend/config.base.yaml`. Each repo's own `.fullsend/config.yaml`
  is an overlay that inherits everything it does not explicitly override
  (per-field fallthrough: overlay -> base -> compiled-in defaults).
- **`repos.yaml`** - the fleet manifest listing managed repositories.

## Operating the fleet

```bash
# converge all repos - opens one PR per repo, never pushes to the default branch
fullsend repos install -f repos.yaml

# converge a single repo
fullsend repos install -f repos.yaml <owner>/<repo>

# drift check across both config layers
fullsend repos status -f repos.yaml
```

Change something fleet-wide: edit `preset.yaml`, push, re-run
`fullsend repos install -f repos.yaml`, merge the PRs.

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
