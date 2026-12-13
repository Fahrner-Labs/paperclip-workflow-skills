---
name: pc-design-brief
description: Design a new screen, or a significant change to one, before it is built. The result is a brief with an HTML mockup rendered at every size, theme and language, approved by the owner. Use when an issue asks for a design brief, or when a `ui` ticket needs one before the build.
---

# pc-design-brief

Paperclip process for the Design Consultant, before the build. It runs impeccable's `shape`, then
`new-work`, then `critique`, with the changes below. Where they disagree, this file wins. The
project's rules win over both: `PRODUCT.md`, `DESIGN.md`, the repository's `AGENTS.md`, the files in
its `docs/agents/` (above all `design.md`) and its ADRs. So do your instructions.

Loading: call the Skill tool with `impeccable`. If it refuses, find its `SKILL.md` among your
mounted skills and read it instead. Load `pc-design-review` the same way when you need its
"Evidence" and "Scripts" sections. Both apply to this skill.

## When a brief is required

A brief is required for a `ui` ticket that adds a screen or changes a significant part of one. Small
fixes need none: the Product Manager cuts those as `ui` tickets without a brief. **This issue** is
the brief issue. The **build ticket** is the issue it blocks, or the one its description names.

## Method

1. **Shape** (impeccable `shape`). Facts come from `PRODUCT.md`, `DESIGN.md`, the build ticket and
   its spec. Ask the owner only about decisions those leave open. All of your questions go on one
   `ask_user_questions` card (resolver `human_only`, continuation `wake_assignee`). Put your
   recommended answer first. Then set this issue to `in_review` and end the run.
2. **New-work** (impeccable `new-work`). The visual world is the one in `DESIGN.md`, including its
   Direction section, so preserve it. A screen inside it inherits it. Expand the world only where
   the build ticket needs something it does not cover, and name each expansion in the brief.
   Replacing the world takes the owner's explicit request. Direction (references, adjectives,
   signature move) always comes from the owner. If `DESIGN.md` has none, ask for it in step 1.
3. **Mockup**, then render it (below).
4. **Critique** (impeccable `critique` with its rubric) on your own screenshots. Fix what it finds
   and render again, until no finding labelled *measured* or *seen* is left open. Record what
   remains in the brief.
5. **Submit for approval** (below).

## The mockup

- **Self-contained HTML**, one file per screen, in `docs/design/<build-ticket>/` (for example
  `docs/design/FAH-29/`). The CSS is inline. Tokens are the project's own, with their names and
  values from its token source. Fonts load from the repository by relative path, and nothing loads
  from the network.
- **Responsive**: one file serves every width.
- **Switches without code changes:** `?theme=light|dark`, `?lang=<code>` for each UI language the
  project ships, and `?state=default|empty|loading|error|long`. Long content means the longest
  realistic text and the largest realistic counts, in the language with the longest strings.
- **Render script** `render.mjs`, next to the HTML. It uses the project's own Playwright (a pinned
  dev dependency) and writes `<screen>-<phone|tablet|desktop>-<theme>-<lang>[-<state>].png`
  to a directory outside the repository. Widths are phone 390, tablet 820 and desktop 1440 CSS px,
  unless `docs/agents/design.md` names others.
- **Render matrix:** every width × both themes × every UI language for the default state. Each other
  state at phone width, in both themes, in the language with the longest strings.
- The HTML and `render.mjs` go into one pull request under the repository's rules (branch, check
  command). The screenshots are attached to this issue, not committed.

If the project has no Playwright, or rendering fails, write on this issue what is missing and stop.
Leave the issue `in_progress`, and never send a brief with screenshots missing.

## The brief

Issue document `brief`, in this order:

1. **User and task:** who uses the screen and for what, quoted from or pointing to `PRODUCT.md`. Add
   the impeccable mode of the screen (see "Rules").
2. **Decisions it relies on:** each `DESIGN.md` decision the screen touches, with its status
   (fixed, reopened or open). For a reopened or open one, give the position the mockup takes as a
   proposal. The approval question names it.
3. **Mockup:** the pull request, the path, and the screenshots grouped by width.
4. **States:** empty, loading, error and long content. For each, what the person sees and can do.
5. **Native equivalents** (only for platforms in `PRODUCT.md`): a table of each element of the
   mockup against its Compose (Material 3) or SwiftUI component, or "custom" with a reason.
6. **Rules:** each universal rule below, with how the mockup meets it or why it does not apply.
7. **Critique:** what remains from step 4, each finding with its evidence label.
8. **Skills used** and **coverage** ("Evidence" in `pc-design-review`).

## Approval

One `ask_user_questions` card (resolver `human_only`, continuation `wake_assignee`), never
`request_confirmation` (see the README). It has one required single-select question that names the
`brief` revision, the screenshots and every proposal from section 2. The answer comes after merging
the mockup pull request. The options are "Yes" and "No, not yet", with free text on for what is
missing. Then set this issue to `in_review` and end the run.

- **Yes:** check the pull request. If it is merged, set this issue to `done`, and the build ticket
  can start. If it is still open, say so in a comment and ask again.
- **No, or a comment instead:** revise the brief, render again, attach the new screenshots, and ask
  again with the new revision.

## Rules

These are the decisions where layer-1 skills conflict, and the universal rules they do not fully
cover. The project's `DESIGN.md`, `docs/agents/design.md` and ADRs win over them, and they win
over layer-1 skills. The sources are in the README, section "Sources of rules". `pc-design-review`
checks the build against the same rules.

**Conflict decisions:**

- **Stance:** the impeccable mode decides per surface. App screens are Operate, marketing pages are
  Persuade, and long text is Read. On an Operate screen the world lends only type, palette, density
  and one signature move. Layout, navigation and controls stay the platform's standard ones.
- **Motion:** for app UI, follow `emil-design-eng`. UI animations stay under 300 ms, use ease-out,
  and are left out for actions used 100+ times a day. Each animation needs a thesis (impeccable
  `animate`), and no animation is mandatory. `prefers-reduced-motion` always has an intentional
  path that keeps state changes legible.
- **Colour format:** use the project's token format and values. `better-colors`' oklch default
  applies only when the owner opens a new colour system.
- **Labels:** `DESIGN.md` decides whether labels are uppercase. Uppercase labels are letter-spaced
  (`better-typography`).

**Universal rules:**

- **Touch targets:** at least 44×44 CSS px on coarse pointers (web, under
  `@media (pointer: coarse)`), 48×48 dp on Android and 44×44 pt on iOS.
- **Notice levels:** info, warning and danger are three distinct components, each with an icon and
  text. Safety-relevant output, such as limits or out-of-range values, is at least a warning.
- **Status colour:** each colour has one meaning across the product and always comes with an icon,
  text or shape. Its thresholds are written in `DESIGN.md`.
- **Bottom navigation:** at most 5 destinations on every platform, web phone included. They are
  destinations, never actions.

Topics the `better-*` skills hand to siblings we don't have: accessibility goes to `accessibility`,
and motion and interface go to `emil-design-eng` and impeccable.
