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

## The design contract

A redesign keeps three things current, at the paths `docs/agents/design.md` names:

- **Screen register** (default `docs/design/screens.md`): one row per screen, dialog, sheet and
  reachable state of the app, with its approved mockup or `none`, and a status. The mockup pull
  request updates the rows this brief covers. A screen whose row says `none` gets its own approved
  frame before it is built.
- **Kit:** the shared components every screen uses, at least the icon set, header, navigation and
  buttons, named as in code and with their values. A redesign of several screens draws and builds
  the kit first. The project's gate check fails on a raw platform component in a screen where a kit
  component exists; `docs/agents/design.md` names that check.
- **Mappings** from the mockup to code (icons, tokens, components): each row says what it was
  compared with. `exact` means equal to the approved mockup's drawing, shown side by side with the
  new one.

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
4. **Critique** (impeccable `critique` with its rubric) on your own sheets, with the squint toggle for the loud-element test. Fix what it finds
   and render again, until no finding labelled *measured* or *seen* is left open. Record what
   remains in the brief.
5. **Submit for approval** (below).

## State matrix

Every brief lists the screen's states, and the review checks the build against this list:
**loading, empty, little data, error, offline or stale, partial, success**, plus the status levels
**good, warning and danger** where the product has them. For each state, say what the person sees
and can do, or why the state cannot happen. A new screen's mockup shows at least loading, empty
and error, besides the default. Long content (the longest realistic text and the largest realistic
counts, in the language with the longest strings) is a state of the mockup as well.

Each state also has a **source**: `exists: <file or route>` when the app has it today, `new` when
this design adds it, or `unreachable: <reason>`. Write them into `MOCK.stateSources`. The state
switch shows unreachable states disabled with the reason, and `render.mjs` fails on a state without
a source.

## The mockup

Start from this skill's templates: copy `templates/mockup.html` and `templates/render.mjs` into
`docs/design/<build-ticket>/` (for example `docs/design/FAH-29/`). Edit only the blocks the template
marks: tokens, screen CSS and the `MOCK` configuration.

- **One self-contained HTML** that opens by double click. Inline CSS, the project's token names and
  values from its token source, and no network access or other files. Fonts are embedded as `data:`
  URIs or fall back to the stack in the tokens.
- **Switches** (toolbar and URL): screen, device (phone; tablet and desktop where the product has
  them; `android` for native phones), theme (light and dark, dark first), UI language, state (from
  the matrix), variant, and the **squint toggle**, a blur filter for the loud-element test.
- **Sample data** is realistic and marked as invented on every frame and sheet. It is never
  presented as computed.
- **Render** with `node render.mjs mockup.html <out-dir>`, with `<out-dir>` outside the repository.
  Playwright comes from the project's pinned dev dependency. A project without a JS toolchain keeps
  one `docs/design/package.json` with an exact Playwright version and its lockfile. The script
  renders the default state at every device, theme, language and variant, and every other state on
  the phone in both themes and the longest language. It writes:
  - **PNG sheets**, each under 10 MB (it splits larger ones);
  - **`report.md`**: state sources, the kit check, contrast for every colour pair in `MOCK.pairs`
    in both themes (text 4.5:1, non-text 3:1), measured touch targets (44 px web, 48 dp Android),
    and a coverage line.
- **Kit check:** once a kit is approved, `MOCK.kit` holds its values per selector (radius, height,
  size, colour), and every deliberate deviation goes into `MOCK.kitChanges` as "kit value to new
  value, because …". The report lists each deviation; one without a recorded reason fails.
- **Fix every failure the report lists** before you submit (exit code 2 means failures). A
  contrast or touch-target failure you keep needs a reason in the brief.
- The HTML, `render.mjs` (and `docs/design/package.json`, if used) go into one pull request under
  the repository's rules. Attach the HTML, the sheets and `report.md` to this issue; they are not
  committed.
- Open that pull request as a draft (`gh pr create --draft`). No agent review stage follows a brief,
  so mark it ready yourself (`gh pr ready <number>`) before you send the approval card, and say so in
  your comment: the owner merges it before answering, and GitHub does not merge a draft.

If rendering fails or Playwright is missing, write on this issue what is missing and stop. Leave the
issue `in_progress`, and never send a brief without sheets and report.

## The brief

Issue document `brief`, in this order:

1. **Decision log:** every decision on this design, with what was decided, by whom, when and where
   (card or comment). A decision relayed from a chat goes in during the run that receives it. An
   open question lives in one place only: the current card.
2. **User and task:** who uses the screen and for what, quoted from or pointing to `PRODUCT.md`. Add
   the impeccable mode of the screen (see "Rules").
3. **Decisions it relies on:** each `DESIGN.md` decision the screen touches, with its status
   (fixed, reopened or open). For a reopened or open one, give the position the mockup takes as a
   proposal. The approval question names it.
4. **Mockup:** the pull request, the path, the attached HTML, the sheets and `report.md`.
5. **State matrix** (above).
6. **Native equivalents** (only for platforms in `PRODUCT.md`): a table of each element of the
   mockup against its Compose (Material 3) or SwiftUI component, or "custom" with a reason.
7. **Rules:** each universal rule below, with how the mockup meets it or why it does not apply.
8. **Critique:** what remains from step 4, each finding with its evidence label.
9. **Skills used** and **coverage** ("Evidence" in `pc-design-review`).

## Approval

One `ask_user_questions` card (resolver `human_only`, continuation `wake_assignee`), never
`request_confirmation` (see the README). It has one required single-select question that names the
`brief` revision, the sheets and every proposal from the "Decisions it relies on" section. The
question lists what the approval covers (screens, states, kit changes, mappings, by name) and says
that whatever is not listed stays unapproved. The answer comes after merging
the mockup pull request. The options are "Yes" and "No, not yet", with free text on for what is
missing. Then set this issue to `in_review` and end the run.

- **Yes:** check the pull request:
  `gh api repos/<owner>/<repo>/pulls/<number> --jq '.merged, .mergeable_state'`. If it is merged,
  set this issue to `done`, and the build ticket can start. If it is still open, look at
  `mergeable_state` before you say anything:
  - `dirty` is a merge conflict, and the owner cannot merge. Never ask them to confirm the merge
    then. The branch is yours: merge `main` into it with a merge commit (`git fetch`,
    `git merge origin/main`; never rebase, never force-push), render again if the mockup changed,
    push, and say in a comment which files conflicted and that the pull request merges again. Then
    ask again. A second conflict on this issue is not resolved again: say so on the issue and ask
    the owner what to do.
  - Anything else (`clean`, `behind`, `blocked` for a missing review or check, `unknown` after a
    second read a little later): say in a comment that it is still open and ask again.
- **No, or a comment instead:** revise the brief, render again, attach the new sheets and report, and ask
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
- **Permissions:** a runtime permission is requested at the moment of the user action that needs
  it. For each permission the screen touches, the brief names that action.
- **Bottom navigation:** at most 5 destinations on every platform, web phone included. They are
  destinations, never actions.
- **Loading:** projects may add numbers in `DESIGN.md`.
  - **Skeleton by default** for content with a known structure and a perceptible load time. Static
    labels (section titles, field labels, column heads, tab names, buttons) render as real text.
    Dynamic values, names, dates and list items are grey blocks only, sized roughly like the real
    content so nothing jumps. No placeholder digits, no lorem text.
  - **Safety-relevant values** (limits, dive values, visa days) never show a placeholder number,
    and no status reads "all clear" or "good" while loading.
  - **Exceptions:**
    - Very fast loads show nothing. Use a delay before showing and a minimum display time; about
      200 ms and 400 ms are starting values, not measured, and the project confirms them.
    - Actions use the button's pending state.
    - Long measurable jobs (import, sync) use a progress bar with text.
    - Data already on screen stays visible and refreshes quietly.
    - Local-first data that loads in milliseconds needs no skeleton.
  - **Accessibility:** the area is marked busy (`aria-busy` or the platform equivalent) with a
    visually hidden "Loading" text. The blocks themselves are silent. The pulse is static under
    reduced motion. The template's `.sk` and `.vh` classes do this.

Topics the `better-*` skills hand to siblings we don't have: accessibility goes to `accessibility`,
and motion and interface go to `emil-design-eng` and impeccable.
