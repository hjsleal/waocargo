# Wcargo website — DRAFT (Option A, static site)

Built 2026-11-08 (Sunday evening) from the user's site spec
(`~/workspace/user/files/waocargo_site_instructions.md` and
`waocargo_site_instructions-2.md`, both sent 2026-11-08) after his decision
the same day to launch on **Option A — static site, $0** for the Nov 24, 2026
recruitment launch. **Not published anywhere.** This is a local draft for
review; deploying to Cloudflare Pages still needs the open Cloudflare-account
question answered.

Updated 2026-11-08 evening: the 3 real logos are swapped in, and the
address, WhatsApp number and contact@weightcargo.com are on the site.
Favicon added the same evening (assets/favicon.png, referenced on all
18 pages).

Amendment #1 applied 2026-11-09 (user file `Index.md`): the home page is
now a splash gateway (see below); header logo 130px with a trilingual
slogan and no “Wcargo” text; footer brand right-aligned as
“Wcargo Inc.” with a 130px logo; Terms of Service and Privacy Policy
written in EN / FR / ES.

## How to preview

Open `index.html` in a browser (double-click it), or serve the folder with any
static server. No build step.

## What is in the draft

- `index.html` — splash / language gateway (Amendment #1): full-screen
  `cargo-banner.jpg` background, centered `waocargo-hero-index.png` logo,
  and 3 flag icons (US / France / Spain) linking to `home.html?lang=en`,
  `?lang=fr`, `?lang=es`. No header, no content — it is the front door.
- `home.html` — the actual home page (moved from the old `index.html`):
  fixed header (Home, Services → To Carriers / To Brokers, Contact),
  animated rotating hero message, For Carriers section (services + 9% semis
  / 7% hotshots-box trucks pricing), For Brokers section, Our Platform
  section (QuickManage AI + DAT One, Truckstop, 123Loadboard), Contact form,
  and the 4-column footer.
- `styles.css` — SUSE font, primary `#45062b`, secondary `#fc410e`,
  backgrounds `#eeeeee` / `#272727`, footer `#eeeeee`. Buttons: 0px radius,
  15px right border in the opposite colour, hover swaps background and
  right-border colours — exactly as specified. Header logo 130px with the
  slogan underneath (secondary colour, menu-item size); footer brand
  right-aligned, company name not bold in `#99999a`, footer logo 130px.
- `script.js` — EN / FR / ES language switcher (54 strings translated on the
  home page) + the animated hero rotator (4 messages per language).
  `?lang=` links (from the splash) and the saved language (localStorage)
  are honoured on every page; legal pages use `data-lang-block` sections
  so each language shows its own text.
- `pages/` — 17 stub pages, one per footer link (Context 4, Notice 4,
  Services 4, Integration 5), each with a short draft starter grounded in
  the goal's service-offer file. Terms of Service and Privacy Policy are
  now full texts in EN / FR / ES (see below); the other 15 stubs are still
  EN-only starters. Legal pages are marked DRAFT and must be reviewed by a
  professional before launch.
- `assets/` — the 3 real logos (received 2026-11-08, swapped in from the
  user's SVGs: dark-backgrounds → `logo-dark.svg`, light-backgrounds →
  `logo-light.svg`, footer → `logo-footer.svg`) + `favicon.png` (the user's
  Wao-Herp-Favicon.png, 100×100, referenced on every page) +
  `cargo-banner.jpg` (splash background, 1600×1065 — compressed 2026-11-09
  from the 3.4 MB PNG to a 275 KB JPEG, same image) +
  `waocargo-hero-index.png` (splash logo, 350×200, transparent) +
  `icon1.svg` (US flag → English), `icon2.svg` (French flag),
  `icon3.svg` (Spanish flag).

## Placeholders / TODOs before launch

1. **The 3 real logos** — ✅ done 2026-11-08 evening. The user's SVGs are
   in `assets/` as `logo-dark.svg`, `logo-light.svg`, `logo-footer.svg`.
   (Note: `logo-light.svg` is in place but not yet shown anywhere on the
   page — the header uses the dark version, the footer its own. It is ready
   for any light-background spot.)
2. **Meta Pixel ID** — placeholder comment in `index.html` head. Paste the
   Pixel ID from Meta Events Manager before Nov 24 so the campaign can use
   it from day 1.
3. **Social links** — WhatsApp is live (`https://wa.me/16073654847`,
   +1 (607) 365-4847, footer icon + Contact section). Facebook Page URL and
   Instagram profile still link to `#` — fill those in when known.
4. **Contact form** — ⏸️ HubSpot embed NOT used for now (user, 2026-11-09):
   one HubSpot form displays in a single language only (English), so the
   site keeps the `mailto:contact@weightcargo.com` form, which translates with
   the language switcher. The HubSpot code is kept on file (portal 343862772,
   form `aef52dba-8a84-4500-ada5-fa1b1f698194`, region na3) — to use HubSpot
   later, create one form per language (EN / FR / ES) and the site will show
   the matching one. The email / address / WhatsApp line below the form stays
   as a fallback contact path.
5. **Address** — ✅ on the site (Contact section + footer):
   1876 rue Gareau, Longueuil, QC J4N 1E4, Canada.
6. **Legal pages** — ✅ written in EN / FR / ES (Terms: services, fees,
   no forced dispatch, carrier obligations, payments, cancellation,
   liability, Quebec law; Privacy: collection, use, sharing, cookies,
   retention, rights under PIPEDA + Quebec Law 25). Still DRAFT: they must
   be reviewed by a professional before launch. Note: the amendment wrote
   “PIPETA law” and “Quebec Law 35” — read as typos for PIPEDA and Quebec
   Law 25 (the private-sector privacy law); confirm if other laws were
   meant.

## One question for the user — the two spec files differ

He sent the spec twice (22:51 and 22:57, Nov 8). The second file silently
drops two items that were in the first:

- **QuickManage AI TMS + the top 3 load boards** (first file §3: "Wcargo
  will use the TMS QuickManage AI … and at least the main 3 loadboards")
- **The animated message on the home page** (first file §5: "animated gift
  iconic message between images and text")

The draft **includes both** (Our Platform section + rotating hero), on the
assumption the second file lost them in re-saving rather than by intent.
If he meant to drop them, removing them is a one-line change — just say so.

## Two spec typos, fixed with the closest valid values

- Footer background written `#eeeee` (5 digits, invalid) → used `#eeeeee`.
- Footer font colour written `#9999A` (invalid) → used `#99999a`.

## What is NOT in this draft

- No deployment, no DNS change, no Cloudflare wiring (needs his account).
- No Meta Pixel, no Messenger plugin (Pixel ID not yet created).
- No income/revenue claims anywhere (per the service-offer file's FTC caution:
  no unqualified earnings promises).
- No new facts invented: pricing, services, equipment, onboarding checklist
  and platform claims come from `offre-de-services.md`, QuickManage's own
  site (quickmanage.ai, read 2026-11-08) and the 2026 load-board comparisons
  (DAT One largest, Truckstop, 123Loadboard).

## Next steps

1. ~~User sends the 3 SVG logos → swap into `assets/`.~~ ✅ Done 2026-11-08.
2. ~~User answers: keep QuickManage + animated hero, or drop them?~~ ✅ KEEP both (user, 2026-11-09).
3. Fill Pixel ID + Facebook / Instagram links; ~~decide on phone number~~ (WhatsApp is the public number).
4. ~~User pastes the HubSpot form embed code (announced in Amendment #1 but not included) → wire the contact form.~~ ✅ Done 2026-11-10 (Amendment #2) — two HubSpot forms by audience on a dedicated Contact page (see below); the earlier "3 forms by language" idea is superseded.
5. Professional review of the Terms + Privacy texts.
6. Review the home page copy (EN/FR/ES) and the 15 remaining stub pages.
7. Deploy to Cloudflare Pages once the Cloudflare-account question is settled.

---

## Amendment #2 (user, 2026-11-10 — file `wao-website-amendment-2-instructions.md`)

- **Splash icons replaced**: `assets/icon1.svg` (US), `icon2.svg` (FR), `icon3.svg` (ES) are the new files the user sent (Icon1-2 / icon2-2 / icon3-2).
- **Header**: slogan now sits **beside** the logo (not under it), 22px, bold, secondary colour. Stacks under the logo again below 760px.
- **FR "Broker" → "Courtier"** everywhere in French: `script.js` FR strings, Terms FR block. English and Spanish keep "Broker".
- **Contact page (new `pages/contact.html`)**: the mailto form is gone from home.html. The Contact page holds the two HubSpot forms the user sent — Carriers: https://5oq67o.share-na3.hsforms.com/2rvUtuoqERQCtpfobH2mBlA — Brokers/Courtiers: https://5oq67o.share-na3.hsforms.com/27TyAukfeQwmLwha0HGEfAg — as link buttons (the share links are HubSpot-hosted form pages; no embed code was supplied). All nav "Contact" links now point to the Contact page. Home keeps a short Contact section with a button to it.
- **Footer**: brand column (logo, company name, social icons, address, email) is now **centered** (`align-items: center; text-align: center`).
- **Privacy page replaced** with the user's supplied content (EN/FR/ES, 11 sections, dated 2026-11-10): PIPEDA + Quebec Law 25 confirmed, Privacy Officer Hernan Sanchez, compliance@weightcargo.com. The DRAFT banner is kept (professional review still pending). The bracketed address in the supplied files was rendered as the clean full address (1876 rue Gareau, Longueuil, QC J4N 1E4, Canada).
- **Cookie consent banner added** (all 20 pages): the new Privacy text promises a banner; non-essential cookies stay off by default, choice stored in localStorage (`wao-cookies`). No tracking cookies exist yet (Pixel not installed).
- **Freight-market reference**: the Instructions file's long freight-market section (haul types, segments, truck types, Canada/US territory division) is saved as reference only — NOT published as site content.
- **Not received**: the user said Privacy *and* Terms files were attached, but only the 3 Privacy files arrived — the Terms page keeps the Amendment #1 draft text. Ask him to resend the Terms files if they exist.
- **Flagged to the user (not changed)**: the supplied Privacy text says onboarding forms are "via embedded Google Forms" — the site now uses HubSpot forms. He should confirm whether to change that line to HubSpot.

## Amendment #2b (user, 2026-11-10 — same day, after his check)
- **Footer rule: the full footer (4 link columns + brand column with logo, company name, social icons, address, email) shows on ALL pages.** The 18 stub pages previously had only the copyright line — replaced with the full footer. The splash (index.html) had no footer at all — full footer added below the gateway.
- **Slogan: beside the logo, 22px bold, on ALL screen sizes.** The mobile rule that stacked the slogan under the logo below 760px was removed — it contradicted the instruction. (The row/22px rule itself was already live in the Amendment #2 deploy; the user was likely seeing a cached stylesheet — hard refresh Ctrl+F5 / Cmd+Shift+R.)
