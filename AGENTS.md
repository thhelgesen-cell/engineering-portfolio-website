# AGENTS.md — Engineering Portfolio Repository Rules

These instructions apply to Codex and any coding agent working in this repository. Read `CODEX_MASTERPLAN.md` before modifying files. When requirements conflict, use the stricter privacy/non-deployment rule and ask the owner for permission before public or external actions.

## Primary objective

Build a complete, beautiful, usable **anonymous local demonstration** of an engineering + computational science portfolio. Work through phases P0–P7 of `CODEX_MASTERPLAN.md` with tested, production-quality code. The owner will choose a name, domain, actual content, identity details and publication **later**.

## Hard rules

- **Never publish, push, create a public repository, register a domain, enable hosting, create previews on public providers, or set up a deployment workflow.** GitHub Actions build/test CI is optional, deployment is forbidden at this stage.
- **Never invent, request for, expose or infer personal data**: name, username, email, city, school attendance, dates, employer, job history, phone, CV, photo, profile links, qualifications or metrics. Generic example records must be plainly marked synthetic.
- Never use actual university handouts/transcripts/audio/video or workplace data. Never fetch real materials into the repo to create examples.
- Do not create links to the owner's GitHub, social accounts or email. No trackers, telemetry, remote fonts/images, external scripts or third-party form services.
- Do not assume that `robots.txt`, `noindex`, a private repository or an environment variable can protect content once a site is published. Keep the site local.
- Do not copy visual design or source code from specific portfolios referenced in earlier conversation. Build an original design.
- Retro/pixel influence is **tiny** and optional; no pixel-themed site or game mascots.
- Respect repository work. Inspect first; no destructive commands, force pushes, history rewriting, global git config or edits outside this project.
- Never claim tests or browser checks succeeded if they were not executed. Report exact failures and tool limitations.

## Tech and implementation

- Astro static output, strict TypeScript, CSS variables/design tokens, Markdown/MDX + typed Content Collections; vanilla client TS for focused interactivity.
- Keep business logic pure and unit-tested, especially numerical computations and unit conversion.
- Make all pages genuine HTML pages, navigable without JavaScript; enhancements may use JavaScript with fallback.
- Content source files own the data, and Astro templates own display; no repeated hardcoded card copies.
- All project, education, course, thesis and lab relations validated; drafts/private records excluded from browse/search/build.
- Prefer fewer high-quality components to sprawling boilerplate or a complex frontend framework.
- No React/backend/database/auth/CMS unless a later instruction provides a concrete requirement.
- Make a working interactive beam deflection calculator and validate results numerically.

## Visual and UX conventions

- Modern, technically credible and restrained; creative original visuals, readable typography, strong project imagery based on self-created SVGs or charts.
- Semantic HTML, correct labels, keyboard navigation, focus-visible, descriptive empty states, responsive layout, reduced-motion support, chart text/table equivalent.
- All UI controls must do what they say, without placeholder click handlers or dead links.
- Disclose uncertainty, numerical assumptions and synthetic sample status.

## Workflow

1. Inspect the current repo, git status, dependency setup and command availability.
2. Build in the phase order described in `CODEX_MASTERPLAN.md`.
3. At every milestone, run the relevant available checks; fix failures before continuing.
4. Use descriptive commits *only if the owner has an existing repository/normal workflow*; never push unless explicitly requested.
5. Keep source files and static generated output free of identifying strings, private content and external tracking.
6. End with `README.md` describing local run, test, project/courses/theses authoring, content validation and privacy boundaries.
7. Report completed work, working commands, test output and limitations at handoff.

## Expected npm commands

`npm run dev`, `npm run check`, `npm run lint`, `npm run format:check`, `npm run test`, `npm run test:e2e`, `npm run content:validate`, `npm run privacy:audit`, `npm run build`, `npm run preview`.

Only document a command after it exists and runs. Follow current official package API/version guidance; keep `package-lock.json` checked in.

## Approval gates

**Stop and ask before:** adding real identity/personal or confidential content, sharing repository with others, publishing a site, deploying preview builds to a remote URL, integrating external data/APIs, enabling paid services, collecting visitor data, connecting personal GitHub profiles, or creating an actual domain/brand.

## Final handoff

Provide a concise phase-by-phase report, file tree, local commands, tests actually run (pass/fail), any remaining issues and a recommendation for the next iteration. Do not treat the demo as a launched/public website.
