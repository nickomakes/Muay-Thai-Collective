# AGENTS.md — Muay Thai Collective Standing Site Rules

Standing rules and brand guidelines for maintaining `muaythaicollective.ca`. Follow these rules for all copy, styling, layout, and script changes in this repository.

## 1. Hosting & Architecture
- **Hosting:** Static site hosted on GitHub Pages at `muaythaicollective.ca` (configured via `CNAME`).
- **Stack:** Single-file static HTML (`index.html`) with Tailwind CSS (CDN) and minimal vanilla JavaScript — no build step or framework required.
- **Location Disclosure:** List location publicly only as **Hastings-Sunrise, East Vancouver, BC**. Never publish the exact street address or unit number; address details are shared privately via Instagram DM after vetting and waiver completion.
- **Official Email:** `themuaythaicollective@gmail.com`.

## 2. Visual System & Brand Aesthetic
- **Aesthetic Direction:** Modern underground, hardcore/punk show-flyer / xerox zine look. Reject glossy commercial fitness tropes.
- **Palette (Hazard Yellow Edition):**
  - **Black:** Pitch Carbon Black `#080808` (`--c-bg`) for page backgrounds and button ink on yellow; `#121212` (`--c-bg-card`) for elevated cards/modals/footer.
  - **Crisp White:** Stark Xerox White `#FAFAFA` (`--c-ink`) for primary text, display mastheads, structural borders, and offset shadows.
  - **Bold Yellow:** Hazard Yellow `#FACC15` (`--c-accent`, foreground ink `#080808`) reserved for high-priority CTAs, promo callouts, Dymo tape labels, active links, and offset shadows.
- **Typography:**
  - **Display / Masthead:** Tall condensed display — **Anton** or **Oswald Bold** (`ALL CAPS`, tight line-height `0.86–0.98`; on mobile keep wider letter-spacing `0.02em`, `0.98` line-height, and `4px` shadow offset to avoid collision/overflow).
  - **Monospace / Technical & UI Meta:** **Space Mono** or **IBM Plex Mono** (uppercase bold/extrabold for nav, labels, buttons, schedule metadata, and pricing details). *(Note: `index.html` currently loads `Anton`, `Space Grotesk`, and `JetBrains Mono`; migrate/align to `Anton`/`Oswald Bold` + `Space Mono`/`IBM Plex Mono` when updating typography.)*
- **Brutalist Print Language:**
  - Strict `0px` `border-radius` on all cards, buttons, inputs, and modals — zero rounded pills and zero soft gradients.
  - Solid `2px` or `3px` borders in `#FAFAFA` or `#080808`.
  - Hard offset shadows (`4px 4px 0` or `6px 6px 0`) in `#FAFAFA` or `#FACC15` — never blurred drop shadows.
  - Subtle photocopy halftone dot grids (`.xerox-halftone`) and SVG grain noise (`.zine-noise`), rotated `-1deg` Hazard Yellow Dymo tape section eyebrows (`.dymo-tape`), and double-line flyer frames (`.flyer-frame`) for featured callouts.

## 3. Nomenclature, Voice & Tone
- **Session Naming:** Use **"Class"** (never `"Pads"`) and **"Open Gym"** only.
- **No Sparring References:** Do **not** include any references to sparring anywhere on the site (schedule, descriptions, pricing, CTAs, or copy).
- **Voice & Tone:** Direct, respectful, and unpretentious — write like a tight-knit martial arts collective speaking to experienced practitioners, never like a corporate sales funnel or commercial fitness ad.
  - Prefer concise action labels like `Subscribe →`, `Buy 10-Pass →`, `Buy Drop-In →`, `Buy 5-Pass Promo →`.
  - Avoid hype/sales-funnel copy (e.g., "Join our VIP fitness family!", "fat-blasting workout", "risk-free limited-time offer").

## 4. Instagram & Social Links
- **Handle:** `@the_muaythai_collective` (`https://www.instagram.com/the_muaythai_collective/`).
- **Public Account:** The Instagram account is **public**. Link directly to the profile / DM — do **not** describe the account as private or use "request to follow" copy.

## 5. Pricing, Payments & Tax Policy
- **Payment Processor:** Square Checkout links (`CAD`).
  - **Monthly Membership:** `$150 / month` — `https://square.link/u/9DLQ1nal`
  - **10-Card Pass:** `$210` (10 visits, 60-day expiry) — `https://square.link/u/hkEZKsWe`
  - **Drop-In:** `$25 / session` — `https://square.link/u/CcNHOXSd`
- **Tax Policy (BC):**
  - **5% federal GST:** Enabled on Square items and subscriptions.
  - **BC PST (7%):** Disabled (exempt).
- **Waiver & Terms:**
  - Mandatory BC-compliant digital liability waiver (`19+`) submitted via FormSubmit (`https://formsubmit.co/ajax/themuaythaicollective@gmail.com`) to email both the gym and participant, with `.txt` receipt download fallback.
  - Terms & Conditions specify 7 days' notice for monthly cancellations, flexible membership freezes, 60-day expiry on 10-card passes, and prorated refunds upon gym-initiated termination.

## 6. Active Promo & Automatic Expiry
- **Active Promo:** **5-Card Pass — $100** (limit 1 per student).
  - **Square Link:** `https://square.link/u/lOd0bYkf`
  - **End Date:** **February 28, 2027** (`2027-02-28T23:59:59-08:00`, `America/Vancouver`).
- **Auto-Hide & Fallback Behavior:**
  - Control visibility with a client-side JavaScript date check against `2027-02-28T23:59:59-08:00`.
  - Automatically hide the 5-Card Pass promo banner and promo card after February 28, 2027, and fall back to **"Free 1 Week Trial"** messaging/CTA.
