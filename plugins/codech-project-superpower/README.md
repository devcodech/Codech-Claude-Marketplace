# Codech Project Superpower

> A Claude Code skill that turns raw requirement docs into a complete pre-development deliverable set — proposal → FSD/SAD/TDD/SRS → interactive prototype — and then carries the approved package through into production development. The Codech client-engagement workflow, end to end, packaged.

**Version:** 1.6.1 · **License:** MIT · **Status:** Production

---

## What this skill does

A 5-phase workflow that takes you from "client just sent over their requirements docs" all the way to a shipping production codebase — without leaving Claude Code.

```
Phase 1 — Ingest         (read .docx / .pdf / images / meeting notes)
   ↓
Phase 2 — Proposal       (MD → styled HTML → A4 PDF, bilingual if needed)
   ↓                      [APPROVAL GATE]
Phase 3 — Pre-dev docs   (FSD, SAD, TDD, SRS with full traceability)
   ↓
Phase 4 — PoC Prototype  (Track A app UI: React + Tailwind + Framer Motion
                          Track B public pages: taste skill + Codex imagegen
                          → protected client link)
   ↓                      [PRE-DEV SIGN-OFF GATE]
Phase 5 — Production      (master plan → gated TDD sub-plans → live system;
           Development     prototype becomes the pixel-diff contract)
```

**Phases 1–4 are the pre-development engagement** (signed off by the client before any code is written). **Phase 5 is long-running production development** — a series of small, gated, test-driven sub-plans. Each phase is gated; you always wait for explicit approval before advancing.

## Companion skill: `codech-lead-pipeline`

Ships with this plugin (since 1.6.0). For a freelance lead (Freehunter brief), it runs the pre-sales part of this workflow in a fixed order: intake → scope analysis → Track B prototype → interactive proposal → protected share → first-outreach email. It keeps a `lead.json` state file so a new session or a cloud VM can resume, stops for the user at three points (price/timeline/rounds, deploy, sending), and carries the costing, email and screenshot rules learned on real leads. Assets: the v3 email signature and an example outreach email.

## When the skill triggers

Automatically, based on what the user says:

| You say | Skill activates |
|---|---|
| "Generate a project proposal from these docs" | Phase 1 + 2 |
| "Scope this project" | Phase 1 + 2 |
| "What documents should we prepare before development?" | Phase 3 |
| "Draft the FSD" / "create the SRS" | Phase 3 (specific doc) |
| "Build a PoC prototype" / "design the UI" | Phase 4 |
| "Build the proposal and prototype for this lead" (small job) | Phase 1 + compact Phase 2 + Phase 4 Track B |
| "Prototype the landing page / campaign site / microsite" | Phase 4 Track B (taste skill + Codex imagegen) |
| "The prototype looks plain / AI slop, rework it" | Phase 4 Track B (previous version archived first) |
| "Share it with the client" / "send the link" | Protected client link (after your go-ahead) |
| "Draft the reply email for this lead" | Handover email (HTML + plain text) that delivers the link |
| "Convert the proposal to HTML and PDF" | Phase 2 (output stage) |
| "Ready to proceed development" / "how should we plan the build" | Phase 5 (Master Plan) |
| "Scaffold the monorepo" / "set up the codebase" | Phase 5 sub-plan 01 (foundation) |
| "Build the X module" (with pre-dev docs present) | Phase 5 module sub-plan |
| (a `Requirements doc/` folder is detected in your project) | Phase 1 |
| (a `docs/` folder with FSD/SAD/TDD/SRS is present) | Phase 5 (build) |

## What you get out of the box

| Deliverable | Format | Typical size |
|---|---|---|
| `Project_Proposal.md` (+ `_EN` if bilingual) | Markdown | 1,200–2,000 lines |
| `Project_Proposal.html` | Styled HTML with cover, ToC, SVG diagrams | 1,500–3,000 lines |
| `Project_Proposal.pdf` | A4 print-ready | 1.5–3 MB, 40–50 pages |
| `Feature_Scope_Document.md` | Feature IDs, business rules, sign-off | ~700–1,000 lines |
| `System_Architecture_Document.md` | ADRs, deployment topology, threat model | ~700–900 lines |
| `Technical_Design_Document.md` | Full DDL, API catalog, code patterns | ~1,200–1,800 lines |
| `Software_Requirements_Specification.md` | REQ IDs, state machines, traceability matrix | ~1,000–1,500 lines |
| `Prototype.html` (Track A, app UI) | Single-file React + Tailwind + Framer Motion | 2,000–3,500 lines |
| `Prototype.html` (Track B, public page) | Single-file vanilla HTML/CSS/JS + `assets/img/*.webp` from Codex imagegen | 900–1,400 lines + 10–15 images |
| Protected client link | Cloudflare Pages: prototype at `/`, proposal at `/proposal` (pre-sales: the interactive proposal with costing, no PDF; after confirmation: the formal proposal + PDF); expiry, per-person tracking + dashboard, obfuscated JS, optional password | — |
| `email/reply-email.html` + `.txt` | Handover email: answers the brief's checklist, one button to the tracked proposal, prototype preview, WhatsApp next step, company signature | — |
| `docs/Implementation_Master_Plan.md` (Phase 5) | Sub-plan index, traceability, locked stack | ~400–800 lines |
| `docs/superpowers/plans/*.md` (Phase 5) | One gated TDD sub-plan per workstream | 300–1,200 lines each |
| Production codebase (Phase 5) | Monorepo: `apps/{api,web}` + `packages/{shared,ui}` + CI + pixel-diff harness | — |

## What's inside the skill

```
skills/codech-project-superpower/
├── SKILL.md                              # Main orchestrator (the 5-phase workflow)
├── gotchas.md                            # Battle-tested fixes (20+ pitfalls)
├── templates/
│   ├── proposal-structure.md             # 19-section proposal template
│   ├── pre-dev-docs-structure.md         # FSD/SAD/TDD/SRS templates
│   ├── poc-prototype-html.md             # Track A: React prototype scaffold
│   ├── experience-prototype-html.md      # Track B: taste-skill vanilla prototype patterns
│   └── master-plan-structure.md          # Phase 5 master implementation plan
├── scripts/
│   ├── build_proposal.py                 # Proposal MD → A4 HTML (Codech design system)
│   ├── export_pdf.sh                     # HTML → PDF (headless Chrome, temp profile)
│   ├── contact_sheet.py                  # PDF pages / image folder → one review sheet
│   ├── run-imagegen.example.sh           # Parallel Codex imagegen batch
│   ├── to_webp.py                        # PNG → web-ready WebP
│   ├── protected-share/                  # Protected share toolkit (vendored, self-contained)
│   │   ├── build.example.mjs             #   prototype + proposal build & deploy
│   │   ├── protect-build.mjs             #   minify, obfuscate, generate middleware
│   │   ├── middleware.template.js        #   expiry, tracking, /_stats, optional password
│   │   ├── tracking-schema.sql           #   D1 tables
│   │   └── set-password.sh               #   password on/off
│   ├── og-share-image.example.html       # 1200×630 link-preview card
│   └── make_favicon.py                   # Codech favicon tile
└── recipes/
    ├── pdf-export.md                     # Chrome headless commands
    ├── proposal-build-pipeline.md        # MD → HTML → PDF → contact-sheet check
    ├── codex-imagegen-batch.md           # Track B photography
    ├── protected-share-build.md          # One protected link: expiry, tracking, optional password
    ├── handover-email.md                 # Pre-sales reply email: key concepts + email-safe rules
    ├── architecture-diagram.md           # Inline SVG conventions
    ├── pixel-diff-harness.md             # Phase 5 cross-platform Playwright setup
    ├── backend-crud-module-fastapi.md    # Phase 5 CRUD reference impl (FastAPI + SQLModel)
    └── field-level-encryption-python.md  # Phase 5 AES-GCM/AES-SIV reference impl
```

Total: ~3,400 lines of battle-tested workflow knowledge.

## Industry and locale adaptive

The skill auto-detects context from your requirement docs:

| Detected | Adaptation |
|---|---|
| Trad Chinese content → HK client | Bilingual MD/HTML/PDF; PDPO compliance section; Cantonese chatbot samples |
| Finance / fintech keywords | Navy/silver palette; PCI-DSS/MAS/HKMA compliance; KYC modules |
| Healthcare keywords | Teal/coral palette; HIPAA + PDPO Health; EMR/HL7 patterns |
| E-commerce keywords | Catalog/cart/fulfillment modules; PCI-DSS payment patterns |
| SaaS B2B keywords | Multi-tenant boundary; SSO/IDP integrations; SOC 2 |
| Agriculture (default for HK co-ops) | Green/gold; PDPO; modules from CGG baseline |

Override the brand palette anytime by providing your own `brand.json` or saying "use [color] as primary."

## Required sub-skills

This skill orchestrates these — they activate automatically when needed:

| Sub-skill | Used for | Phase |
|---|---|---|
| `docx` | Reading `.docx` requirement files; producing Word output | 1, 2 |
| `superpowers:brainstorming` | Scoping the prototype options (A/B/C) + Phase 5 sub-plan scoping | 4, 5 |
| `design-taste-frontend` (taste skill) | Design direction for every prototype: Design Read, dials, design-system map, anti-slop rules, Pre-Flight (Track B fully, Track A in app-UI mode). Replaces `ui-ux-pro-max`, retired 2026-12 | 4 |
| Codex CLI `image_gen` | Track B photography (hero, content stills, portrait sets) | 4 |
| Playwright (MCP or local) | Browser verification of prototypes, PDF checks | 2, 4 |
| `codech-mockup-design` / `codech-client-proposal` (optional) | Background reading only; the protected-share toolkit is vendored in this skill | 4 |
| `superpowers:writing-plans` | Authoring the master plan + every Phase 5 sub-plan | 5 |
| `superpowers:executing-plans` | Checkpoint-based inline execution of sub-plans | 5 |
| `superpowers:subagent-driven-development` | Fresh-subagent-per-task execution (preferred for long plans) | 5 |
| `superpowers:finishing-a-development-branch` | Completing each sub-plan (verify → merge/PR → cleanup) | 5 |

Make sure these are also installed in your Claude Code setup (most are bundled or available via separate plugins).

**Prototype prerequisites:**
- Taste skill (both tracks): `npx skills add Leonxlnx/taste-skill` (installs `design-taste-frontend` and its siblings). `ui-ux-pro-max` is no longer used.
- Codex CLI on PATH and signed in to a ChatGPT plan with image generation (Plus or higher): `codex --version`.
- Python 3 with `markdown pymupdf pillow` for the proposal pipeline; Node 20+ and `wrangler` (logged in to the Codech Cloudflare account) for the protected share.

## What's NOT in scope

- Commercial / legal documents (MSA, SOW, DPA) — separate concern
- WhatsApp/SMS dispatch wiring (covered as a spec; provider creds gated on client sign-off)
- Test plan automation (derived from SRS by hand)
- Multi-tenant SaaS architecture variants (single-tenant assumed)

## Example invocation

```
You: I have new requirement docs in ./Requirements doc/. 
     Run the project blueprint workflow.

Claude: [activates codech-project-superpower skill]
        → Reads .docx + .pdf + image files
        → Produces structured summary (stakeholders, modules, pending items)
        → Drafts Project_Proposal.md
        → Generates Project_Proposal.html with cover + ToC + SVG architecture
        → Exports Project_Proposal.pdf via Chrome headless
        → "Proposal ready. Review §4 Scope, §11 Timeline, §18 Pending Items. 
           Approve to proceed to pre-dev docs."

You: Approved. Proceed.

Claude: [generates FSD → SAD → TDD → SRS in order, maintaining traceability]

You: Now build a PoC prototype, full module tour.

Claude: [invokes brainstorming for scope confirmation]
        [invokes design-taste-frontend in app-UI mode: Design Read, dials, shadcn-style system]
        [builds Prototype.html with all screens + chatbot widget]

You: New lead from a freelance platform: a one-page campaign microsite, HK$ 8-10k.
     Build the proposal and prototype.

Claude: [sizes it as a pre-sales lead: compact proposal, no Phase 3]
        [compact Project_Proposal.md → HTML → PDF, contact-sheet checked]
        [invokes design-taste-frontend: Design Read + dials]
        [Codex imagegen batch in the background: hero, faceless stills, portrait set]
        [vanilla Prototype.html: photo hero, accordion slider, theatre player, gated
         drawer form, admin overlay, prototype controls; verified desktop + mobile]

You: Proceed (share it).

Claude: [protected Cloudflare link: prototype at /, interactive proposal with costing
         at /proposal (formal PDF stays internal), expiry, per-person tracked link,
         link-preview card]

You: Draft the reply email.

Claude: [handover email in the brief's language: answers each application item,
         one button to the tracked proposal, prototype preview, WhatsApp next
         step, company signature; previewed desktop + phone; you send it]

You: Pre-dev package signed off. Ready to proceed development.

Claude: [confirms FSD + SAD + TDD + SRS + Prototype are accepted]
        [authors docs/Implementation_Master_Plan.md → you approve]
        [scaffolds the monorepo (foundation sub-plan), then ships
         gated TDD sub-plans one at a time — auth, then each module —
         with the prototype enforced as the pixel-diff contract]
```

## Update cadence

The skill improves based on real engagements. Run periodically:

```
/plugin marketplace update codech-marketplace
/plugin update codech-project-superpower
```

See [`CHANGELOG.md`](../../CHANGELOG.md) at the marketplace root for version history.

## Contributing

Found a gotcha not in `gotchas.md`? Improved a template? Open a PR — see [`CONTRIBUTING.md`](../../CONTRIBUTING.md).

## Quality bar

Every output the skill produces has its own quality checklist embedded in the corresponding template. The skill won't claim "done" until each item is verifiable.

---

**Origin:** This skill was extracted from the CGG Agricultural ERP engagement (2026), where it produced the full pre-development deliverable set *and* drove the production build — proposal through prototype, then a monorepo carried through 20+ gated TDD sub-plans to a live staging deployment. It has since been generalized for any client project.

**Maintained by:** Codech Engineering · [team@codech.dev](mailto:team@codech.dev)
