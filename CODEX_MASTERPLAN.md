# CODEX MASTERPLAN — Anonymous Engineering Portfolio

**Version:** 1.0 — 2026-10-11  
**Status:** Approved as a planning baseline; implementation may begin locally.  
**Working title:** `Technical Portfolio` (**placeholder, not a brand or a domain**).  
**Language:** Interface and code documentation in English; easily extensible for Norwegian later.  
**Release mode:** **LOCAL-ONLY**. No public site, domain, public repository, automatic deployment, or personally identifying content.

> **Mission for Codex:** Build a complete, polished, responsive **anonymous demonstration version** of a technical portfolio for an engineering / computational science professional. Implement functioning pages, content architecture, one genuinely working engineering demo, tests, documentation and local preview. Use only clearly labeled synthetic content until the owner explicitly supplies and approves real content. Do not publish anything.

---

## 0. Non-negotiable guardrails

1. **PRIVACY FIRST.** Do not include or infer the owner's name, initials, usernames, address, city, employer, school affiliation, dates, CV, contact details, photograph, social links, achievements, grades, unpublished research, job history or other identifiable information in site text, metadata, image alt text, page source, JSON, generated files, `package.json`, repository description, screenshots or sample files. Use anonymous, obviously fictional examples marked `Sample content`.
2. **NO PUBLICATION.** Do not enable GitHub Pages, Vercel, Netlify, Cloudflare deployments, preview services, telemetry or analytics. Do not add `.github/workflows/deploy.yml`, domain configuration (`CNAME`), auto-deploy settings or a public URL. Do not push, create public repositories, connect external services or register a domain. Only add non-deploy CI workflow if the existing repository and user authorization permit it.
3. **NO AUTHENTIC OR PROTECTED MATERIAL.** Never include university slides, lecture transcripts, audio/video, unpublished theses, workplace data, third-party copyrighted graphics, private repositories or private files as placeholders. Use generated local SVGs and synthetic data. No secrets in commits or frontend assets.
4. **DO NOT OVERENGINEER.** No login, database, CMS, Python web server, React, Svelte, payments or AI chatbot in the initial release. Astro + TypeScript + ordinary CSS and focused client-side interactions are sufficient. Later features may be documented, not silently implemented.
5. **REAL FUNCTIONALITY.** Every visible button, link, filter, search and interaction must work. Do not build fake dashboards or nonfunctional controls. Do not advertise unfinished functionality as available.
6. **NO COPYCAT DESIGN.** The owner has mentioned examples solely as *general visual first impressions*, not design specifications. Deliver an original visual language; do not copy another portfolio's layout, artwork, source code or animations.
7. **SUBTLE RETRO ONLY.** A very faint pixel/early-computing reference in one or two visual accents is acceptable. This is a modern professional engineering site, **not** a pixel-art theme, retro game UI or agent-avatar application.
8. **ACCESSIBLE BY DEFAULT.** WCAG 2.2 AA target; full keyboard usage, reduced-motion support, sufficient contrast, mobile usability, meaningful labels, and no hover-only essential information.
9. **PRESERVE EXISTING WORK.** Inspect the repository before initializing anything; do not overwrite unrelated files, remove repositories, rewrite Git history, or change global git configuration.
10. **HUMAN APPROVAL GATES.** Moving to real personal content, making a repository public, enabling deployment, integrating external accounts, or adding paid services requires an explicit new instruction from the owner.

**Release architecture principle:** The site source is a private development product; the content pipeline must make it straightforward to substitute real content later. `robots.txt`/`noindex` are *not* privacy controls; remaining unpublished is the privacy control.

---

## 1. Product goals and success criteria

### 1.1 Product vision

A modern, fast, technically credible portfolio that serves four purposes:
- **Professional profile:** Introduce technical interests and working approach without pretending to be a résumé in the anonymous version.
- **Engineering projects:** Explain technical problems, methods, modeling, implementation, verification, evidence, results and limitations.
- **Academic record:** Represent *multiple degrees and continuing education*, optionally show *individual courses* with credits, topics and linked projects, and publish approved **Bachelor/Master/Doctoral** thesis overviews over time.
- **Interactive Engineering Lab:** Let visitors explore genuine calculations or analyses in browser-based demonstrations backed by transparent equations and working tests.

### 1.2 Target audiences

1. Technical recruitment / hiring managers who spend 30–90 seconds scanning a page.
2. Engineering specialists who want detailed methods, equations, constraints, results and validation.
3. Software/data teams who want working code, automated tests, documentation and GitHub links *when approved*.
4. Academic readers who want thesis abstracts, methodologies, bibliographic links and technical conclusions.

### 1.3 Quality bar

- Compelling landing view with clear positioning and 2–3 credible **synthetic example** project previews.
- A visitor can find a relevant project within two clicks; projects are browsable by discipline/topic.
- Degree → course → project and degree → thesis navigation is supported where matching data exist.
- All thesis levels share a consistent schema, but empty/future doctorate sections **are not displayed as real achievements**.
- Site can add one new project or course via a content file without editing page components.
- At least one fully operational, validated interactive engineering calculation.
- No fake downloadable CV, dead buttons, imaginary employer experience, real contact links or third-party analytics.
- Local installation and preview work on a clean machine from committed sources.

### 1.4 Out of scope for v1

Production publication; personal branding/domain/name/logo/portrait; real CV/contact form; social media integrations; server-side Python; AI agent interface; searchable lecture archives; client login; payment processing; user uploads; headless CMS; 3D/WebGL just for decoration; multi-language translations; blog unless useful content exists.

---

## 2. Technical architecture

### 2.1 Recommended stack

| Concern | Choice | Why |
|---|---|---|
| Framework | **Astro**, static output | Fast, componentized, suited to content-first sites |
| Language | **TypeScript**, strict mode | Typed content, computations, predictable refactoring |
| Styling | Plain CSS with custom properties/tokens; optional CSS modules | Original, maintainable style without framework lock-in |
| Content | Astro Content Collections with `glob` loaders and Zod schemas | Markdown/MDX documents, typed metadata, validated relationships |
| Rich technical writing | Markdown first, MDX for embedded components; math extension only where required | Easy authoring and reproducible content |
| Browser interaction | Accessible vanilla TS islands | Minimal JS shipped, no unnecessary React |
| Computation | Browser TS in v1; optional precomputed Python/Plotly artifacts later | Real demos without server costs |
| Testing | `astro check`, TypeScript, ESLint, Vitest, Playwright | Static + logic + end-to-end coverage |
| Accessibility | Semantic HTML, axe checks, manual keyboard review | Robust for different input methods |
| Build + package manager | npm, checked-in lockfile | Simple onboarding on Windows / VS Code |
| Hosting (LATER ONLY) | GitHub Pages may be selected after explicit approval | Straightforward static hosting |

Prefer current supported stable releases at implementation time; use official package guidance. Do not freeze the architecture to historical version numbers. Avoid unneeded dependencies, external scripts or CDN fonts. Record runtime requirements in `.nvmrc` or `.node-version` based on a supported Node LTS.

### 2.2 Architectural rules

- Pre-render all ordinary pages.
- Single source of truth: **structured content files** (no duplicate card text hardcoded in pages).
- Keep presentation components independent of content source IDs.
- All paths generated from slugs; use a shared URL helper that can later accommodate GitHub Pages `base` prefixes.
- Render only entries permitted by `visibility` and `publicationState`; a draft must never silently appear in public output.
- Prefer text, accessible CSS and local vector art over large hero videos/images.
- Site must still provide core navigation when JavaScript is disabled; enhanced features may require JS and show clear fallback.
- Do not use runtime APIs requiring a server.
- Keep project/research content and design theme separate so both can evolve independently.

### 2.3 Proposed repository layout

```text
engineering-portfolio/
├── AGENTS.md
├── CODEX_MASTERPLAN.md
├── README.md
├── CHANGELOG.md                       # optional
├── package.json
├── package-lock.json
├── astro.config.mjs
├── tsconfig.json
├── src/
│   ├── content.config.ts              # collections + typed schema
│   ├── content/
│   │   ├── projects/                  # sample *.md / *.mdx
│   │   ├── theses/                    # sample *.md / *.mdx
│   │   ├── degrees/                   # sample *.md / *.mdx
│   │   ├── courses/                   # sample *.md / *.mdx
│   │   └── labs/                      # metadata for actual demos
│   ├── data/
│   │   ├── toolbox.ts                 # nonpersonal technical categories
│   │   └── navigation.ts
│   ├── components/
│   │   ├── layout/                     # Header, Nav, Footer, Container
│   │   ├── ui/                         # Button, Card, Badge, Tag, Breadcrumbs
│   │   ├── projects/                   # Cards, FilterBar, Methodology
│   │   ├── research/                   # ThesisSummary, EvidenceBlocks
│   │   ├── education/                  # DegreeSection, CourseList
│   │   └── lab/                        # Demo components, chart accessible table
│   ├── layouts/
│   │   ├── BaseLayout.astro
│   │   └── ArticleLayout.astro
│   ├── pages/
│   │   ├── index.astro
│   │   ├── projects/index.astro
│   │   ├── projects/[slug].astro
│   │   ├── research/index.astro
│   │   ├── research/[slug].astro
│   │   ├── education/index.astro
│   │   ├── lab/index.astro
│   │   ├── lab/[slug].astro
│   │   ├── toolbox.astro
│   │   └── 404.astro
│   ├── styles/
│   │   ├── tokens.css
│   │   ├── global.css
│   │   └── utilities.css
│   ├── lib/
│   │   ├── content.ts                 # visibility + cross-reference helpers
│   │   ├── routes.ts
│   │   ├── search.ts
│   │   └── engineering/beam.ts        # real, unit-tested computation
│   └── assets/                         # local illustrations / icons
├── public/
│   └── favicon.svg                    # neutral, original, nonpersonal
├── scripts/
│   ├── validate-content.mjs
│   └── audit-privacy.mjs
├── tests/
│   ├── unit/
│   └── e2e/
└── .github/workflows/ci.yml           # optional build/test only, no deploy
```

Structure is guidance, not a mandate to create every empty directory or boilerplate component. Simplify when the implementation is clearer.

---

## 3. Information architecture / user journeys

### 3.1 Primary navigation (maximum 6 items)

| Path | Purpose | Essential UI |
|---|---|---|
| `/` | Home | Positioning, featured projects, featured lab, pathways into education/research |
| `/projects` | Projects | Search/filter/sort project cards; clear status + domains |
| `/research` | Research & Theses | Bachelor / Master / Doctoral thesis overviews when data actually exist |
| `/education` | Education | Degrees, continuing education, optionally expand courses, related thesis/projects |
| `/lab` | Engineering Lab | Fully functional interactive experiments and explanations |
| `/toolbox` | Methods & Tools | Tools/approaches, each tied to evidence rather than decorative badges |

Do **not** show an `About / Contact / CV` menu until the owner permits identity details. A neutral `Approach` section can live on the landing page. Reserve future `/about` support in architecture, not in visible navigation.

### 3.2 User journeys

- **30-second recruiter:** Home → one featured project → outcomes and methods → (later) optional GitHub link.
- **Technical reviewer:** Project card → case study → equations, assumptions, verification, charts, limitations → relevant code/reference.
- **Academic reader:** Research → thesis level → abstract/method/findings/limitations → link to public PDF only when authorized.
- **Course review:** Education → degree → expandable relevant coursework → course overview/linked project.
- **Hands-on visitor:** Engineering Lab → set numeric inputs → validated calculation + visualization → explanation of assumptions.

### 3.3 Proposed project case-study template

1. One-sentence summary + project status + technical categories.
2. Problem / context (specific, not exaggerated).
3. Objectives and success criteria.
4. Methods / architecture / apparatus.
5. Data and assumptions.
6. Implementation (technical details and reproducibility).
7. Verification / validation / uncertainty.
8. Findings with plots, numbers and captions.
9. Limitations and lessons learned.
10. Related coursework / degree / research / tools / code links if explicitly approved.

### 3.4 Proposed thesis template

1. Level: bachelor / master / doctoral; completion/publication status.
2. Title, field, affiliation (**all withheld in anonymized sample mode unless fictional and visibly labeled**).
3. Abstract / keywords / research questions.
4. Background and contribution.
5. Methodology / experiments / computational model.
6. Results (figures/data, if cleared for publication).
7. Discussion, limitations, uncertainty.
8. Conclusions and future work.
9. Citation and official publication link **only after approval**.
10. Related projects/tools/coursework.

**Rule:** Keep a generic doctoral thesis content type for future-proofing but do not imply the owner has a doctorate or display a populated PhD project.

### 3.5 Education behavior

- Degree and continuing-education cards: qualification type, discipline, optional institution, dates, ECTS/credits, status, skills/topics, thesis link, notable work.
- Courses can be displayed selectively, not necessarily every course; allow grouping and filtering by subject.
- Clicking a course can reveal an inline summary, learning outcomes, methods, tools and related portfolio work; create a full course page only if substantial publishable content exists.
- No empty credential badges, inflated proficiency levels or invented accomplishments.
- Users can distinguish `completed`, `in_progress`, `planned` and `not_public`.

---

## 4. Typed content model

Implement **Astro Content Collections** using current API (`defineCollection`, `glob`, Zod, content references or equivalent checked relationships). Concrete fields may be refined during implementation; preserve these semantics.

### 4.1 Shared fields

- `id` (slug, stable), `title`, `summary`, `tags[]`, `featured` (boolean), `visibility`: `draft | ready`.
- `contentKind`: `sample | verified` (distinguishes fabricated synthetic samples from owner-approved real materials).
- `updatedAt` (optional, never invent personal dates).
- `heroImage` (optional approved/local), `heroAlt` (required when image exists).
- `relatedIds` validated at build time; warn rather than create broken links.
- Optional `links[]` with `label`, `url`, `kind`, `approved` flag. External links render only after explicit approval.

### 4.2 `projects`

`slug, title, summary, discipline[], technicalTopics[], technologies[], methods[], status, impactStatement?, featured?, relatedCourses[], relatedTheses[], repoLink?, demoLink?, visibility, contentKind` plus rich Markdown sections. Results and metrics must come from approved source or be marked synthetic examples.

### 4.3 `degrees`

`slug, qualificationLevel (bachelor|master|doctoral|continuing|certificate|other), discipline, institution?, status, startYear?, completionYear?, credits?, courseIds[], thesisId?, highlights[], visibility, contentKind`. No compulsory institution/date in anonymity mode.

### 4.4 `courses`

`slug, title, code?, discipline[], degreeIds[], credits?, status, keyTopics[], methods[], technologies[], relatedProjects[], visibility, contentKind`. Optional grade only if owner later opts in; do not include now.

### 4.5 `theses`

`slug, level, title, academicStatus (planned|ongoing|completed), publicationStatus (private|approved-summary|published), degreeId?, researchAreas[], abstract?, questions[], methodologies[], findings[], conclusions[], limitations[], artifacts[], relatedProjects[], visibility, contentKind`. Ensure `approved-summary` and `published` require deliberate consent; hidden/private theses never appear in generated output.

### 4.6 `labs`

`slug, title, scientificDomain, overview, inputs, outputUnits, assumptions, validationNotes, implementationId, visibility, contentKind`; actual calculations remain in tested TypeScript modules rather than Markdown strings.

### 4.7 Content rules

- Clearly label the *entire anonymized site* as a **demonstration using synthetic sample content**, without making it ugly.
- Provide 2–3 complete, intentionally fictional **engineering sample** projects, 1–2 fictional degree cards, 2–4 fictional course records and **one synthetic thesis demo**. These are UI test fixtures, not claims about the owner.
- Omit any data pretending to be the owner's personal history. In particular do not seed names of real institutions, employers or identifiable dates.
- Never generate a synthetic fake university thesis PDF that could be mistaken for a real academic record.
- Use content validation to detect missing refs, bad slugs, invalid dates, duplicate IDs, broken internal URLs and non-approved links.
- `visibility: draft` always excluded from generated browse/search indexes; only deliberately marked, clearly labeled sample records show in local preview.

---

## 5. UX and visual design specification

### 5.1 Look and feel

**Visual character:** Thoughtful, precise, confident, modern, engineering-led, restrained—not a generic template, game UI, stock-photo landing page or cyberpunk novelty.

- Strong typography and hierarchy; spacious but information-dense when appropriate.
- Consistent spacing and grid, intentional negative space, carefully composed project cards.
- Sophisticated dark and light palettes using CSS variables; dark mode may be initial, persist theme preference locally *only* after implementing a correct accessible toggle.
- One controlled accent hue, plus semantic success/warning colors. No decorative rainbow badges.
- Hero uses original diagrammatic art: small signal traces, schematic mesh, equation motifs, or a self-authored SVG technical grid. No unrealistic industrial imagery.
- Navigation and cards should work equally well for touch, keyboard and mouse.
- Project pages should resemble good technical reports; typography for formulas, code, measurements and captions matters more than animation.

### 5.2 Interaction design

- Card hover: modest elevation/highlight (not dramatic 3D transforms).
- Tool label focus/hover: optional evidence tooltip or explanation. Mouse behavior mirrored via focus/tap.
- Filter/search: actual live filtering with an `aria-live` results summary, clear/reset, empty state, URL query support where practical.
- Theme toggle, if shipped: proper accessible name, no flash on load, respects OS default.
- Optional subtle SVG reaction in hero; ensure no unnecessary render loop.
- `prefers-reduced-motion`: disable nonessential movement. Avoid autoplay and motion-dependent explanations.
- Tiny retro accent: optional pixel-grid mark, pixel-style micro-icon or one easter egg. **Never pixel font for normal reading, no game avatar, no repeated 8-bit art.**

### 5.3 Page-by-page details

**Home:** clear discipline sentence, short description without individual identity, two meaningful CTAs (`Explore projects`, `Open Engineering Lab`), curated featured content, method/skill pillars supported by examples, latest sample work; no fake client logos or exaggerated statistics.

**Projects listing:** featured + all items; multiple discipline filters, status labels, technology tags, search; cards show question/problem and approach rather than just skill logos.

**Project detail:** responsive article with optional local TOC, readable equations, figures, captions, validation, callouts for assumptions and limitations, related content.

**Research:** clear thesis levels, status and publication permissions, research summaries. Hide empty levels. No download UI unless a real approved asset is present.

**Education:** credential timeline/cards + expandable selected coursework, optional credit values, completion status, hyperlinks to related project/research documents. Keep the initial page concise.

**Lab:** working calculator/demonstrator with visible units, parameter range checks, interpretation, equation, graph and tabular equivalent; clear assumptions.

**Toolbox:** categories (Languages, Numerical Methods, Data/ML, Engineering, Developer Tooling). Describe *applications/evidence*, not unverified "expert" ratings. Hide external vendor logos if licenses unclear.

**404:** branded, useful route back to content.

### 5.4 Responsiveness and accessibility

Target 360px phones through large desktop; no horizontal overflow; tap areas >= 44 CSS pixels where practical; semantic landmarks and heading order; skip link; visible focus; accessible inline validation; chart textual summary/table; contrast target WCAG 2.2 AA; avoid accessibility claims unsupported by testing. Prefer system fonts to remote assets and minimize layout shifts.

---

## 6. Engineering Lab — required working v1 module

Build **Cantilever Beam — Tip Load Deflection** as a fully operational **educational** demo, using synthetic input and analytical equations. This offers a genuine engineering example without personal data, backend or fabricated AI.

### 6.1 Governing model

Euler–Bernoulli, linear elastic cantilever beam with an end point load:

\[\delta_{tip} = \frac{F L^3}{3 E I}\]

Deflection curve measured from fixed end at position `x`:

\[y(x) = \frac{F x^2 (3L-x)}{6 E I},\quad 0 \leq x \leq L\]

Choose positive deflection downward as a plotting convention. Handle conversion with one shared internal SI representation:
- `F` in N
- `L` in m
- `E` in GPa (convert `* 1e9` to Pa)
- `I` in mm⁴ (convert `* 1e-12` to m⁴)
- show final deflection in mm (convert `* 1000`)

### 6.2 Behavior

- Inputs with real bound labels, units and inclusive permitted ranges. No zero/negative `L`, `E` or `I`; sensible defaults and no invalid division.
- Formula + derivation/assumptions, clear calculation result, responsive deflection curve and accessible numeric table.
- Include a simple analytical reference test; example `F = 1000 N`, `L = 2 m`, `E = 200 GPa`, `I = 8,000,000 mm⁴` → **approximately 1.6667 mm** tip deflection (check independently).
- Unit tests: zero load, monotonic increase with force and length, decrease with E and I, `y(0)=0`, `y(L)=delta_tip`, invalid values rejected, finite outputs.
- State limitations explicitly: small-deflection linear elastic beam theory; not a structural safety/design certification tool.
- Computations in `src/lib/engineering/beam.ts` with no DOM coupling.

**Optional second module later:** Synthetic pump-condition trends generated offline with Python and published as approved sample JSON/Plotly chart. It is not part of acceptance for first working version.

---

## 7. Quality, performance, and safety

### 7.1 Recommended scripts

Implement working npm scripts (adapt naming to chosen tools):

```bash
npm run dev                 # local development server
npm run check               # astro check + TS
npm run lint                # ESLint
npm run format:check        # Prettier or equivalent
npm run test                # Vitest unit tests
npm run test:e2e            # Playwright (at least Chromium)
npm run content:validate    # content integrity and broken refs
npm run privacy:audit       # block obvious personal/external leaks, manual check still needed
npm run build               # static output only
npm run preview             # local production preview
```

Note: scripts named above must actually exist if documented. Do not create inert aliases or claim tests passed if the runtime lacks browsers/dependencies.

### 7.2 Automated and manual testing

- **Unit:** beam mathematics/units/validation; content helpers; filtering and link builder.
- **Content integrity:** all crosslinks valid; no draft leaks into pages or search index; sample labels visible; slug uniqueness.
- **E2E:** nav + back, project filter/search/empty/reset, education accordion keyboard, thesis details, lab calculations, theme mode (if implemented), 404.
- **Responsive:** automated smoke screenshots or asserts at ~375, ~768, ~1440 CSS px; no clipped content/overlapping controls.
- **Accessibility:** keyboard-only smoke tests, focus visible, semantics, accessible charts, automated axe core sweep; any known issues documented.
- **Privacy:** reject suspicious `mailto:`, phone-like strings, real-name placeholders, analytics endpoints, remote image/font loads, public profile handles, private data file patterns and deploy config. Static auditing is only a backstop, not proof of anonymity.
- **Security:** no dynamic untrusted HTML injection, sanitized URLs, no secrets in browser JS, no third-party tracking; locked dependencies; `npm audit` findings evaluated rather than blindly fixing with breaking updates.
- **Performance:** prefer minimal JS, responsive images, avoid heavy rendering. Aspirational Lighthouse >= 90 in Performance, Accessibility, Best Practices and SEO on representative pages, except when local noindex/SEO intentionally disabled; document measurement conditions.

### 7.3 Continuous integration — NON-DEPLOY ONLY

Only after local quality checks work, add optional `.github/workflows/ci.yml` that runs npm clean install, check, lint, format, unit, content, privacy and build. If e2e browsers can be reliably installed, add Playwright. **Never create a publish/deploy job**. Do not turn a private repo public. Do not change owner settings. Github Actions can be added later if user has not yet created the repo.

### 7.4 Documentation

`README.md` must include: what it does, anonymous sample warning, stack, prerequisites, how to run/test, where content lives, how to add a project/course/thesis, screenshots from anonymous demo only, privacy + non-deployment guarantee, license TBD, future publication checklist. Keep `AGENTS.md` as agent-specific conventions and `CHANGELOG.md` optional.

---

## 8. Phased implementation with gates

**Execute phases in order.** Each phase ends with a working build, tests relevant to the phase, descriptive Git commit *if working in an initialized repo*, and a short summary of work, checks and remaining limitations. Do not push without user authorization. Keep commits small and topical. If Codex is unable to finish a phase, leave the repository in a runnable state and list the exact blocker.

| Phase | Deliverables | Gate: must be true |
|---|---|---|
| **P0 – Inspect and protect** | Inspect cwd/git tree/runtime; identify existing files; document privacy constraints; choose Node LTS | No unrelated files changed, no remote publication configured |
| **P1 – Scaffold** | Astro TS strict + MDX only if needed + CSS token system + npm scripts + core layouts | Dev server and static build work, no exposed information |
| **P2 – Visual foundation** | Original branded-anonymous header, responsive home, footer, cards, 404, optional theme toggle | Clean desktop/mobile; nav works by keyboard |
| **P3 – Data/content** | Typed collections; content fixtures; Projects, Research, Education, Toolbox, detail templates, internal reference validation | New entry requires only a content file; no fake achievements presented as facts |
| **P4 – Interactions** | Filters/search, URL state (where practical), course expanders, accessible microinteractions, related-content linking | Functional controls and e2e coverage; reduced motion respected |
| **P5 – Engineering Lab** | Beam calculator, plotted deflection curve, explanation, unit conversion, test suite | Verified numerical answer and edge-case behavior |
| **P6 – QA/security** | Lint/format/typecheck/unit/e2e, accessibility/performance review, privacy audit, responsive check, CI no deploy | All runnable local checks pass or limitations recorded |
| **P7 – Documentation and handoff** | Complete README, usage guide, adding-content guide, anonymization checklist, screenshots (if available), change summary | Another developer can clone, install, preview, edit content and test |
| **P8 – Future release (NOT AUTHORIZED)** | Naming, real content review, legal clearance, domain, hosting, optional SEO/contact/analytics | **Do not execute without a separate explicit user instruction** |

### 8.1 Recommended milestone commit messages

```text
chore: scaffold anonymous Astro portfolio
feat: implement responsive design system and site shell
feat: add typed academic and project content collections
feat: build portfolio, research and education views
feat: add accessible search filters and microinteractions
feat: add tested beam deflection engineering lab
chore: add tests, accessibility fixes and privacy checks
docs: complete local setup and content authoring guide
```

Only commit if inside a proper repository and no unauthorized external effect. Do not manipulate git identity or sign commits with a fabricated author.

### 8.2 Codex operating procedure

1. Read this masterplan and `AGENTS.md` fully. Check the existing directory and current commands.
2. Create an internal task list and execute **P0→P7**, skipping only features genuinely inapplicable.
3. Do not get stuck on questions about domain, name or identity; use privacy-safe defaults defined here.
4. Build real code rather than a slideshow/mockup. When introducing interaction, implement its behavior before decorating it.
5. Prefer shared schema and components to copy/paste project pages.
6. After each meaningful phase, run the available relevant checks, fix regressions, and summarize actual results.
7. If environment prevents Playwright/browser testing, attempt appropriate install within permitted permissions and document exact commands needed; never claim passing tests you could not run.
8. Keep the generated site local. No repository push or deployment.
9. At end, provide exact commands for local preview, changed-file summary, test outcomes, unresolved issues and recommended next step.

---

## 9. Functional acceptance checklist (definition of done)

- [ ] Anonymous `Technical Portfolio` landing page feels complete and intentional.
- [ ] Every route loads locally, including functional 404 page.
- [ ] Layout works at mobile, tablet and desktop sizes.
- [ ] Project cards come from typed content data and open complete case-study pages.
- [ ] Research page handles thesis levels and publication/status semantics accurately; no fictional doctoral claims.
- [ ] Education can display multiple degrees and selectively expand courses; crosslinks work.
- [ ] Toolbox references evidence/usage rather than fake skill levels.
- [ ] Filtering/search actually returns correct results and clear empty states.
- [ ] At least one mathematics-based Engineering Lab demo works, with valid units and accurate tests.
- [ ] Visible controls work on click, keyboard, and touch; hover effects aren't essential.
- [ ] Optional tiny retro reference does not dominate the professional design.
- [ ] Synthetic sample material is clearly labeled and does not pretend to describe the owner.
- [ ] No domain, PII, identity claims, external tracking, social links or public deployment have been added.
- [ ] Formatting, checks, tests, privacy and build pass to the degree supported by environment.
- [ ] README explains setup and how to add content independently from page components.
- [ ] Final answer includes precise commands and known limitations.

---

## 10. Later enhancements (backlog, do not implement automatically)

1. Replace synthetic content one item at a time after owner approval and rights review.
2. Incorporate technical report exports from Jupyter/Quarto and interactive Plotly.
3. Add verified project demo repos and read-only project dashboards.
4. Advanced content search and topic maps once dataset warrants it.
5. Norwegian/English language switch with reviewed translations.
6. Public résumé, contact mechanisms and profiles only after owner shares/approves them.
7. Carefully designed analytics only if privacy-friendly and requested.
8. Publishing via GitHub Pages, Cloudflare Pages or similar; select domain only later.
9. A separate, private study hub if useful. Do **not** merge private slides, transcripts, videos and assignments into the public portfolio source.

---

## 11. Reference documentation (read as needed, do not copy templates blindly)

- Astro: https://docs.astro.build/
- Content Collections: https://docs.astro.build/en/guides/content-collections/
- MDX: https://docs.astro.build/en/guides/integrations-guide/mdx/
- Astro testing: https://docs.astro.build/en/guides/testing/
- Astro GitHub Pages (future only): https://docs.astro.build/en/guides/deploy/github/
- Playwright: https://playwright.dev/docs/intro
- Accessibility: https://www.w3.org/TR/WCAG22/

**The publication procedure above is documentary only and not authorization to deploy.**
