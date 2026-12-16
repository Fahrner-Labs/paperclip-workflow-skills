# Design

What `pc-design-brief` and `pc-design-review` read in this repository. A rule here wins over both
skills.

## Design sources

- `PRODUCT.md`: users, purpose and constraints (impeccable `init`).
- `DESIGN.md`: tokens, Direction (references, adjectives, signature move) and Decisions with status
  fixed, reopened or open (impeccable `document`, plus our two sections).
- `<file>`: `<the design-system spec or other standards, e.g. docs/spec/design-system.md>`
- ADRs in `<path>` that bind the design.

## Design contract

- Screen register: `<docs/design/screens.md>`
- Kit (shared components, names as in code): `<e.g. docs/design/components.md>`; the gate check
  that fails on raw platform components in screens: `<command or test name>`
- Mappings from mockup to code: `<e.g. docs/design/icons.md>`

## Mockups

Built from `pc-design-brief`'s `templates/mockup.html` and `render.mjs`.

- Token source the mockups copy from: `<e.g. src/styles/tokens.css, or the Compose theme file>`
- Devices the product has: `<phone, tablet, desktop | android>`
- UI languages: `<e.g. de, en>`; longest strings: `<e.g. de>`
- Playwright: `<the pinned dev dependency, or docs/design/package.json for projects without a JS
  toolchain>`; run `<e.g. node docs/design/<ticket>/render.mjs docs/design/<ticket>/mockup.html /tmp/out>`
- Loading numbers, if they differ from the starting values (200 ms delay, 400 ms minimum): `<…>`

## Review material

Where the screenshots or device captures on a `ui` ticket come from, and who attaches them:
`<e.g. the capture script and its command; QA Engineer for Android device captures>`

Fidelity captures of the running app, including a scrolled state of each top-level screen:
`<the capture command or the QA device pass>`

Accessibility checks: `<the pinned axe dev dependency and its command>`
