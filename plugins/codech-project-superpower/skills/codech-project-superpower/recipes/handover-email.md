# Recipe: the handover email (pre-sales outreach)

> The message that delivers the protected share to the lead (a first outreach for a marketplace post, unless the client wrote to us first): an HTML email (and a plain-text twin for marketplace message boxes such as Freehunter) that answers the brief's application checklist and sends the reader to the interactive proposal. **Concepts, not a fixed layout:** design each email from its brief and its prototype; keep the ideas below. For leads, `codech-lead-pipeline` fixes the subject, the body order and the tone, and ships the signature and a layout example.

**The user sends it, never Claude.** Write the files, preview them, report. Reset the share expiry to "send date + 7 days" when the user says it is going out.

## Pre-sales handover rule

Until the project is confirmed the client receives **only** the interactive proposal with costing (built with the `codech-client-proposal` anatomy) and the prototype. The formal A4 proposal (MD → HTML → PDF) stays internal: never link it, attach it or quote its PDF in the email. The share build enforces this with `STAGE = 'presales'` (see `protected-share-build.md`).

## Key concepts

1. **Answer the brief in its own order, language and words.** Freelance briefs list what an application must contain (portfolio URLs, a quote stating what is included, optional maintenance, platform and start date). Give each requirement its own row, use the brief's terms (if it says "On-Page SEO (Meta Title, Description, Favicon, Open Graph)", say exactly that), and reply in the brief's language and register (formal Traditional Chinese for a HK brief written in Chinese; English otherwise).
2. **Every number comes from the interactive proposal.** Price, inclusions, payment split, upkeep options, start date and day-to-staging are copied from the proposal the client will open, so nothing disagrees. Name inclusions explicitly (design, development, first-year hosting + SSL, domain, tracking, SEO), because "what's included" is what the brief asks.
3. **One primary action.** A single prominent button opens the interactive proposal through the person's tracked link (`?r=<token>`). The prototype is the secondary link, with a preview image (desktop + phone composite) that also links to it. Say when the link expires and that it can be extended.
4. **Continuity with the prototype.** Reuse the share card (`share/og-image.jpg`) as the hero, and take the button colour from the prototype's accent. Derive supporting colour from it too (for example a dark-to-accent gradient on the next-step card). The body stays light and calm (Codech neutrals) so the accent carries the eye.
5. **Proof closest to the brief first.** Live client sites from the website portfolio (codech.co/projects/), the most similar one first, with one line on what it shows. Never list codech.co itself; follow the client-alias rules (Velora Markets for OTSO). Mention that the brief's special parts (gated forms, CRM embed) can be tried in the prototype.
6. **A low-friction next step.** Offer a short video call to understand their needs (same time zone as Hong Kong); keep it an invitation, not a list of demands, and add a WhatsApp button with a pre-filled message: `https://wa.me/60139473347?text=<url-encoded: who, which proposal>`.
7. **The current company signature, at full content width.** Use `codech-lead-pipeline/assets/signature-v3-light.html` (name, company | title, logo tile, contacts, social icons, SME100 banner, confidentiality notice). Copy it as it is; do not substitute contact details or sign as a team.
8. **An honest footer.** One line that the prototype's brands, people and images are illustrative and partly AI-generated, and one line that the proposal and prototype are Codech IP for evaluation only.

## Email-safe build rules

| Concern | Rule |
|---|---|
| Layout | Tables + inline styles, 600 px wrapper, content width 520 px; a `<style>` block only for resets and the phone media query |
| Buttons | Bulletproof: `<td bgcolor>` + `<a>` padding, plus an Outlook `v:roundrect` in `<!--[if mso]>` |
| Images | Absolute URLs on a host that never expires (below), never on the expiring share (it returns 410 for every path). Icons as PNG, not SVG |
| Gradients | `background-image:linear-gradient(...)` with `bgcolor` and `background-color` as the solid fallback (Outlook shows the fallback) |
| Fonts | Web fonts with full fallback stacks; Chinese: `'PingFang HK','Microsoft JhengHei','Noto Sans TC'` |
| Phone layout | Stacked cells need `box-sizing:border-box`; any fixed-width block (signature tables) needs `width:100%` on phones |
| Inbox preview | Hidden preheader `<div>` with the one-sentence offer |
| Copy | No em or en dashes; the subject line goes in a comment at the top of the file |

## Image hosting

Cloudflare Pages project `codech-email-assets` (https://codech-email-assets.pages.dev). Source folder in the Codech Marketing repo: `brand/email-assets/`, one folder per lead (`<lead>-<yymm>/hero.jpg`, `prototype.jpg`) plus `brand/` (logos, `whatsapp-ink.png`).

```bash
cd brand && npx wrangler pages deploy email-assets --project-name codech-email-assets --branch main --commit-dirty=true
for p in <lead>-<yymm>/hero.jpg <lead>-<yymm>/prototype.jpg; do curl -s -o /dev/null -w "%{http_code} $p\n" https://codech-email-assets.pages.dev/$p; done
```

Each deploy uploads the **whole** folder: never deploy a partial copy, or older leads' images disappear from emails already sent. A new file can 404 for a minute after deploy; re-check before worrying.

## Files

`leads/<lead>/email/outreach-email.html` and `outreach-email.txt` (`reply-email.*` only when answering a message the client sent us) (same content: subject, links, the answer rows, next step, signature details).

## Verify

- Headless Chrome screenshot at 760 px wide for desktop.
- Phones: Chrome will not size a window below about 500 px, so render the email inside a 375 px `<iframe>` on a wrapper page (`--allow-file-access-from-files`), then screenshot the wrapper.
- Every image URL returns 200; every proposal/prototype link carries the person's token; the answer rows match the proposal's numbers.
- To send: open the HTML in Chrome, Ctrl+A, Ctrl+C, paste into a new Gmail or Outlook message.

## Reference example

Campaign Content Hub (HK agency, 2026-12-12): `leads/2026-12-10-mika-cheng-campaign-hub/email/` in the Codech Marketing repo. Formal Traditional Chinese, share-card hero, orange CTA from the prototype accent, desktop + phone preview, five answer rows (portfolio, quote, upkeep, tech and timeline, form option), dark-to-orange next-step card with a WhatsApp button, v3 SME100 signature. Read it for the ideas; build the next one for its own brief.
