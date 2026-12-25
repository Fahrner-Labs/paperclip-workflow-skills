---
name: pc-code-review
description: Review a Paperclip ticket's pull request on two axes, the repository's standards and the ticket's spec, and decide the review stage. Use when an issue reaches your review stage, including every re-review after a merge of `origin/main`; an approval without its `Reviewed-SHA:` and `Follow-ups:` lines is invalid.
---

# pc-code-review

Paperclip wrapper for Matt Pocock's `code-review` skill. Load it and follow it with the changes
below. Where they disagree, this file wins; the project's rules win over both: the repository's `AGENTS.md` and the files in its `docs/agents/`, and so do your instructions.

Loading: call the Skill tool with `code-review`. If it refuses, find its `SKILL.md` among your
mounted skills and read it instead.

## Changes

- **Fixed point (step 1):** the pull request linked to this issue (its work product, or
  `gh pr list --head <branch>`). Review the branch as pushed: the diff is
  `git diff --merge-base origin/<base> origin/<head>` after a fetch, not your local working tree.
  No pull request: request changes (below) and say so.
- **Merge state (step 1, and again before you decide):** read the pull request's `mergeable_state`
  (`gh api repos/<owner>/<repo>/pulls/<number> --jq '.mergeable_state'`; read `unknown` again after
  a short wait). `dirty` is a merge conflict: do not resolve it, the branch is the implementer's.
  Request changes with the conflict as a finding, naming the pull request and the conflicting files
  (`git merge-tree --write-tree --name-only origin/<base> origin/<head>`), and never ask the owner
  to merge while it lasts. `behind` and `blocked` are not conflicts.
- **Spec (step 2):** this issue's description and acceptance criteria, plus the parent issue's
  `spec` document if there is one. Not commit messages, not GitHub issues.
- **Standards (step 3):** Matt's sources and smell baseline, plus the repository's `AGENTS.md` and
  `docs/agents/review.md` with everything it points to (checklists, standards documents).
- **Tests and checks (step 3, always):** these are hard standards violations unless the
  repository's rules allow them:
  - a test that waits on wall-clock time (sleeps, fixed `setTimeout` waits, polling with a fixed
    delay) where fake timers or an injected clock would do;
  - a change that makes checks pass by changing how they run: fewer workers, sequential lanes,
    added retries, raised timeouts, skipped or disabled tests, loosened assertions;
  - a claim in the pull request or on the issue that a failure is caused by the environment
    (load, other runs, the network, CI) without command output that shows it;
  - a runtime permission requested before the user action that needs it.
- **Sub-agents (step 4):** if your runtime cannot start sub-agents, run the two axes one after the
  other and keep their notes apart.
- **Report (step 5):** the full two-axis report goes on the issue (a comment, or the issue document
  `review` for long ones). On the pull request, only one short comment: your verdict, the number
  of findings per axis, and a link to the issue. No line comments.
- Do not fix the code yourself.

## Decision

Every "Approved:" comment is exactly this template, filled in:

```
Approved: <verdict, findings per axis>

Reviewed-SHA: <full 40-character commit of the pull request head you reviewed>

Follow-ups:
- none
```

The comment is invalid without the `Reviewed-SHA:` and `Follow-ups:` lines. A re-review after a merge
of `origin/main` (or any new push) uses the same template with the NEW head SHA, however short the
review. "Approval format" (below) says what goes into each line and the self-check to run before
you post.

Decide in the same update as your comment, by status, never by reassigning:

- `done` with the approval comment above when no hard standards violation and no missing or
  wrong spec requirement remains. Judgement-call smells alone do not block; list them under
  `Follow-ups:`. When the owner's stage comes next (no design review follows), first mark the
  pull request ready (`gh pr ready <number>`) and say so in the comment.
- `in_progress` with a comment starting "Changes requested:" otherwise, each finding with what
  would resolve it.

Paperclip then hands the issue to the next stage or back to the implementer.

## Approval format

The review gate reads the approval comment and may merge the pull request without the owner
(auto-merge, per project). It merges only the exact commit you approved, so the "Approved:" comment
carries two machine-read parts, each exactly as shown:

- A line `Reviewed-SHA: <sha>` with the full 40-character commit you reviewed:
  `git rev-parse origin/<head>` after the fetch in step 1. If the branch moved while you reviewed,
  fetch again and review the new commits before you approve.
- Non-blocking notes (judgement-call smells, polish, an idea for later) as a list directly under a
  line `Follow-ups:`, one note per line starting with `- `, each with the file and what to change.
  Write `- none` when there are none. After the merge the gate files them as one issue for the
  Product Manager to triage. Anything that blocks never goes there: it is "Changes requested:".

Without the `Reviewed-SHA:` line the gate does not auto-merge and the owner merges by hand. A short
SHA, or a SHA only in the prose, does not count.

**Self-check before you post:** the comment has a line that starts with `Reviewed-SHA: ` followed by
exactly 40 hex characters, equal to `gh pr view <n> --json headRefOid --jq .headRefOid`, and a line
`Follow-ups:` with at least one `- ` line under it. If either is missing, fix the comment before you
post it.

**Re-review after a merge conflict.** When the issue comes back to you after the gate returned it
for a merge conflict ("Review gate: merge conflict" on the issue), review what changed since your
last `Reviewed-SHA`: the conflict resolution in the merge commit (`git show --remerge-diff <merge>`)
and every non-merge commit since (`git log --no-merges -p <old-sha>..origin/<head>`). The rest was
approved before. Approve the new head with a new `Reviewed-SHA`.
