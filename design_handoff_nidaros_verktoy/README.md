# Handoff: Nidaros Verktøy — utleie-nettsted

## Overview
Markedsføringsnettsted for Nidaros Verktøy, en liten, personlig bedrift i Trondheim som leier ut Dewalt-verktøy til hobbybrukere (menn, 30–50 år). Tre sider: forside, produktoversikt (12 verktøy), og kontakt/booking. Bookingen er i denne prototypen kun et mockup-skjema — ingen faktisk booking-logikk eller backend finnes ennå.

## About the Design Files
The files in this bundle (`Forside.dc.html`, `Produkter.dc.html`, `Kontakt.dc.html`) are **design references built in HTML** — static prototypes showing intended look, layout, copy and basic interaction, not production code to copy directly. The task is to **recreate these designs in the target codebase** (for Lovable, that means a React + Tailwind/shadcn-style project) using its established patterns and components — not to embed or link this raw HTML. If no environment exists yet in the Lovable project, standard React + component library conventions apply.

Note: the HTML uses a lightweight custom templating layer (`<x-dc>`, `support.js`, `<image-slot>` web component) specific to the design tool that produced it. None of that infrastructure should be carried into the target codebase — it's scaffolding for previewing the design only. Treat `styles.css` as the token/style reference, not as a stylesheet to import verbatim (though it can be, if the target project has no existing design tokens).

## Fidelity
**High-fidelity (hifi).** Colors, typography, spacing, and copy are final for this round. Recreate the UI closely using the codebase's existing libraries and patterns; pixel-perfect on desktop widths is the goal. No responsive/mobile layout has been designed yet — see Interactions & Behavior.

## Screens / Views

### 1. Forside (Home) — `Forside.dc.html`
**Purpose:** First impression, pitch the value prop, drive to booking or product list.

**Layout:** Single column, max-width 1200px centered, `background: var(--color-bg)`. Sections stacked vertically, each `padding: 32px 16px` (space-8 / space-4), separated by 2px horizontal rules (`.hr`, full divider color, in a 16px-margin wrapper).

**Components, top to bottom:**
1. **Nav bar** (`.nav`): flex row, `gap:16px`, `padding:12px 16px`, bottom border 2px divider. Left: brand wordmark "Nidaros Verktøy" (Archivo 800, 18px, `margin-right:auto`). Center/right: text links "Hjem" / "Verktøy" / "Kontakt" (14px, active page in accent color `#b38600`-ish — see Design Tokens). Right-most: primary button "Book nå".
2. **Hero** (2-col grid, `1.1fr 1fr`, gap 32px, vertically centered):
   - Left: outline tag "Trondheim & omegn"; H1 "Trenger du et Dewalt-verktøy i helga?" (56px, max-width 11ch, tight tracking); paragraph (18px, max-width 46ch, 85% opacity) pitching the two-person local business; two buttons side by side — primary "Book nå", secondary (outlined) "Se alt utstyret".
   - Right: image placeholder, 4:3, grayscale-filtered (photo of tool/owner — to be supplied).
3. **"Slik fungerer det" (How it works)**: kicker label "Slik fungerer det" (13px uppercase, accent-700) + H2 "Tre steg, så er du i gang". 3-column grid, gap 24px. Each column: big numeral "01"/"02"/"03" (Archivo 800, 40px, accent color), H4 step title, muted paragraph body. Steps: *Ta kontakt* (ring/sms/melding), *Hent verktøyet* (hent på lager i Trondheim), *Lever tilbake* (rent og enkelt, ingen skjulte gebyrer).
4. **"Utvalg" (Featured tools)**: header row with kicker "Utvalg" + H2 "Noe av det folk leier mest" on the left, ghost-button link "Se hele utvalget →" on the right. 4-column card grid, gap 16px. Each card (`.card.elev-sm`, surface background, small shadow, 12px padding): grayscale image placeholder 4:3, small uppercase kicker (category, accent color), card title (17px bold), body copy (13px, 80% opacity), price meta line (11px, muted) e.g. "kr 249/dag · kr 399/helg". 4 tools featured: Vinkelsliper 125mm, Kjedesag 18V 30cm, Stikksag DCS335N, Boreskrutrekker DCD790.
5. **"Lokalt og personlig" (About)**: 2-col grid `1fr 1.3fr`, gap 32px, centered. Left: square grayscale image placeholder (owner photo). Right: kicker "Lokalt og personlig", H2 "Vi kjenner Trondheim, og vi kjenner verktøyet", paragraph (16px, max 52ch, 85% opacity) about being a small local operation, not a chain. Below: two stat blocks side by side (gap 24px) — "10+ år" / "i bransjen" and "100%" / "ekte Dewalt" (numbers in Archivo 800 28px, labels muted).
6. **Footer**: dark background (`var(--color-text)`, i.e. near-black), light text, 4-column grid, gap 16px, padding 32px/16px. Col 1: brand name + one-line tagline. Col 2: "Sider" nav links (Hjem/Verktøy/Kontakt). Col 3: "Kontakt" — phone + email. Col 4: "Åpent" — opening hours (Man–fre 16–19, Lør 10–14).

### 2. Produkter (Products) — `Produkter.dc.html`
**Purpose:** Browse the full rental catalog (12 items) and jump to booking.

**Layout:** Same nav + footer as Forside. Header section: outline tag "12 stk på lager", H1 "Alt utstyret vårt", paragraph explaining daily/weekend pricing and offering phone help. Then a 4-column card grid (gap 16px) of **12 cards**, same card component as the homepage's featured grid, each additionally including a full-width secondary button "Book nå" (`.btn-block.btn-secondary`) at the bottom of the card, linking to Kontakt.

Full product list (name, category kicker, one-line body, price):
1. Vinkelsliper 125mm (Sliping) — 18V XR Brushless — kr 249/dag · kr 399/helg
2. Kjedesag 18V 30cm (Hage) — kr 299/dag · kr 449/helg
3. Flexvolt-batteri DCB547 (Tilbehør) — kr 79/dag · kr 149/helg
4. Veggsliper DCE800N-XJ (Sliping) — kr 299/dag · kr 449/helg
5. Støvavsugadapter 35mm (Tilbehør) — kr 79/dag · kr 149/helg
6. Stikksag DCS335N (Kutting) — kr 249/dag · kr 399/helg
7. Overfres/kantfres D26204-QS (Finish) — kr 249/dag · kr 399/helg
8. Dykksag/senkesag 54V DCS520NT (Kutting) — kr 299/dag · kr 449/helg
9. Spikerpistol/dykkertpistol DCN660 (Snekring) — kr 249/dag · kr 399/helg
10. Eksentersliper DCW210 (Finish) — kr 249/dag · kr 399/helg
11. Høvel DCP580 (Finish) — kr 249/dag · kr 399/helg
12. Boreskrutrekker DCD790 (Allround) — kr 249/dag · kr 399/helg

Each card needs a product photo (grayscale) — currently placeholders.

### 3. Kontakt (Contact/Booking) — `Kontakt.dc.html`
**Purpose:** Mock booking form + direct contact info.

**Layout:** Same nav/footer. Header: kicker "Book nå", H1 "Si ifra hva du trenger, så fikser vi resten", intro paragraph. Below: 2-column grid, gap 32px.
- Left: booking form (`display:flex; flex-direction:column; gap:16px`) with fields — Navn (text), Telefon (tel), Hvilket verktøy trenger du? (text), Når trenger du det? (textarea) — then a full-width primary submit button "Book nå", and a small muted disclaimer: "Dette er en demo — bruk telefon eller e-post under for å faktisk booke."
- Right: three info cards, stacked (gap 24px): Ring/sms (phone number as title), E-post (email as title), Hent utstyret (address + opening hours).

**Important:** the form currently does `event.preventDefault()` and does nothing else — it is not wired to any backend. The developer should implement real submission (e.g. to an email service, CRM, or booking backend) or, per product decision, keep it a "call us" soft-CTA.

## Interactions & Behavior
- **Navigation:** simple multi-page links between the 3 screens; active page indicated by accent-colored text + `aria-current="page"`.
- **Hover states:** nav links and footer links turn accent-colored on hover; primary buttons lighten one ramp step (`accent-400`) on hover, darken (`accent-600`) on press; secondary/outlined buttons get a subtle dark tint fill on hover; ghost button (text link with arrow) gets a faint accent-tinted background on hover.
- **Focus:** all interactive elements get a 2px solid accent outline on keyboard focus (`:focus-visible`), 2px offset.
- **Form:** no client-side validation implemented in the prototype; real implementation should validate name/phone as required, tool selection likely a dropdown/multi-select against the catalog, and a date range or free-text availability field.
- **Booking CTA behavior:** "Book nå" throughout the site is a **mockup only** — it either links to the Kontakt page or (on the form) does nothing on submit. Decide with the client whether real booking/availability logic is in scope for this build or whether "phone/SMS to book" remains the actual flow (copy currently nudges toward calling/texting as the "real" booking path).
- **Responsive/mobile:** not designed in this pass — grids are fixed at 3–4 columns and will need responsive breakpoints (stack to 1–2 columns under ~768px) for mobile, which is important given the target audience will likely browse on phones.

## State Management
No dynamic state in the prototype (fully static markup, one `preventDefault` on the contact form). For production:
- Form field state (name, phone, tool selection, desired dates) + basic validation state.
- Optional: tool availability/inventory state if real booking is implemented (not designed here — flag to product for scope).
- Optional: active-nav-link state is currently just per-page static markup (`aria-current`); a SPA router should compute this from route instead.

## Design Tokens

**Colors** (adjusted to a Dewalt-inspired yellow/black palette; source of truth is `styles.css`):
- `--color-bg`: `#f3f2f2` (page background, off-white)
- `--color-surface`: `#eae9e9` (card background)
- `--color-text`: `#201e1d` (near-black; also used as footer background)
- `--color-accent` / `--color-accent-2`: `#b38600` (deep amber — text-safe accent, used for links/kickers on light bg)
- `--color-divider`: `color-mix(in srgb, #201e1d 40%, transparent)` (2px rule color)
- Accent ramp (Dewalt yellow, same for accent and accent-2): 100 `#fff8e1`, 200 `#ffedb3`, 300 `#ffe082`, 400 `#ffd54a`, 500 `#ffc107` (button fill — Dewalt yellow), 600 `#e6ac00`, 700 `#b38600`, 800 `#7a5900`, 900 `#4d3800`
- Neutral ramp: 100 `#f8f4f4` → 900 `#2d2b2b`
- Buttons: primary background `accent-500` (`#ffc107`), text stays dark (`--color-text`) for contrast — not white — hover `accent-400`, active `accent-600`.

**Typography:**
- Font family (headings + body): Archivo (Google Fonts), weights 400/600/800
- Heading weight: 800; line-height 1.12; letter-spacing -0.015em
- Scale: h1 42px / h2 32px / h3 25px / h4 20px / h5 16px / h6 13px (uppercase, 0.08em tracking) — note: hero H1 on Forside is overridden to 56px inline
- Body: 15px base, line-height 1.55
- Card title 17px/800weight, card body 13px/80% opacity, card meta 11px

**Spacing scale:** 4 / 8 / 12 / 16 / 24 / 32 px (space-1 through space-8, skipping 5/7)

**Radius:** 0px everywhere (`--radius-sm/md/lg`) — sharp corners throughout, by design (Modernist system).

**Shadows:**
- sm: `0 1px 2px color-mix(in srgb, #2d2b2b 14%, transparent)`
- md: `0 3px 10px color-mix(in srgb, #2d2b2b 16%, transparent)`
- lg: `0 12px 32px color-mix(in srgb, #2d2b2b 22%, transparent)`

**Buttons:** `.btn` base 14px/800weight Archivo, `padding: 8px 14.4px`, 0 radius. Variants: primary (filled accent-500), secondary (outlined, divider-color border), ghost (text-only, accent color), block (full width, left-aligned text).

**Cards:** `padding:12px`, `gap:8px`, surface background, 0 radius, optional `elev-sm/md/lg` shadow.

**Images:** all photography wrapped in `.grayscale` (CSS `filter: grayscale(1) contrast(1.08)`) — every photo across the site should render in black & white, not color.

## Assets
All product/owner photography is currently **placeholder** (drag-and-drop image slots in the prototype, not real files) — client needs to supply:
- 1 hero image (tool or owner in action, 4:3)
- 1 owner/team photo (square, 1:1)
- 12 product photos (one per tool listed above, 4:3), or reuse the 4 already referenced on the homepage for the featured set
No icon set or logo file exists yet — brand is currently wordmark-only ("Nidaros Verktøy" in Archivo 800).

## Files
- `Forside.dc.html` — homepage
- `Produkter.dc.html` — product catalog (12 items)
- `Kontakt.dc.html` — contact/booking page
- `styles.css` — design tokens + component CSS classes referenced above (source of truth for all colors/type/spacing/shadows)
- `image-slot.js` / `support.js` — prototype-only scaffolding (drag-drop image placeholder + template runtime); **do not port these into the production codebase**, they're previewing infrastructure only.

Placeholder contact info to replace before launch: phone `900 00 000`, email `post@nidarosverktoy.no`.
