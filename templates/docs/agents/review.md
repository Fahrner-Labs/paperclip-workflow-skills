# Review

What a review of a change in this repository checks against, on top of the `code-review` skill's
smell baseline. A documented rule here always wins over the baseline.

## Standards sources

- `<file>`: `<what it covers, e.g. the architecture checklist (module boundaries, ADRs, baselines)>`
- `<file>`: `<…>`
- `docs/agents/domain.md`: the glossary and domain docs it points to. Names, tests and visible
  text use their terms.

## Checks the reviewer does not repeat

Tooling already enforces these; skip them in a review: `<e.g. lint, types, formatting, the CI
check command>`.

## Draft pull requests

Pull requests open as drafts. The last agent review stage marks them ready for the owner
(`pc-implement`, `pc-code-review`, `pc-design-review`).
If the issue has no agent review stage after yours, mark the pull request ready yourself
(`gh pr ready <number>`) before you hand the issue to the owner, and say so in your comment.

## Where the review goes

The full review goes on the Paperclip issue; the pull request gets one short comment with the
verdict, the number of findings per axis and a link to the issue.
