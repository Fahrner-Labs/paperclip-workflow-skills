---
name: pc-implement
description: Implement one Paperclip ticket test-first on its own branch and hand it to review with a pull request. Use when an issue assigned to you is a ticket to implement, or says to implement with pc-implement.
---

# pc-implement

Paperclip wrapper for Matt Pocock's `implement` and `tdd` skills. Load both and follow them with the
changes below. Where they disagree, this file wins; the project's rules win over both: the repository's `AGENTS.md` and the files in its `docs/agents/`, and so do your instructions.

Loading: call the Skill tool with `implement`, then `tdd`. If it refuses one because the skill is
marked user-invoked, find that skill's `SKILL.md` among your mounted skills and read it instead.

## Changes

- **Ticket and spec:** the ticket is this issue. The spec is the parent issue's `spec` document, if
  there is one. State the ticket's title before starting.
- **Branch:** work in the workspace Paperclip gave this issue, on its branch. One issue = one branch
  = one pull request. Never build on another issue's unmerged branch: if you need its change, set
  this issue to `blocked` with `blockedByIssueIds` and end the run.
- **Seams:** the pre-agreed seams are the spec's testing decisions. Do not ask again. If the work
  needs a seam the spec does not cover, use the highest existing one and say so in the PR; if none
  fits, ask the owner (see "Questions to the owner" below).
- **Checks:** run the check command the repository's `AGENTS.md` names. Commit and push
  after every green milestone: pushed work is the only state that survives a timed-out run.
- **No review step:** skip `implement`'s final call to `code-review`. Review is a separate stage
  in Paperclip, done by another agent.
- **No real waiting in tests:** tests you write never wait on wall-clock time (sleeps, fixed
  `setTimeout` waits, polling with a fixed delay). Time logic in our code (retries, backoff,
  expiry, queues) is tested with fake timers. Code that also does real I/O takes its clock as a
  dependency, and the test waits for the event or condition, not for a duration.
- **Simplicity:** write the least code that meets the ticket's acceptance. No feature,
  abstraction, option or error handling the ticket does not need.
- **Surgical changes:** every changed line traces to the ticket. Leave adjacent code, comments and
  formatting as they are. Unrelated dead code you notice goes into the pull request description,
  not into the diff; remove only what your own change made unused. Two exceptions: whatever a
  check or hook reports in a file you touched is yours to fix (the project's rules win), and so is
  a small flaky test (see "Failing or flaky checks").
- **Permissions:** request a runtime permission in the code path of the user action that needs
  it.
- **Origin of these rules:** the upstream sources and pinned commits are listed in the skills
  repository's README, section "Sources of rules".

## Failing or flaky checks

A failing check is a bug in the code or in the test until you have evidence otherwise.

- **Evidence before blaming the environment:** do not attribute a failure to load, other runs,
  the network or the machine unless a comment on the issue shows the command output that proves
  it (for example `uptime`, `nproc`, `ps -eo pid,etime,%cpu,cmd --sort=-%cpu | head`). Your own
  test run is part of the load.
- **Fix the test, not how it runs:** do not get to green by running checks with fewer workers,
  running lanes one after the other, adding retries, raising timeouts or skipping tests. A test
  that fails under load depends on timing: fix it as above.
- **Outside the ticket:** if the flaky test is not part of this ticket and the fix is small, fix it
  on this branch and say so in the pull request. If it is not small, ask the owner (below).

## Hand-off

1. Green checks, everything pushed.
2. Open the pull request as a **draft** (`gh pr create --draft`) under the repository's rules.
   The last agent reviewer marks it ready, so the owner cannot merge it before the reviews are
   done. When the issue comes back to you after that, set the pull request to draft again
   (`gh pr ready --undo <number>`) before you push.
   If the issue has no agent review stage after yours, mark the pull request ready yourself
   (`gh pr ready <number>`) before you hand the issue to the owner, and say so in your comment.
3. Only then set the issue to `in_review`. Without an open pull request the review gate sends it
   straight back.

If you cannot finish (a failing check you cannot fix, a missing tool, an unclear requirement), ask
the owner (below) and never move the issue to review. Never skip a check or hook to get there.

## Merge conflicts

**Reading the state.** Whenever you check your pull request (before `in_review`, or when woken while
it waits for review or merge), read `mergeable_state`, not only whether it is merged:
`gh api repos/<owner>/<repo>/pulls/<number> --jq '.merged, .mergeable_state'`. `dirty` is a merge
conflict. `behind` (the base moved, no conflict) and `blocked` (a review or check is still missing)
are not; `unknown` means GitHub is still computing it, so read it again after a short wait. Never
ask the owner to merge or confirm a merge while the pull request is `dirty`.

When the pull request is `dirty`, whether the review gate returned the issue ("Review gate: merge
conflict") or you found it yourself:

1. Set the pull request to draft (`gh pr ready --undo <number>`).
2. `git fetch` and merge the base into your branch with a merge commit
   (`git merge origin/<base>`). Never rebase and never force-push: the reviewer checks only what
   changed since the commit they approved, and that needs the history intact.
3. Resolve each conflict so both sides' intent survives; if that needs a decision the ticket does
   not cover, ask the owner (below). Run the checks, push, say in a comment which files conflicted
   and how you resolved them, then set the issue to `in_review` again.

A second conflict on the same issue (an earlier conflict comment on it) is not resolved again: ask
the owner (below), naming both conflicts. The review gate does the same with the label
`manual-review`.

## Questions to the owner

One `ask_user_questions` card (resolver `human_only`, continuation `wake_assignee`) with what you
need and your recommended answer first, then **leave the issue `in_progress`** and end the run. You
are woken with the answer. Never `in_review`: with review stages it hands the issue to the
reviewer. Never `blocked`: Paperclip continues an answered card only while the issue is
`in_progress`. `blocked` is only for a blocking issue in `blockedByIssueIds`.
