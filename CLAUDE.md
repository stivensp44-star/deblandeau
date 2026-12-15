# CLAUDE.md — deblandeau.com

Project instructions for Claude Code. Read this IN FULL before every session,
before touching any file. Every prompt must name the tier of every file it edits.

## Business
**DeBlandeau Medical Aesthetic and Wellness, PLLC** — NP-owned medical weight loss
& aesthetics. Provider: **Daphne Matthews, NP**. Near Boston, MA.
- Always use the FULL legal name **with the comma**: "DeBlandeau Medical Aesthetic and Wellness, PLLC"
  in titles, footers, copyright, schema, and legal text.
- Live URL: https://deblandeau.com
- Repo: https://github.com/stivensp44-star/deblandeau (branch: `main`)
- Local working copy: `C:\Users\Administrator\Documents\deblandeau`

## Live contact details (do not placeholder these again)
- Address: Boston, MA — city-only, site-wide (street address withheld until a
  definitive location is set; client request, Sep 2026). The contact.html map
  iframe is removed with a restore-marker comment; restore map + full address
  everywhere only on the client's confirmed address.
- Phone: (857) 379-4287  → `tel:+18573794287`
- Email: deblandeaumed@gmail.com

---------------------------------------------------------------------------
## LOCK ZONE  (read before every edit)
---------------------------------------------------------------------------
Nothing in the lock zone changes without Stivo's explicit, per-change approval
naming the item. "Fix it" / "clean up" / "refactor" is NOT approval to touch it.
If a task appears to require a lock-zone change: STOP, report, wait.

### Tier 1 registry — hash-locked files
Hashes are SHA-256 (first 16 hex chars) of the COMMITTED content (`git show HEAD:<file>`),
re-recorded 2026-10-16 so line-ending/checkout settings can never trip them. Check: PowerShell
`cmd /c "git cat-file -p HEAD:<file> > %TEMP%\h.bin"` then `(Get-FileHash "$env:TEMP\h.bin" -Algorithm SHA256).Hash.Substring(0,16)`.
A mismatch at session start = someone changed a locked file → STOP and report.
When an approved Tier 1 change ships, update its hash here in the same commit.

| File | SHA-256 (16) | Why it is locked |
|---|---|---|
| `main.js` | `0F14602ED65EEDD0` | Formspree AJAX submit + guard; nav/reveal logic; swipe-row dots (Oct 2026) |
| `.htaccess` | `66EE33DAC378BA2E` | Only copy (none server-side); blocks `*.md` and `/.claude/`, `/.agents/`, `/.plos/`; ErrorDocument 404 → /404.html; HTML Cache-Control no-cache (Nov 2026) |
| `assets/favicon.svg` | `2AA1762F6DE1D8D4` | Brand mark; hardcoded hexes are the one allowed exception |

### Tier 1 — locked regions (verified by invariant counts, not hashes)
| Region | Where | Invariant (must stay exactly) |
|---|---|---|
| `:root` palette block | style.css | SHA-256(16) of the `:root {…}` block from committed style.css = `606f0b91a4add5c4` |
| Formspree forms | booking.html, contact.html | `xzepodjv` = 1 in each; 0 elsewhere; never `xykqvdaw` (YEV) |
| Dropdown value | booking.html | `<option value="botox">Neuromodulators</option>` — intentional internal value, leave it |
| Zanda booking links | all 8 pages | `appointment-booking` counts: index 6, services 8, about 6, faq 6, contact 4, booking 3, privacy 2, terms 2 (= 37) |
| Logo lockup | all 9 HTML files | `class="logo-img"` = 15 total: NAV `logo-wide.webp?v=20261102` ×9 (927x216 side-by-side; root-absolute `/assets/…` on 404.html only); FOOTER `logo-full.webp?v=20261102c` ×6 (720x843 stacked, index/services/about/faq/contact/booking); retired classes `logo-mark`/`logo-text`/`logo-name`/`logo-sub`/`logo-tagline` = 0 |
| Legal entity name | all 8 pages | exact string "DeBlandeau Medical Aesthetic and Wellness, PLLC" — never shortened/altered |
| Cache stamps | all 8 pages | `style.css?v=20261102d` ×8, `main.js?v=20261016` ×8, `favicon.svg?v=20260820b` ×16 |
| 404 page | 404.html | `appointment-booking` ×3 (separate from the 37), `class="logo-img"` ×1 (image logo; src root-absolute `/assets/…` like all 404 URLs), legal name ×3, stamps css/js/fav 1/1/2 (css = `?v=20261102d`), `<meta name="robots" content="noindex" />` ×1; no Formspree, no brand names, no "free" claims |

### Tier tables
| Tier | Files | Rule |
|---|---|---|
| **1 — Locked** | everything in the two tables above | Explicit per-item approval; diff shown before commit; hash/invariant updated in same commit |
| **2 — Guarded** | `style.css` (outside `:root`), page structure/markup of the 8 HTML pages + `404.html`, `robots.txt`, `sitemap.xml`, `CLAUDE.md` | Staging branch only; Stivo reviews diff before merge; style.css change ⇒ bump `?v=` on all 8 pages + 404.html |
| **3 — Content** | visible copy inside the 8 pages + `404.html`, `README.md`, `assets/images/` | Staging branch; content-only (no CSS, no endpoints, no structure); merge on Stivo's go |

---------------------------------------------------------------------------
## DOCTRINE
---------------------------------------------------------------------------
1. **Workflow:** Claude (chat) audits and writes the prompt → Claude Code executes
   → independent verification against the LIVE site (curl / re-fetch) → Stivo
   approves merge. Code's self-reported counts are never the proof; raw command
   output is.
2. **Branches:** every change goes to a named staging branch first. Merge to
   `main` only on Stivo's explicit go (push to main = live deploy).
3. **Gates:** every task ends with raw-output gates. Always include the lock-zone
   invariants above. If ANY gate fails: STOP, do not merge, report — never edit a
   locked item to make a gate pass.
4. **One concern per task.** Content edits, infrastructure (forms, endpoints,
   Zanda), and CSS are never bundled in one task.
5. **Client decisions first.** Clinical claims, credentials, pricing, and
   single-provider vs "team" wording are flagged to Daphne BEFORE building.
6. **Anchors come from live pages,** freshly fetched — never from Drive copies.
7. **Inline styles hide bugs** — when diagnosing layout, grep both style.css and
   `style=""` attributes in the HTML.

## Content rulings (standing)
- **No injectable brand names anywhere on the site** (Sep 12, 2026 — trademark
  concern): never "Botox", "Dysport", Juvéderm, etc. Use "Neuromodulators" /
  "dermal fillers". Only exception: the internal `value="botox"` above.
- Credential: site currently shows "FNP-C" (about.html credential tag,
  index.html bio + tag) and "NP" in headings — FNP vs FNP-C still to be confirmed
  against her license. Do not change either until Daphne confirms.
- No stock photos (owner decision). No fake testimonials.

## Tech & deploy
- Pure HTML / CSS / JS — zero frameworks. Flat file structure, all pages at root.
- One stylesheet (`style.css`), one script (`main.js`). No exceptions.
- Deploy: `git push origin main` → Hostinger auto-deploys.
- Hostinger CDN: hPanel "purge" is unreliable for edge cache. If a CSS/JS/asset
  change doesn't appear, bump a versioned URL (e.g. `?v=YYYYMMDD`) rather than
  trusting a purge.
- **Stylesheet cache-bust:** all 8 pages link `style.css?v=20261102d`. This is a
  manual version — **bump the date suffix on every `style.css` change** (across
  all pages) so the CDN serves fresh CSS. `main.js` and `assets/favicon.svg`
  are versioned the same way (currently `?v=20261016` / `?v=20260820b`).
  After any bump, update the Cache stamps invariant in the lock zone.
- HTML pages are NOT versioned — if a user reports stale content that the repo
  and live server both show as correct, it's their browser cache (Ctrl+F5).
- HTML served Cache-Control: no-cache (Nov 2 2026) so deploys show immediately.
- `.htaccess` (repo-managed, the only copy) denies `*.md`, so CLAUDE.md /
  README.md return 403 publicly. http→https is platform-level (Hostinger).

## Iron build rules
1. **CSS variables only** — never hardcode a color. All colors live in `:root`.
   For translucent shadows/borders/overlays use `rgba(var(--accent-rgb), …)` or
   `rgba(var(--dark-rgb), …)`.
2. **GitHub is the source of truth.** Commit after every session.
3. Stop and confirm before any git push to `main` — every push to main needs
   explicit user approval (push = live deploy).

## Current palette — Natural Wellness Luxury (in `:root`)
Updated June 17, 2026 — client-approved color rebrand. Real token names below
(do NOT rename to `--color-*`); fonts unchanged (Cormorant Garamond + Inter).
```
--bg #F6F2EC (Warm Ivory)   --surface #FFFFFF (White)   --white #FFFFFF
--dark #2C2F33 (Charcoal)   --dark-light #3D4147 (Charcoal, lighter)
--accent #D4AF37 (Bright Gold — revalued 2026-08-20 from board #C9A66A for contrast)
--accent-soft rgba(var(--accent-rgb),0.12) (Gold tint)   --accent-deep #8FA18F (Sage Leaf)
--accent-ink #8C6522 (Bronze Gold — gold TEXT on light bgs: 4.71:1 on --bg)
--accent-text var(--accent-ink) (cascading: dark containers re-set it to --accent)
--text #2C2F33 (Charcoal)   --text-muted #56595D (Charcoal +42/channel)   --text-light #FFFFFF (unused)
--border #E4DDD3 (Light Taupe)   --taupe #B9AA97 (Taupe — decorative/border only, never text)
--shadow rgba(44,47,51,0.08)   --accent-rgb 212,175,55   --dark-rgb 44,47,51
```
Contrast repair 2026-08-20 (owner-approved): `--text-muted` revalued Taupe→#56595D
(Taupe was 2.03:1 on --bg; #56595D is 6.31:1 on --bg / 7.04:1 on --surface, WCAG AA).
Taupe stays in the palette as `--taupe` for decorative/border use — never body text.
Button text on gold/sage (`.btn-primary`, its hover, `.btn-outline:hover`) is
`var(--dark)`, not white (white on gold was 2.30:1). The five brand-board swatches
themselves are unchanged.
Typography: Cormorant Garamond (display) + Inter (body), loaded via
`<link rel="preload"/stylesheet">` in each `<head>` — NOT `@import` in CSS.

Palette source of truth: the client brand board (IMG_5753.jpeg, board tagline
"Refined Care. Elevated Confidence."). Its five swatches ARE the tokens above —
never re-derive or re-swap colors from it.

## Logo system (client image logo, applied Nov 2 2026)
The 2026-07 inline-SVG wordmark lockup (logo-mark/logo-text/logo-name/logo-sub,
"eBlandeau" span) is RETIRED — those classes must grep 0 in HTML and CSS.
Current system:
- **NAV (all 9 pages):** `assets/images/logo-wide.webp` (927x216, side-by-side:
  DB monogram + DeBlandeau + tagline, client-chosen Nov 2 2026). Heights:
  72px / 58px scrolled; ≤768px: 60px / 50px scrolled with
  `max-width: calc(100vw - 110px); object-fit: contain` so it can never hit
  the hamburger on narrow phones; the same guard also applies globally on
  `.navbar .logo-img` so the logo can never be flex-squashed at any width.
- **Desktop nav shows above 1100px; ≤1100px uses the hamburger (wide logo
  needs the room).** The nav-collapse rules (`.nav-links`/`.nav-cta` hide,
  `.nav-toggle`/`.nav-mobile` show) live in their own
  `@media (max-width: 1100px)` block.
- **FOOTER (6 pages: index/services/about/faq/contact/booking):**
  `assets/images/logo-full.webp` (720x843 stacked), rendered 200px wide.
- **404.html** uses root-absolute `/assets/…` srcs (ErrorDocument serves it at
  any URL depth — relative srcs would break on deep 404s).
- Every logo `<img>` has `alt=""` because each anchor's `aria-label` carries
  the full business name — the aria-label IS the accessible name; never add
  alt text or a visible name span.
- **Master source is the client file `newlogo.png` (dark baked background).**
  Site assets are transparent cutouts made from it. Never serve newlogo.png.
- `assets/favicon.svg` still shows the retired D-sprig mark (Tier 1, own task).

## Asset rules (locked Nov 2 2026)
- **ASSET CACHE RULE:** when an image's content changes, give it a new
  filename or bump its `?v=` on every src, in the same commit. Images cache
  7 days (CDN + browser) — new bytes under an old URL silently serve stale.
- HTML is served `Cache-Control: no-cache` (.htaccess), so markup changes
  show immediately; versioned assets follow the asset cache rule above.
- **ASSET HANDOFF RULE:** files made in Claude chat must be downloaded by
  Stivo before Code can use them. Verify by dimensions + visual/hash check,
  never by byte size (downloads re-encode by a few KB). Duplicate downloads
  arrive as `name_1`, `name_2`, … — pick by newest/hash and report which.

## Forms (booking.html + contact.html)
- POST to Formspree via `fetch` in `main.js` (AJAX — user stays on the page);
  success check is Formspree's `data.ok`. Hidden `_subject` per form tells
  enquiries apart. Honeypot field is Formspree's `_gotcha`.
- **LIVE endpoint: `https://formspree.io/f/xzepodjv`** — both form `action`s
  (booking.html + contact.html), FIX 18 2026-08-21. Supersedes `xykqvdaw`,
  which is YEV's LIVE event-submission form in the same Formspree account —
  never reuse it. Same account pattern as refynme.com, but its OWN endpoint,
  never RefynMe's.
- Notifications route to **deblandeaumed@gmail.com** — CLOSED Sep 2026, verified
  by live delivery (Daphne receives them). Any future routing change happens in
  the Formspree DASHBOARD, not code, and is verified only by a real-browser
  submission landing in the inbox.
- If the endpoint is unreachable, the main.js guard shows a graceful
  "email/call us" message.

## Booking — Zanda (live Oct 2026)
- Daphne's own Zanda account (US region, practice "DeBlandeau Medical Aesthetics
  and Wellness, PLLC"). Separate from RefynMe's Zanda — never mix them.
- Client portal: https://clientportal.us.zandahealth.com/clientportal/deblandeaumedicalaestheticsand
- Booking URL used by every CTA:
  `https://clientportal.us.zandahealth.com/clientportal/deblandeaumedicalaestheticsand/appointment-booking`
  with `target="_blank" rel="noopener noreferrer"` — same pattern as refynme.com.
- All 36 former `href="booking.html"` CTAs open Zanda directly. booking.html keeps
  a "Book Online" link (in `#booking-embed-slot`) + the enquiry form as fallback,
  and has NO inbound internal links (direct URL only). The reachable enquiry path
  is contact.html, in every nav.
- Zanda portal settings (set 2026-10-06): Accept Online Bookings ON, Show Forms
  Page ON, Show Upcoming Appointments ON, Allow New Clients to Register ON,
  Client Verification = Email (SMS not available on the account).
- Zanda forms (Tools → Form Designer), all imported 2026-10-06, none visible on
  the portal by default: Neuromodulator Informed Consent, Dermal Filler Informed
  Consent, Medical Weight Loss and GLP-1 Informed Consent, Photo and Video
  Consent, Financial Policy and Cash-Pay Agreement, HIPAA Notice of Privacy
  Practices & Consent, Neuromodulator Initial Assessment, Medical Weight Loss
  Initial Assessment (all prefixed "DeBlandeau - "). Zanda's stock HIPAA form is
  deactivated. Source files + builder: `C:\Users\Administrator\Documents\deblandeau-zanda`.
- If a Book button ever shows Zanda's "not available for this practice" page,
  the cause is the portal setting, not the site — check Accept Online Bookings.

## Pending from Daphne
- **Zanda services:** portal still offers Zanda's sample services (Initial
  Consultation $120, Standard Consultation $170). Site advertises a FREE
  consult — real service list (name, length, price) needed.
- **Financial Policy blanks** in Zanda: deposit, no-show fee, declined-card fee,
  retail return window, payment methods ([DAPHNE TO SET]).
- **GLP-1 sourcing:** site says "FDA-approved GLP-1 medications"; if she uses
  compounded semaglutide/tirzepatide, that site copy must change.
- **Credential:** FNP vs FNP-C against her license (see Content rulings).
- About bio (3 paragraphs) + credential tags (restore markers are HTML comments
  in index.html + about.html)
- Real testimonials → the whole #testimonials section in index.html is
  commented out; re-enable it only when real names/locations exist
- Business hours — interim copy everywhere is "By appointment only"; per-day
  rows are preserved as an HTML comment in booking.html
- Professional photos → `assets/images/` holds the referenced filenames; owner
  decision: NO stock photos
- Aesthetics service list (services.html — comment marks the slot)
- Pricing stance; Instagram/Facebook links (social anchors were removed as
  dead — restore markers are comments in each footer)

## See also
`README.md` — fuller file map, color/content checklist, and embed instructions.
