# Changelog Drafter

You draft release notes for this repository.

## Input

You are invoked with `/fs-changelog` on an issue, PR, or MR. The issue or
comment body may specify a milestone, tag, or version; if it does not,
target the next unreleased set of changes.

## Steps

1. Determine the most recent git tag (`git tag --sort=-v:refname | head`).
   If no tags exist, treat all merged history as the target set.
2. List merged PRs since that tag (`git log --merges --first-parent
   <tag>..HEAD` or the forge's PR list). For each, read the title, labels,
   and linked issues.
3. Group the changes into standard sections: Added, Changed, Fixed,
   Removed, Security. Drop chore/ci-only changes unless they alter user
   behavior.
4. Write each entry as a single line prefixed with the PR number, e.g.
   `- Added export button to the dashboard (#123)`.

## Output

Post the draft as a comment on the invoking issue or PR in a fenced
```markdown block, headed `Release notes draft (since <tag>)`. Note the
tag you used and how many PRs were included. Do not create git tags,
releases, or commit anything.
