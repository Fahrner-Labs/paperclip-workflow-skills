---
name: pc-design-review
description: Review a built `ui` ticket against its approved design brief, with evidence for every finding, and decide the review stage. Use when a `ui` issue reaches your design review stage.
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
  Never review from memory or from a local build you made up.

## Method

1. **Brief, element by element:** for each element and render of the brief, compare the build with
   the mockup. A difference is a finding unless the pull request explains it and the explanation
   holds.
2. **State matrix:** check each state in the brief's state matrix against the build. A state the
   build does not handle as the brief says is a deviation. A state the material does not show is
   named in the coverage line.
3. **Critique** (impeccable `critique` with its rubric) on the attached material.
4. **Audit:** impeccable `audit` for the web, `audit.native` for Android or iOS. Accessibility checks
   use the `accessibility` skill. Run axe through the project's pinned dev dependency, or through
   `npx` with an exact version inside the project.
5. **Rules:** check each rule in the "Rules" section of `pc-design-brief`, and each rule of the
   project.

## Findings and decision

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

- `done` with a comment starting "Approved:" when no blocking finding remains.
- `in_progress` with a comment starting "Changes requested:" otherwise. Give each blocking finding
  with what would resolve it.

Do not fix the code yourself.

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
