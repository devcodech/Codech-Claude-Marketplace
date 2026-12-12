# Gotchas — Battle-Tested Pitfalls

> READ THIS BEFORE EVERY PHASE. Each item caused real time loss during the CGG project. Pre-empt them.

## HTML Proposals

### Cover page splits across PDF pages

**Symptom:** Cover content (title, metadata) renders on page 1 with a phantom green strip on page 2. Or only metadata shows, title cut off.

**Cause:** Three things compound:
1. `.cover { margin: 20px auto }` for screen carries into print
2. `min-height: 297mm` lets Chrome split the cover element
3. `cover-meta` is `position: absolute; bottom: 28mm` — absolute children can render on a different page than their parent

**Fix:** Use flex layout for the cover, push metadata with `margin-top: auto`, lock height in print:

```css
.cover {
  /* ...existing... */
  display: flex;
  flex-direction: column;
  min-height: 297mm;
}
.cover-meta {
  margin-top: auto;       /* push to bottom of flex column */
  display: grid;
  /* remove: position: absolute; bottom: 28mm; left: 22mm; right: 22mm; */
}
@media print {
  .cover {
    margin: 0 !important;
    box-shadow: none !important;
    height: 297mm;
    min-height: 297mm;
    max-height: 297mm;
    page-break-after: always;
  }
}
```

### Section headings crammed at bottom of previous page

**Symptom:** A `<h1 class="section">` for §04 appears at the bottom of the page that ends §03, with the section content forced to the next page.

**Cause:** `h1.section:first-of-type { page-break-before: avoid }`. The `:first-of-type` pseudo-class matches the first `h1.section` element **among its parent's children** — not the first one in the document. Since each `<section class="page">` wraps exactly one `h1.section`, every section heading gets the override.

**Fix:** Remove the `:first-of-type` override entirely. The cover's `page-break-after: always` already handles the cover → TOC break:

```css
/* DELETE this rule: */
h1.section:first-of-type { page-break-before: avoid; }

/* Keep this on h1.section: */
h1.section {
  page-break-before: always;
  page-break-after: avoid;
}
```

### Cards split mid-height

**Symptom:** Stat cards in a grid show their top half on one page and bottom half on the next.

**Fix:** Add both legacy and modern page-break properties to card-like components:

```css
.stat-card, .callout {
  page-break-inside: avoid;
  break-inside: avoid;
}
```

Already covered for `table`, `pre`, `.gantt` in our base CSS.

---

## Prototype HTML

### Page renders completely blank, no console errors

**Symptom:** Open `Prototype.html`, see a blank page. Console shows nothing useful.

**Cause:** JSX (`<div>...</div>`) inside `<script type="module">`. Browsers cannot parse JSX natively. The script fails at parse time, before any error handler can catch it.

**Fix:** Add Babel Standalone and change the script type:

```html
<!-- Add before importmap or alongside it -->
<script src="https://unpkg.com/@babel/standalone@7.25.6/babel.min.js"></script>

<!-- Change this: -->
<script type="module">
<!-- To this: -->
<script type="text/babel" data-type="module" data-presets="react">
```

The `data-type="module"` is critical — without it, Babel produces a non-module script and your `import` statements break.

### Babel can't find `react/jsx-runtime`

**Symptom:** Error in console: `Failed to fetch dynamically imported module: .../jsx-runtime`.

**Fix:** Include `react/jsx-runtime` in the importmap:

```json
{
  "imports": {
    "react": "https://esm.sh/react@18.3.1",
    "react-dom/client": "https://esm.sh/react-dom@18.3.1/client",
    "react/jsx-runtime": "https://esm.sh/react@18.3.1/jsx-runtime",
    "framer-motion": "https://esm.sh/framer-motion@11.5.4?external=react",
    "lucide-react": "https://esm.sh/lucide-react@0.453.0?external=react"
  }
}
```

The `?external=react` query tells esm.sh to leave React as an external (so all packages share the React instance). Without it, you'll get duplicate React errors.

### Right cluster floats mid-header instead of right-aligning

**Symptom:** Top bar's user profile + actions sit in the middle of the header, leaving empty space on the right.

**Cause:** Search bar has `flex-1 max-w-xl`. Once it hits 576px it stops growing, and the spare flex space lands AFTER the right cluster.

**Fix:** Add `ml-auto` to the right cluster:

```jsx
<div className="ml-auto flex items-center gap-1">
  {/* nav, profile, logout */}
</div>
```

This absorbs the spare margin before the cluster, pinning it to the right edge.

### Animations stutter on Safari

**Cause:** Animating `width`, `height`, `top`, `left` triggers reflow. Use `transform` and `opacity` only.

**Fix:** Replace layout-property animations with `scale`, `translateX/Y`, `opacity`. In Framer Motion:

```jsx
// ❌ Bad
animate={{ width: 300, top: 10 }}

// ✅ Good
animate={{ scale: 1.1, y: 10, opacity: 1 }}
```

### Avatar with 2 Chinese characters looks cramped at 36px

**Fix:** Use 1 character as initial, at 32px:

```jsx
<Avatar name="陳" className="w-8 h-8 text-xs" />
```

---

## Track B Experience Prototype (vanilla HTML)

### Section blows up into a 600px column of single words

**Symptom:** A pull quote renders as a few words spread down the page with huge gaps.

**Cause:** A state/modifier class reused a layout class name. The accent words were `<span class="w acc">` and `.acc` was also the episode accordion (`display:flex; height:600px`).

**Fix:** Never reuse a block or layout class as a modifier. Give state classes their own names (`.hot`, `.is-on`) and grep the stylesheet for the name before using it.

### Element with `hidden` still shows

**Symptom:** After sign-in the admin login card is still visible; `el.hidden = true` does nothing.

**Cause:** `.login{display:grid}` (or any `display` rule) beats the user-agent `[hidden]{display:none}`.

**Fix:** Add `[hidden]{display:none!important}` near the top of every Track B stylesheet.

### Hero headline runs to 3 lines

**Symptom:** The H1 wraps to three lines at 1440px; the taste rule is max 2.

**Fix:** Size font and measure together: `font-size:clamp(46px,6.2vw,94px); max-width:13.5ch`. Verify with `Math.round(h1.getBoundingClientRect().height / parseFloat(getComputedStyle(h1).lineHeight))` in Playwright.

### Action buttons clipped on mobile cards

**Symptom:** On a 390px phone the last button in a card ("Whitepaper") is cut off.

**Cause:** Desktop card used a fixed height and absolutely positioned body; the button row did not wrap.

**Fix:** Under 900px make cards `height:auto; min-height:…; display:flex; flex-direction:column; justify-content:flex-end`, put the body back in flow, and `flex-wrap:wrap` the action row.

### Off-accent "success" buttons

**Symptom:** Unlocked download buttons turned green on an orange-accent page; the taste Color Consistency Lock fails.

**Fix:** Keep CTAs in the accent; show the state change with the icon and label (lock → download), not a new colour.

### YouTube embed shows an error when the file is opened directly

**Symptom:** Player says the video is unavailable (error 153) when `Prototype.html` is double-clicked.

**Cause:** `file://` sends no Referer; YouTube refuses the embed.

**Fix:** Test over HTTP (`python -m http.server`) or the share link. Tell the user the video only plays when the page is served.

### Video never plays in Playwright

**Cause:** Playwright's bundled Chromium has no H.264. The official player loads (logo, controls), playback does not start.

**Fix:** Treat "iframe loaded with the right src" as the pass condition; check real playback in Chrome or Edge.

### Playwright MCP screenshots land in the wrong folder

**Symptom:** `browser_take_screenshot` with `filename: "_build/shots/x.png"` writes to the session's root workspace, not the project folder.

**Fix:** Pass the path relative to the workspace root (for example `leads/<project>/_build/shots/x.png`) or move the file afterwards; clean up stray folders.

## Share build (protected link)

### Prototype JS is only minified, not obfuscated

**Cause:** `protect-build.mjs` obfuscates `.js` files; inline `<script>` blocks are only minified.

**Fix:** The share build (`scripts/protected-share/build.example.mjs`) moves the prototype's last inline script into `assets/app.js` wrapped in an IIFE. Test the built `public/` folder over HTTP before deploying: the obfuscated code must still run every flow.

### Dashboard says 404 with the right key

**Cause:** The `STATS_KEY` secret was set through a shell pipe and picked up a trailing CR/LF.

**Fix:** Write `{"STATS_KEY":"…"}` to a temp JSON file and use `wrangler pages secret bulk <file>`.

### Password protection silently removes tracking

**Cause:** Deploying `codech-client-proposal`'s `add-password.sh` middleware on a protected share. Pages runs one `functions/_middleware.js`, so the Basic Auth file replaces the expiry + tracking middleware.

**Fix:** Use the gate built into `scripts/protected-share/middleware.template.js`: `bash share/tools/set-password.sh <SITE>` sets the `PROPOSAL_PASSWORD` secret, then redeploy. Link previews keep working because `/og-image.jpg` and `/favicon.png` bypass the gate.

### Removed or replaced page still served for days

**Cause:** Cloudflare's edge cached HTML and the PDF (`s-maxage` 7 days) and redeploys did not purge it: a withdrawn `/proposal` and its PDF kept serving on the Campaign Content Hub share.

**Fix:** `middleware.template.js` now sets `cache-control: no-store` on every HTML and PDF response. For a share deployed before this fix, move withdrawn content to new paths or a new Pages project.

### Pre-sales share exposes the formal proposal

**Cause:** The share published the formal A4 proposal and PDF before the project was confirmed.

**Fix:** Keep `STAGE = 'presales'` in `build.mjs` until the client confirms: `/proposal` is `Client_Proposal.html` (interactive, with costing), no PDF is copied, and the build throws if `Project_Proposal` is still linked.

## Handover email

### Mobile screenshot is clipped on the right

**Cause:** Headless Chrome will not make a window narrower than about 500 px, so `--window-size=390,…` still lays out at ~500 px and crops.

**Fix:** Render the email inside a 375 px `<iframe>` on a wrapper page (`--allow-file-access-from-files`) and screenshot the wrapper.

### Answer rows or the signature poke past the edge on phones

**Cause:** Cells switched to `display:block;width:100%` keep their padding outside the width; the signature table has a fixed `width="440"`.

**Fix:** Add `box-sizing:border-box` to the stacked cells and give fixed-width blocks a class set to `width:100%!important` in the phone media query.

### Older emails lose their images after a deploy

**Cause:** `codech-email-assets` was deployed from a partial folder; each Pages deploy replaces the whole site.

**Fix:** Always deploy the full `email-assets/` folder of `codech-leads` with `bash scripts/deploy-email-assets.sh`, and keep every lead's images on `main` too. A brand-new file can 404 for a minute after deploying; re-check before changing anything.

### Interactive proposal screenshot is blank

**Cause:** Sections fade in on scroll (`anim-up`), and a headless screenshot never scrolls.

**Fix:** Screenshot a temporary copy with `.anim-up{opacity:1!important;transform:none!important}` injected (and the other sections hidden to isolate one), then delete the copy.


## Proposal build

### PDF has 30 pages, half of them nearly empty

**Cause:** `h1.section{page-break-before:always}` on every section of a compact proposal.

**Fix:** Let sections flow (`break-before:auto`, `break-after:avoid` on headings) and force breaks only on the sections the contact sheet shows stranded (`build_proposal.py --break 11,18`).

### Front-matter value cut off at a colon

**Cause:** Splitting `key: value` on every colon ("Executive Interview Series: Campaign Content Hub").

**Fix:** Split on the first colon only (`str.partition`), strip optional quotes.

## PDF Export (Chrome Headless)

### Output PDF is empty / write fails on second run

**Symptom:** First export works, second export fails silently.

**Cause:** Chrome holds a profile lock from the previous run.

**Fix:** Use a temporary profile directory per export:

```powershell
$tmpDir = "$env:TEMP\chrome-pdf-$(Get-Random)"
& $chrome --headless=new --user-data-dir="$tmpDir" ... 
Remove-Item $tmpDir -Recurse -Force -ErrorAction SilentlyContinue
```

### Chrome prints its own URL/date in headers

**Symptom:** PDF has Chrome's default header (URL) and footer (timestamp + URL).

**Fix:** Add `--no-pdf-header-footer` flag. The `@page` CSS rule will then render your custom footer.

### Fonts fall back to system fonts

**Symptom:** PDF uses Times New Roman or similar instead of Noto Sans TC / Inter.

**Cause:** Google Fonts haven't finished loading when Chrome captures.

**Fix:** Add `--virtual-time-budget=15000` (15 seconds). This is enough for fonts to load even on slow CDN responses.

### Background colors stripped

**Symptom:** PDF has white backgrounds where green/gradient should be.

**Fix:** Already in our CSS:

```css
html, body {
  -webkit-print-color-adjust: exact;
  print-color-adjust: exact;
}
```

If still stripped, check Chrome's `--print-to-pdf-no-header` flag isn't accidentally aliased differently.

### "GCM PHONE_REGISTRATION_ERROR" in stderr

**Cause:** Harmless. Chrome's cloud messaging tries to register on first run.

**Fix:** Ignore. Or redirect stderr: `2>&1 | Out-Null` in PowerShell.

---

## Architecture Diagrams (Inline SVG)

### Dashed connector paths "dangle" off-canvas

**Symptom:** Lines from services curve out and end at coordinates outside the viewBox or far from any target.

**Cause:** Path endpoints don't match target element coordinates.

**Fix:** Snap endpoints to actual target boxes. Verify with viewBox math:

```svg
<!-- ❌ Bad: ends at x=30, but data box starts at x=40 -->
<path d="M 107,328 C 107,500 30,650 30,778"/>

<!-- ✅ Good: ends at PostgreSQL box center (x=125) -->
<path d="M 107,323 C 70,420 55,680 125,775"
      marker-end="url(#arrMuted)"/>
```

### Orphaned legend entries

**Symptom:** Legend lists colors/lines that don't appear in the diagram.

**Fix:** When removing diagram elements, audit the legend. Remove orphaned swatches.

---

## docx Reading

### `pandoc` not found on Windows

**Fix:** Use the Python unpack script bundled with the `docx` skill:

```powershell
$env:PYTHONIOENCODING="utf-8"
python "C:\Users\<user>\.claude\skills\docx\scripts\office\unpack.py" `
  "input.docx" `
  "$env:TEMP\unpacked"
```

Then read `unpacked/word/document.xml`.

### UnicodeEncodeError on Windows

**Cause:** Default Windows code page (cp1252) can't encode CJK characters when Python writes to stdout.

**Fix:** Always set `PYTHONIOENCODING=utf-8` before running scripts that process CJK:

```powershell
$env:PYTHONIOENCODING = "utf-8"
```

Or in Python:

```python
import sys, io
sys.stdout = io.TextIOWrapper(sys.stdout.buffer, encoding='utf-8')
```

### Bash heredoc fails with EOF error when script contains single quotes

**Cause:** Bash heredoc `<< 'EOF'` typically handles single quotes fine, but Git Bash on Windows can have parsing edge cases.

**Fix:** Write the script to a file with the Write tool, then run it:

```bash
# Instead of: python << 'PYEOF' ... PYEOF
# Do:
# 1. Write script.py via Write tool
# 2. python script.py
```

---

## Markdown / Editing

### `Edit` tool fails with "string not found" on complex Chinese content

**Cause:** Visually identical Chinese characters sometimes differ in encoding (full-width vs half-width punctuation, combining marks). The Edit tool requires byte-exact match.

**Fix:** Use Python regex replacement via a script file, or use shorter unique anchors.

### Large file Read truncated

**Fix:** Use `offset` and `limit`:

```
Read(file_path, offset=500, limit=200)
```

For files over 2000 lines, plan the read in segments.

---

## Locale / Bilingual

### Trad vs Simp Chinese mix-up

**Symptom:** Simplified Chinese characters appear in a Trad Chinese document.

**Cause:** Source content was copy-pasted from a mixed source, or AI defaulted to Simp.

**Fix:** Spot-check key characters:
- 體 (Trad) vs 体 (Simp) — common in 系統 (system)
- 證 (Trad) vs 证 (Simp) — common in 認證 (certification)
- 個 (Trad) vs 个 (Simp) — common pronoun
- 麼 (Trad) vs 么 (Simp)
- 為 (Trad) vs 为 (Simp)

If found, do find-replace across all documents.

### English version doesn't carry brand color cues

**Fix:** Both versions share the SAME CSS file or share gradient values. Don't recolor the English version.

---

## General Workflow

### "Just adding one section" turns into a 2-hour edit

**Fix:** Use the appropriate template (`templates/proposal-structure.md` or `templates/pre-dev-docs-structure.md`) and copy the section's exact pattern. Don't improvise.

### Generating documents in wrong order

**Required order:** Proposal → FSD → SAD → TDD → SRS

**Why:** Each builds on the prior. SRS REQ IDs reference FSD feature IDs. TDD code structure mirrors SAD components. Skipping order means rework.

### Prototype goes blank after fresh download

**First step:** Open browser DevTools console. 99% of blank-page issues are caught here.

| Console error | See gotcha |
|---|---|
| "Refused to load" / MIME type | CDN blocked by network — use Edge/Firefox |
| "Failed to fetch dynamically imported module" | Slow CDN — wait 5s and refresh |
| `SyntaxError: Unexpected token <` | Forgot Babel — see "Page renders completely blank" above |
| Nothing in console | Probably `data-type="module"` missing on Babel script |

---

## Pattern Reference: Resilient Defaults

When in doubt, use these defaults:

| Element | Default |
|---|---|
| Page size | A4 (210×297mm) |
| Font stack | `'Noto Sans TC', 'PingFang TC', 'Microsoft JhengHei', 'Inter', sans-serif` |
| Mono font | `'JetBrains Mono', 'ui-monospace', 'Consolas', monospace` |
| Primary color (agri) | `#2E7D32` |
| Accent color (agri) | `#FFB300` |
| Text color | `#0F172A` (dark) / `#FFFFFF` (light) |
| Border color | `#E5E7EB` |
| Muted text | `#64748B` |
| Card radius | `0.5rem` (`rounded-lg`) |
| Card shadow | `0 1px 3px rgba(0,0,0,0.07)` |
| Animation duration | 150-300ms |
| Easing | `ease-out` for enter, `ease-in` for exit |
| Stagger delay | 30-50ms per item |

---

## Phase 5 — Production Development

> **Scope tagging.** Phase 5 gotchas are grouped by stack so you can skip what doesn't apply.
> - **Universal** — applies to any production system regardless of language/framework
> - **Python / FastAPI stack** — fires only if your backend uses Python + FastAPI/SQLModel/SQLAlchemy
> - **Node / pnpm / TypeScript stack** — fires only if your frontend uses pnpm + Node + TypeScript
> - **Playwright (visual regression)** — fires only if your visual-regression tool is Playwright

### Universal — Postgres 5432 conflicts with native install

**Scope:** Universal (any project using Postgres in Docker for dev)

**Symptom:** `docker compose up` says PG is healthy, but `psql -h localhost -U postgres` connects to a different DB (the host install). Migrations succeed but app sees an empty schema.

**Cause:** Both Postgres.app (or pgAdmin native install) and Docker's PG bind to port 5432. Whichever started first wins; the other silently fails to bind on Windows, or binds to a different interface on macOS.

**Fix:** Map Docker PG to 5433 on the host and update connection strings to match:

```yaml
# docker-compose.dev.yml
services:
  db:
    image: postgres:16
    ports:
      - "5433:5432"     # host:container — keep container on 5432
```

```
# .env or framework config
DATABASE_URL=postgresql://postgres:postgres@localhost:5433/<dbname>
```

Document the port in `CLAUDE.md` so future sessions don't re-discover it.

---

### Universal — JWT base64url payload needs padding before any base64 decoder

**Scope:** Universal (any client decoding JWTs without a library)

**Symptom:** "Is access token expired?" check randomly returns `true` for valid tokens, forcing unnecessary refresh requests. About 1 in 4 tokens trigger it.

**Cause:** JWT bodies are base64url-encoded WITHOUT trailing `=` padding. Most base64 decoders require input length to be a multiple of 4 (with `=` padding). When the unpadded body's length mod 4 is 0, decoding works; otherwise it fails or decodes garbage.

**Fix (JS example — same pattern in any language):**

```ts
function decodeJwt(token: string): { exp: number } | null {
  try {
    let payload = token.split(".")[1];
    payload += "=".repeat((4 - (payload.length % 4)) % 4);   // pad to multiple of 4
    payload = payload.replace(/-/g, "+").replace(/_/g, "/");  // base64url → base64
    return JSON.parse(atob(payload));
  } catch {
    return null;
  }
}
```

In Python use `base64.urlsafe_b64decode` after padding; in Go use `base64.RawURLEncoding` (which handles no-padding natively). Use a JWT library when possible — it handles this.

---

### Python / FastAPI stack — bcrypt 5.x silently breaks passlib 1.7.4

**Symptom:** Login endpoint returns 500. Stack trace mentions `AttributeError: module 'bcrypt' has no attribute '__about__'`. Tests pass locally if you happen to have bcrypt 4.x already installed; CI fails on a fresh resolve.

**Cause:** bcrypt 5.0 removed the `__about__` attribute that passlib 1.7.4 reads to detect the version. passlib 1.8 fixes this but isn't released yet (as of 2026-Q2). Lock files with `bcrypt>=4` happily resolve to 5.x.

**Fix:** Pin the resolved version, not just `>=4`:

```toml
# pyproject.toml
dependencies = [
  "passlib[bcrypt]>=1.7.4,<2",
  "bcrypt==4.0.1",                      # explicit pin until passlib 1.8
]
```

Add a smoke test that hashes + verifies one password — catches regressions on dependency bumps.

---

### Python / FastAPI stack — Alembic `script.py.mako` doesn't import `sqlmodel`

**Symptom:** First generated migration with a SQLModel table fails on `alembic upgrade head` with `NameError: name 'sqlmodel' is not defined`. The column type `sqlmodel.AutoString()` is in the autogenerated migration but the import isn't.

**Cause:** Alembic's default template doesn't know about sqlmodel.

**Fix:** Edit `apps/api/alembic/script.py.mako` to add the import:

```python
"""${message}

Revision ID: ${up_revision}
Revises: ${down_revision | comma,n}
Create Date: ${create_date}

"""
from alembic import op
import sqlalchemy as sa
import sqlmodel                    # ADD THIS LINE
${imports if imports else ""}
```

Re-run autogeneration. The import will now appear in every future migration.

---

### Python / FastAPI stack — email-validator 2.3 rejects `.local` TLDs

**Symptom:** Test fixtures with emails like `admin@test.local` fail to register with `EmailNotValidError: The part after the @-sign is not valid. It is not within a valid top-level domain.`

**Cause:** email-validator 2.3+ enforces ICANN TLD list. `.local` is reserved for mDNS, not a public TLD.

**Fix:** Use a real public TLD in fixtures:

```python
# tests/conftest.py
def make_user(**overrides):
    return User(
        email=overrides.get("email", "tester@<client>.org"),
        ...
    )
```

Do NOT downgrade email-validator — the strictness is intentional.

---

### Python / FastAPI stack — mypy strict + SQLAlchemy column typing explodes

**Symptom:** `mypy --strict` on the API package emits hundreds of `arg-type`, `union-attr`, `attr-defined` errors on SQLModel/SQLAlchemy column definitions. They're false positives — the runtime works fine.

**Cause:** SQLAlchemy's typing stubs use `Mapped[T]` descriptors that `mypy --strict` can't reconcile with both class-level (column metadata) and instance-level (column value) access.

**Fix:** Disable just those error codes in `pyproject.toml`, keep the rest of strict mode:

```toml
[tool.mypy]
strict = true
disable_error_code = ["arg-type", "union-attr", "attr-defined"]

[[tool.mypy.overrides]]
module = "app.modules.*"
disable_error_code = ["arg-type", "union-attr", "attr-defined"]
```

Don't disable `--strict` wholesale — you lose protection on actual app logic.

---

### Playwright — `addInitScript` closures don't survive serialization

**Symptom:** `seedAuth(page, token)` runs without error but localStorage is empty in the page context. The seeded auth never takes effect; the app redirects to `/login`.

**Cause:** `addInitScript` serializes the function to a string and re-evaluates it in the browser context. Outer-scope variables (`token` in the closure) are NOT captured — they're undefined inside the browser.

**Fix:** Pass data via the second-argument payload:

```ts
// WRONG — token is undefined in the browser
await page.addInitScript(() => {
  window.localStorage.setItem("cgg.access_token", token);
});

// RIGHT — pass payload as second arg
await page.addInitScript(({ token }) => {
  window.localStorage.setItem("cgg.access_token", token);
}, { token });
```

This is documented in Playwright but easy to miss. The script doesn't error — it just silently runs with `undefined` values.

---

### Playwright — `page.getByText("Submit")` matches substrings

**Symptom:** Visual test for the dashboard occasionally clicks the wrong button — "Submit Order" instead of "Submit". Flake is intermittent because element ordering varies.

**Cause:** `getByText` does substring matching by default. If multiple elements share a substring, the first DOM-order match wins, which is layout-dependent.

**Fix:** Use role-based selectors with `exact: true`:

```ts
// Brittle:
await page.getByText("Submit").click();

// Stable:
await page.getByRole("button", { name: "Submit", exact: true }).click();
```

For Chinese-language UIs the issue is worse — many labels are short and overlap. Always use `exact: true` for short labels.

---

### Playwright — CI runner OS must match Playwright baseline OS

**Symptom:** Local tests pass on Windows, CI passes too — until you regenerate baselines via Docker (`noble`). Then CI suddenly fails with pixel diffs on antialiasing edges.

**Cause:** Linux font rendering differs between ubuntu-22.04 (Jammy) and ubuntu-24.04 (Noble). The Microsoft Playwright Docker images switched to `noble` in v1.46+. If your baselines were generated against Noble but your CI runner is Jammy (or vice-versa), every screenshot has subtle hint differences.

**Fix:** Pin the runner OS to match the Docker image OS used for baseline generation:

```yaml
# .github/workflows/visual.yml
jobs:
  visual:
    runs-on: ubuntu-24.04           # match mcr.microsoft.com/playwright:v1.46.x-noble
```

When upgrading Playwright, check whether the base image OS changed. If it did, regenerate baselines and bump the runner in the same PR.

---

### Node / pnpm stack — pnpm 11 needs Node 22.13+ (`node:sqlite`)

**Symptom:** CI fails with `Error: Cannot find module 'node:sqlite'` during `pnpm install` or any pnpm command. Local install works because the dev has Node 22.

**Cause:** pnpm 11 uses Node's built-in SQLite (`node:sqlite` module) for its store. That module is only stable in Node 22.5+. Node 20 has it behind `--experimental-sqlite`; older Node refuses to start pnpm 11 at all.

**Fix:** Pin Node 22.13 explicitly in three places:

```
# .nvmrc
22.13.0
```

```json
// package.json
{
  "engines": { "node": ">=22.13" },
  "packageManager": "pnpm@11.0.0"
}
```

```yaml
# .github/workflows/ci.yml
- uses: actions/setup-node@v4
  with:
    node-version: "22.13"
```

CI defaults like `node-version: 20` will silently break — set it explicitly.

---

### Node / pnpm stack — `tsc --build` pollutes the source tree with `.js` files

**Symptom:** After running `pnpm typecheck`, `apps/web/src/` is full of `*.js` files next to the `.tsx` sources. Git diff shows hundreds of compiled artifacts that shouldn't be committed.

**Cause:** `tsc --build` writes output by default (per the project references). `noEmit: false` is the implicit default.

**Fix:** Use `noEmit: true` in `tsconfig.json` and use Vite for actual builds:

```json
{
  "compilerOptions": {
    "noEmit": true
  }
}
```

```json
// package.json
{
  "scripts": {
    "typecheck": "tsc --noEmit",
    "build": "tsc --noEmit && vite build"
  }
}
```

If `.js` files snuck into the source tree, delete them: `git clean -fd src/ -e '*.ts' -e '*.tsx'`.

