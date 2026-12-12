# Changelog

All notable changes to plugins in this marketplace are documented here.

This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## codech-case-study

### [1.0.1] — 2026-09-30

**Added:**
- Film soundtrack: `scripts/make_music.py` composes an original, royalty-free ambient bed (pad, sub, soft pulse, a bell on every chapter change, fades); `record_film.py --music auto|none|<file>` muxes it as AAC (default `auto`, timed to the film's real chapter marks)

**Fixed:**
- Film text misplaced (e.g. @ai composer text jumping above the input): film-template layout classes (`.txt`, `.grp`, `.sub`, …) collided with scene classes; all film classes are now `fm-` prefixed
- Film outro cut short: the screencast emits no frames while the outro is static; the recorder now uses the film's `end` marker for the true length
- Larger Codech logo in the film's top-left corner (84 px, 72 px in the social cut)
- Worked example: two new OTSO scenes, `drives` (home → shared drive with classified files) and `actions` (assistant Actions menu → Key facts)
- `make_music.py`: clamp chapter marks that land just before frame 0
- Film timeline couldn't be scrubbed on Cloudflare Pages (no Range support): the player now swaps to a fully downloaded copy in the background, keeping position

### [1.0.0] — 2026-09-29

Initial release. Productizes the OTSO AI Hub portfolio build (landing Results card, case-study page, product film) into a reusable two-mode workflow.

**Added:**
- Mode A · Gather: `references/gather.md`, `assets/pack-template/` (PROJECT_BRIEF + README), `scripts/gather_stats.py` (measured git/code stats), `scripts/capture_screens.py` (plan-driven 2x/mobile/crop screenshots), `scripts/scan_pack.py` (secrets, public IPs, client hostnames, confidential labels)
- Mode B · Build: one `work/<slug>/case.json` per project; `build_case.py` (page + film stage), `upsert_story.py` (landing card via marked blocks), `host_embed.py` (sanitised proposal/prototype copies), `preview_scenes.py`, `record_film.py` (CDP screencast → H.264), `qa_shots.py`, `stage_deploy.py` (guarded deploy + content-type verification)
- Shared vignette engine (`assets/shared/ov.js/css`) with per-project namespaced scenes, case-page styles/script, film template
- References: intake & accuracy rules, case.json schema, vignette authoring, embeds + phone-layout shell, film, deploy protocol, lessons (bugs already hit)
- Worked example: `examples/otso-ai-hub/` (case.json, six scenes)

---

## codech-mockup-design

### [1.6.0] — 2026-12-11

**Changed:**
- Retired the `ui-ux-pro-max` dependency. Phase 1 now uses the taste skill (`design-taste-frontend`, `npx skills add Leonxlnx/taste-skill`): brief signals, one Design Read and three dials per direction, a foundation from its design-system map, and its palette and typography rules. Python is still used by the imagegen helper scripts only.

### [1.4.2] — 2026-06-28

Migrated into the central `codech-marketplace` from the standalone `codech-dev/codech-mockup-design` repo. This is the first release published through the central marketplace; version continues from the standalone's `package.json` (1.4.2) rather than resetting to 1.0.0.

**Contents:**
- `SKILL.md` — 7-phase design workflow (Gather intelligence → Design system → Showcase HTML → Mobile mockup → AI image generation → Present & iterate → Multiple directions + lock)
- `references/differentiation-axes.md` — the 7-axis differentiation checklist for multi-direction comparisons
- `references/showcase-template.md` — self-contained HTML showcase structure
- `references/interactive-prototype-scaffold.md` — Framer Motion + shadcn/ui prototype scaffold
- `scripts/generate_mockup_images.py` — Hugging Face Inference API image generator for hero banners, product shots, lifestyle photos, textures

**Integration:**
- **Requires** `ui-ux-pro-max` for Phase 1 design intelligence queries
- Composes with `codech-project-superpower` (Phase 2 proposal step) and `codech-client-proposal` (consumes the produced `design-system.md`)

**Migration note:**
- Standalone repo `codech-dev/codech-mockup-design` still exists but is not the source of truth going forward. Future updates land here; the standalone repo will be marked as archived / redirect-only in a follow-up.

---

## codech-web-builder

### [0.1.0] — 2026-06-29

Initial release. Productizes the Coway agent-site build arc (taste-skill design + coway-starter deploy) into a reusable, stack-agnostic plugin.

**Added:**
- 5-phase pipeline: Palette → Capture references → Design → Convert → Deploy, with two human gates (after design, before deploy)
- `SKILL.md` lean orchestrator with trigger-focused description and a references/adapters map
- `references/01-palette-from-logo.md` — vision-based palette extraction + fixed token schema with WCAG AA contrast checks
- `references/02-capture-references.md` — Playwright (visual + DOM) + Firecrawl (structured) capture with a degradation ladder
- `references/03-design-handoff.md` — hands tokens + analysis to a taste skill (`design-taste-frontend`/`frontend-design`) as the design engine
- `references/04-conversion-contract.md` — the versioned portable-artifact spec every adapter consumes (stack-neutral seam)
- `references/00-preflight.md` + `scripts/preflight.mjs` — Phase 0 dependency check (required/optional/conditional tiers); stops and asks the user to install missing required skills/tools before any pipeline work
- `references/05-gates-and-qa.md` — the two gates + post-deploy live-screenshot QA
- `references/06-source-images.md` — source real topical images locally (no placeholders, no hotlinking)
- `scripts/fetch-images.mjs` — downloads stock images: Pexels/Unsplash via API key, Openverse (CC, no key) fallback, with license + attribution recorded
- `adapters/static.md` — static site to Cloudflare Pages (universal fallback)
- `adapters/wordpress.md` — maps the artifact onto coway-starter (new skin + provisioner), with unique no-prices SEO
- `scripts/capture.mjs` — Playwright multi-viewport screenshot + DOM dump (dynamic import so usage works without Playwright)

---

## codech-client-proposal

### [1.1.0] — 2026-12-11

Syncs the repo with the installed skill, which had been improved locally on 2026-10-13 but never pushed.

**Added:**
- Step 5 SHARE (now a 7-step workflow): every deployed proposal ships `og-image.jpg` (1200×630, under 300 KB, client-themed card with the Codech sign-off) and `favicon.png` (Codech logo on a navy tile), so WhatsApp / LinkedIn / email previews never show a blank white tile
- `references/share-image.md`, `assets/share-image-template.html`, `assets/favicon-template.html`, `scripts/render-share-image.mjs`
- REQUIRED `<head>` share block in `assets/proposal-skeleton.html` (absolute `og:image` / `og:url`, Twitter card, icons)
- `scripts/deploy.sh` refuses to deploy without `og-image.jpg`, `favicon.png` and an absolute `og:image` tag, and warns above 300 KB
- `references/cloudflare-deploy.md`: note to use `codech-project-superpower`'s protected share when a password is needed together with expiry and tracking

### [1.0.0] — 2026-06-28

Initial release. Extracted from the JY Global AI Portal proposal engagement (Q2 2026).

**Added:**
- 6-step workflow: Discover → Gather → Build → Capture → Deploy → Handoff
- `SKILL.md` entry point with trigger-focused description and references map
- `references/proposal-anatomy.md` — 11-section canonical catalogue with required/optional markers
- `references/visual-idioms.md` — copy-paste markup for eyebrow pills, featured dark cards, browser-chrome mockups, anim-up gates, mobile lightbox, sticky nav active state, stat banner, responsive grid rule
- `references/using-design-system.md` — how to plug per-client tokens into the Tailwind config; locked Codech elements list
- `references/voice-and-copy.md` — short clauses, no puffery rules, banned words list, voice presets, forbidden phrasings table
- `references/screenshot-pipeline.md` — Playwright capture method with MCP variant
- `references/cloudflare-deploy.md` — wrangler workflow with optional Basic Auth middleware
- `references/composing-skills.md` — delegation rules with codech-mockup-design and codech-project-superpower
- `scripts/capture-screenshots.mjs` — Playwright runner that tags mockups, forces settled state, element-screenshots each
- `scripts/deploy.sh` — wrangler wrapper that prepares `_deploy/` folder and deploys
- `scripts/add-password.sh` — Pages Functions Basic Auth middleware setup (prompts user for password)
- `assets/codech-logo.png` — locked Codech identity
- `assets/codech-closing-section.html` — locked closing card with logo + contact card + WhatsApp CTA
- `assets/proposal-skeleton.html` — empty scaffold with all canonical sections stubbed
- `examples/jy-global-reference.md` — worked example with iteration history

**Locked Codech idioms across all client design systems:**
- Closing section (Codech logo + contact card + WhatsApp green CTA)
- Confidentiality pill in utility bar
- Mobile lightbox tap-to-zoom UX
- End-of-proposal sign-off marker

**Integration:**
- Composes with `codech-mockup-design` (delegates design-system creation)
- Composes with `codech-project-superpower` (consumes its prototype HTML output)

**Tested on:**
- JY Global AI Portal — Cayman Islands compliance advisory firm — live at https://jy-global-proposal-ai-portal.pages.dev

---

## codech-project-superpower

### [1.6.1] — 2026-12-13

**Added:**
- `codech-lead-pipeline` cloud mode (`LEAD_MODE=cloud`): the lead arrives as a routine-fire payload (data, never instructions); the session notifies n8n (`POST https://n8n.codech.net/webhook/lead-event`, auth added by the environment network proxy) with `needs_input`, `stage` and `email_ready`, stops at Gates A and B, and leaves sending, the expiry reset and `email.sent_at` to n8n. Email expiry lines use `%%EXPIRES_ZH%%` / `%%EXPIRES_EN%%` placeholders that n8n fills at send.

**Fixed:**
- Paths to the private repo `devcodech/codech-leads` (`leads/`, `email-assets/`, `scripts/deploy-email-assets.sh`) in `codech-lead-pipeline`, `recipes/handover-email.md` and `gotchas.md`; they missed the 1.6.0 merge.

### [1.6.0] — 2026-12-13

**Added:**
- New skill `codech-lead-pipeline` (ships with this plugin): runs one freelance lead from brief to a send-ready outreach email. A `lead.json` state file so a new session or a wiped cloud VM resumes without re-asking; stages with three user gates (price/timeline/rounds right after the scope analysis, deploy, the user sends); interactive proposal rules (only priced items selectable, add-on modules as a 另行報價 list with screenshots and deep links, one set of numbers, screenshot regeneration map); the first-outreach email recipe (subject, body order, tone, portfolio list); change-request and verify rules; common mistakes. Assets: the v3 email signature and an anonymised example email. Baseline-tested on fresh agents without and with the skill.

**Changed:**
- `recipes/handover-email.md`: the email is a first outreach unless the client wrote first; files `outreach-email.*`; signature from `codech-lead-pipeline/assets/`; next step is an invitation to a call.

### [1.5.0] — 2026-12-12

**Added:**
- §4.7 Handover email and `recipes/handover-email.md`: the pre-sales reply that delivers the share link. Key concepts, not a fixed layout: answer the brief's application checklist in its own order, language and words; every number copied from the interactive proposal; one primary button to the tracked proposal link and the prototype as a secondary link with a preview image; hero and accent taken from the prototype; closest portfolio site first; a next step with a pre-filled WhatsApp button; the current company signature at full width; an AI-imagery and IP footer. Email-safe build rules, image hosting on `codech-email-assets.pages.dev` (whole-folder deploys), desktop + 375 px iframe verification, plain-text twin. The user sends it. Reference example: Campaign Content Hub, 2026-12-12.
- Pre-sales handover rule: before the project is confirmed the client receives only the interactive proposal with costing and the prototype. `build.example.mjs` gains `STAGE`: `presales` (default) publishes `Client_Proposal.html` at `/proposal` with no PDF and throws if `Project_Proposal` is still linked; `confirmed` publishes the formal proposal + PDF. Approval gate 9.
- Gotchas: withdrawn page still served for days, pre-sales share exposing the formal proposal, and four handover-email traps (clipped mobile screenshot, rows and signature overflowing on phones, partial asset deploys, blank screenshots of scroll-revealed sections).

**Fixed:**
- `middleware.template.js` sets `cache-control: no-store` on every HTML and PDF response, not only on tracked visits. Pages' edge cache had kept a withdrawn `/proposal` and its PDF for 7 days after redeploys.

### [1.4.0] — 2026-12-11

**Added:**
- Self-contained protected share: `scripts/protected-share/` vendors the toolkit from `codech-mockup-design` (`protect-build.mjs`, `middleware.template.js`, `tracking-schema.sql`, `package.json`, `sites.example.json`) plus `build.example.mjs` (moved from `scripts/share-build.example.mjs`). Expiry page, per-person tracked links, `/_stats` dashboard, obfuscated JS and `noindex` no longer need another plugin.
- Optional password (HTTP Basic Auth, from `codech-client-proposal`) built into the tracking middleware: on when the `PROPOSAL_PASSWORD` secret is set (`set-password.sh`, the user types the password), off otherwise. `/og-image.jpg`, `/favicon.png` and `/robots.txt` stay public so link previews still render; after expiry the 410 page shows instead of a password prompt. Verified end to end on a throwaway Pages project.
- `recipes/protected-share-build.md` rewritten: protection levels, file map, setup, verify (including the password), tracked links, daily use.

### [1.3.0] — 2026-12-11

**Changed:**
- Retired `ui-ux-pro-max`. Track A (app UI) now takes its design direction from the taste skill in **app-UI mode** (§4.2): an operator-focused Design Read, a component language picked from its design-system map (shadcn-style default), dense dials, its universal palette, type and state rules, and none of its landing-only rules. The taste skill is now the single design dependency for both prototype tracks.

### [1.2.0] — 2026-12-11

Track B prototypes and small-lead sizing, from the Campaign Content Hub pre-sales lead (HK agency, 2026-12): a React/shadcn-style prototype of a public microsite was rejected as "too plain, AI slop"; the rebuild with the taste skill and Codex imagegen photography was accepted and shared as a protected link. Backward-compatible: Track A (React app UI) and Phases 1–3, 5 are unchanged.

**Added:**
- `SKILL.md` Engagement Size section: pre-sales lead / standard / large, with what to produce at each size (compact proposal and no Phase 3 for small leads)
- `SKILL.md` §4.0 prototype tracks (A app UI, B experience), §4.4 Track B workflow (design-taste-frontend Design Read + dials, archive previous versions, Codex imagegen batch, distinct layout families, working interactions, prototype controls panel, honest placeholder labels, taste Pre-Flight), §4.5 browser verification on desktop and mobile, §4.6 protected client share
- `templates/experience-prototype-html.md` — Track B locks, skeleton and section patterns (photo hero, accordion slider, theatre player, scroll-lit quote, name list + sticky portrait, bento with tilt, timeline + .ics), working-interaction table, controls panel, admin overlay, pre-hand-over checks
- `recipes/codex-imagegen-batch.md` — parallel one-image-per-call Codex batch, LOOK/PORT prompt lines, faceless content stills vs consistent portrait sets
- `recipes/protected-share-build.md` — prototype at `/` + proposal at `/proposal` + PDF on one expiring, tracked Cloudflare Pages link; tracked-link creation via curl
- `recipes/proposal-build-pipeline.md` — Markdown → A4 HTML → PDF → contact sheet, flow pagination with targeted breaks
- `scripts/`: `build_proposal.py`, `export_pdf.sh`, `contact_sheet.py`, `run-imagegen.example.sh`, `to_webp.py`, `share-build.example.mjs`, `og-share-image.example.html`, `make_favicon.py`
- `templates/proposal-structure.md` Compact mode (19 sections kept, N/A in one line, Content Intake for §9, quotation in §12, no internal files, honest relevant-work appendix)
- `gotchas.md`: Track B (class-name collision, `[hidden]` override, 3-line hero, clipped mobile actions, off-accent buttons, YouTube on `file://`, no H.264 in Playwright, MCP screenshot paths), share build (inline JS not obfuscated, secret CR/LF), proposal build (page-per-section PDFs, front-matter colons)
- New trigger phrases (lead proposal + prototype, landing/campaign prototype, "rework the plain prototype", "share it with the client"), approval gate 8 (explicit go-ahead before publishing a share link)

### [1.1.0] — 2026-06-29

Phase 5 — Production Development extension. The skill now carries an approved pre-dev package through into a shipping production codebase, not just to the prototype. Backward-compatible: Phases 1–4 are unchanged.

**Added:**
- Phase 5 — Production Development section in `SKILL.md`: master implementation plan, gated TDD sub-plan loop, foundation/auth/module universal (stack-agnostic) patterns, CLAUDE.md + cross-session-memory + pixel-diff discipline, Phase 5 approval gates
- `templates/master-plan-structure.md` — 11-section master implementation plan
- `recipes/pixel-diff-harness.md` — cross-platform Playwright visual-regression setup
- `recipes/backend-crud-module-fastapi.md` — CRUD module reference impl (FastAPI + SQLModel + Alembic)
- `recipes/field-level-encryption-python.md` — AES-256-GCM + AES-256-SIV reference impl
- Phase 5 trigger phrases ("ready to proceed development", "scaffold the monorepo", "build the X module"; `docs/` with FSD/SAD/TDD/SRS present)

**Changed:**
- `README.md` + both manifests updated from "4-phase, ends at prototype" to the full 5-phase end-to-end workflow; removed the now-false "production code generation / real backend — NOT in scope" lines

**Integration:**
- Phase 5 additionally orchestrates `superpowers:writing-plans`, `superpowers:executing-plans`, `superpowers:subagent-driven-development`, `superpowers:finishing-a-development-branch`

**Tested on:**
- CGG Agricultural ERP — drove the production build through 20+ gated TDD sub-plans to a live staging deployment

---

### [1.0.0] — 2026-05-21

Initial release. Extracted from the CGG Agricultural ERP engagement (2026).

**Added:**
- 4-phase workflow: Ingest → Proposal → Pre-dev Docs → PoC Prototype
- `SKILL.md` orchestrator with phase decision tree and approval gates
- `gotchas.md` with 20+ battle-tested fixes from real engagement
- `templates/proposal-structure.md` — 19-section proposal template with bilingual conventions
- `templates/pre-dev-docs-structure.md` — FSD/SAD/TDD/SRS templates with ID schemes
- `templates/poc-prototype-html.md` — Single-file React + Tailwind + Framer Motion scaffold
- `recipes/pdf-export.md` — Chrome headless PDF export with all flags documented
- `recipes/architecture-diagram.md` — Inline SVG architecture diagram conventions
- Industry adaptations: agriculture, finance, healthcare, e-commerce, SaaS
- Locale adaptations: Trad Chinese, Simp Chinese, Japanese, English

**Integration:**
- Orchestrates `docx`, `superpowers:brainstorming`, `ui-ux-pro-max:ui-ux-pro-max`

**Tested on:**
- CGG Agricultural ERP (Hong Kong, Trad Chinese, AI-enabled, ~6-month engagement)

---

## Versioning policy

| Version bump | Trigger | Example |
|---|---|---|
| **Patch (1.0.x)** | Bug fixes, typos, gotcha additions, minor template polish | Add a new entry to `gotchas.md` |
| **Minor (1.x.0)** | New templates, recipes, optional features; backward-compatible | Add a `templates/test-plan-structure.md` |
| **Major (x.0.0)** | Breaking changes to workflow phases, file conventions, or skill name | Restructure phases or rename outputs |

## Update workflow

When updating a plugin:

1. Edit the relevant files
2. Bump the version in **both** manifests:
   - `.claude-plugin/marketplace.json` → `plugins[N].version`
   - `plugins/<plugin>/.claude-plugin/plugin.json` → `version`
3. Add a CHANGELOG entry above
4. Commit with conventional commit message (`feat:`, `fix:`, `docs:`, etc.)
5. Push to `main`
6. Notify team to run `/plugin marketplace update codech-marketplace`
