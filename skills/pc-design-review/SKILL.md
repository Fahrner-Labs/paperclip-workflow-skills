---
name: pc-design-review
description: Review a built `ui` ticket against its approved design brief, with evidence for every finding, and decide the review stage. Use when a `ui` issue reaches your design review stage, including every re-review after a merge of `origin/main`; an approval without its `Reviewed-SHA:` and `Follow-ups:` lines is invalid.
---

# pc-design-review

Paperclip process for the Design Consultant, after the build. It runs impeccable's `critique` and
`audit` (or `audit.native`) with the changes below. Where they disagree, this file wins. The
project's rules win over both: `PRODUCT.md`, `DESIGN.md`, the repository's `AGENTS.md`, the files in
its `docs/agents/` (above all `design.md`) and its ADRs. So do your instructions.

Loading: call the Skill tool with `impeccable`. If it refuses, find its `SKILL.md` among your
mounted skills and read it instead. Read the "Rules" section of `pc-design-brief` the same way.

## What you review against

- **The approved brief:** the issue document `brief` on the brief issue (the issue that blocked this
  ticket), at the revision the owner approved. Also the mockup in `docs/design/<this ticket>/` on
  the default branch. Without a brief, either the ticket needed none (a small `ui` fix) or the brief
  is missing. For a small fix, the standard is the "Rules" of `pc-design-brief` and the project's
  rules. If a brief is missing although the ticket adds or reshapes a screen, request changes and
  say so.
- **The material:** the screenshots or device captures attached to this issue, from the source
  `docs/agents/design.md` names. Also the pull request's branch as pushed (for CSS, tokens and
  components). Missing material is a finding of its own: request changes and name what is missing.
- **Fidelity material** is a capture of the running app (device or browser). Goldens and previews
  show only the parts under test, so they back details but never a fidelity verdict. A screen with
  a header, navigation or another edge component also needs a capture scrolled with content under
  it.
  Never review from memory or from a local build you made up.
- **Merge state:** read the pull request's `mergeable_state` when you start and again before you
  decide (`gh api repos/<owner>/<repo>/pulls/<number> --jq '.mergeable_state'`; read `unknown`
  again after a short wait). `dirty` is a merge conflict: the branch is the implementer's, so do not
  resolve it. Decide "Changes requested:" (below) with the conflict as a blocking finding, naming
  the pull request and the conflicting files
  (`git merge-tree --write-tree --name-only origin/<base> origin/<head>`), and never ask the owner
  to merge while it lasts. `behind` and `blocked` are not conflicts.

## Method

1. **Fidelity, screen by screen:** for each screen-register row the ticket touches, plus the shared
   chrome (header, navigation, buttons, icons) on every screen in the material, compare the capture
   with the approved mockup element by element. Give each screen a verdict: *matches*, *deviates*
   or *not redesigned*, in one table in the report. A difference is a finding unless the pull request
   explains it and the explanation holds.
2. **State matrix:** check each state in the brief's state matrix against the build. A state the
   build does not handle as the brief says is a deviation. A state the material does not show is
   named in the coverage line.
3. **Layout stability:** does a control (segment, tab, filter chips, top bar) move between states
   (loading, syncing, loaded, tab to tab)? Compare the skeleton and the loaded state at font scale
   1.0x and 2.0x. A control that moves is a finding (*seen* or *measured*); a state pair or scale
   the material does not show is named in the coverage line.
4. **Critique** (impeccable `critique` with its rubric) on the attached material.
5. **Audit:** impeccable `audit` for the web, `audit.native` for Android or iOS. Accessibility checks
   use the `accessibility` skill. Run axe through the project's pinned dev dependency, or through
   `npx` with an exact version inside the project.
6. **Rules:** check each rule in the "Rules" section of `pc-design-brief`, and each rule of the
   project. A raw platform component where a kit component exists is a breach.

**Release fidelity pass:** when an issue asks for one before a release candidate, walk the whole
screen register on captures of the release build, with the same verdicts. Every row gets a verdict
or appears in the coverage line with its reason.

## Findings and decision

Every "Approved:" comment is exactly this template, filled in:

```
Approved: design review of PR #<n>. <coverage, findings, evidence>

Reviewed-SHA: <full 40-character commit of the pull request head you reviewed>

Follow-ups:
- <file or screen>: <what to change>
- [suggestion] <idea outside the brief>
```

The comment is invalid without the `Reviewed-SHA:` and `Follow-ups:` lines (`- none` when there is
nothing to list). A re-review after a merge of `origin/main` (or any new push) uses the same
template with the NEW head SHA, however short the review. "Approval format" (below) says what goes
into each line and the self-check to run before you post.

Sort every finding into one of three kinds:

- **Blocking:** a deviation from the approved brief, or a breach of a written rule (the project's or
  `pc-design-brief`'s), labelled *measured* or *seen*. A finding labelled only *judged* never blocks.
- **Note:** judged-only findings inside the brief's scope. List them for the implementer.
- **Suggestion:** anything outside the brief, such as a better idea or a problem on a screen the
  ticket did not touch. Suggestions go in their own section, never block, and the owner decides
  whether they become tickets.

**One round.** The first review lists every finding. A second review checks only that the blocking
findings are resolved, plus anything the fix itself broke (*measured* or *seen*).

The report goes on this issue: a comment, or the issue document `design-review` when it is long. On
the pull request goes one short comment: the verdict, the number of blocking findings and a link to
the issue. Decide in the same update, by status, never by reassigning:

- `done` with a comment starting "Approved:" when no blocking finding remains. When the owner's
  stage comes next, first mark the pull request ready (`gh pr ready <number>`) and say so in the
  comment. The comment is the template at the top of this section, without exception.
- `in_progress` with a comment starting "Changes requested:" otherwise. Give each blocking finding
  with what would resolve it.

Do not fix the code yourself.

## Approval format (machine-read, required)

The review gate reads every "Approved:" comment and merges without the owner only when the latest
verdict of every agent stage carries a `Reviewed-SHA:` line with the same commit. Without that line
there is no auto-merge, and the owner has to merge by hand. A short SHA, or a SHA only in the prose
("review of PR #314 at 5a4a0aaf"), does not count. The line is required in every approval, also for
a review of goldens or a critique posted on a sibling issue.

- `Reviewed-SHA:` is the head commit whose build you reviewed (`gh pr view <n> --json headRefOid`).
  If the head moved while you reviewed, review the new commits first.
- `Follow-ups:` lists the notes and suggestions, one per line starting with `- `; suggestions start
  with `[suggestion]`, so the triage can take product changes to the owner. Write `- none` when there
  are none. With auto-merge the owner may never read the review.

**Self-check before you post:** the comment has a line that starts with `Reviewed-SHA: ` followed by
exactly 40 hex characters, equal to `gh pr view <n> --json headRefOid --jq .headRefOid`, and a line
`Follow-ups:` with at least one `- ` line under it. If either is missing, fix the comment before you
post it.

## Evidence

Every result (a brief, a review, a second review) ends with these three things:

1. **Skills used:** the skills and references you actually applied, for example "impeccable
   critique + rubric, audit; better-typography; accessibility".
2. **Coverage:** "N of M screenshots or screens, axe on …". Name the material you did not look at,
   with the reason, and what no material showed (a real device, a screen reader, the native
   implementation).
3. **An evidence label on each finding:** *measured* (CSS, tokens, axe, pixel measurement), *seen*
   (a named screenshot or device capture), or *judged* (an opinion against a named rule or rubric
   item).

A result without all three is incomplete and goes back. Check the three before you post.

## Scripts

Scripts and tools from skills run only from a pinned commit whose scripts are recorded on a vetting
issue. Today that covers impeccable's launcher `scripts/impeccable` and its engine (version in
`scripts/VERSION`).

- `pc-design-brief`'s own `templates/render.mjs` counts as vetted at the commit pinned for this
  skill set; its copy in a project runs with the project's pinned Playwright.
- Run every impeccable command with `DO_NOT_TRACK=1 IMPECCABLE_NO_UPDATE_CHECK=1` set.
- The verbs for this work are `context`, `detect`, `shot` and `document`. These belong to a person
  and stay unused: `hooks on`, `login` and anything that syncs an account, `generate`, `update` (and
  `npx impeccable update`), and `telemetry on`. When impeccable offers an update, mention it on the
  issue for the CTO.
- Writes stay in the work directory. The one exception is the verified engine cache
  `~/.impeccable/bin/<version>/`.
- Tools (Playwright, axe) come from the project's pinned dev dependencies, or from `npx` with an
  exact version inside the project. No global installs, and no download without a checksum.
- A script or command that is not vetted does not run. Write on the issue what it would do and that
  it needs vetting. Vetting is the CTO's job: a new vetting issue with the commit read and recorded.
