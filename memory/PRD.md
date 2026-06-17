# ServiceCo™ — Static Local Service Business Template

## Original Problem Statement
Single-page, fully static business website (HTML + CSS + JS only). Zero backend, zero APIs, zero databases. Reusable local service business template. Pure frontend in one HTML file, one CSS block, one JS block. Google Fonts only.

## Architecture
- **Single file**: `/app/frontend/public/index.html` contains all HTML, one `<style>` block, and one `<script>` block.
- **React stub**: `/app/frontend/src/App.js` returns `null`; CRA mounts on a hidden `#root` so the dev server runs but does not interfere with the static page.
- **No backend** is used by the page.

## User Personas
- Small/local service business owners reusing the template (cleaning, handyman, lawn, etc.).
- End customers visiting on desktop or mobile to get an instant price and contact the business.

## Core Requirements (static)
- Sticky nav (frosted glass) with "Book an Appointment" ghost button → scrolls to estimate.
- Hero: 90vh, large clamp(48–80px) headline, blue CTA, animated radial-gradient blue orb.
- Features bento grid (3 cards): Fully Insured / Eco-Friendly / 5-Star Rated.
- Instant Estimate calculator (vanilla JS): 3 sizes × 2 tiers = 6 hardcoded price bands.
- Contact block: static info column + form (no submission, local confirmation only).
- Footer: © 2025 ServiceCo™.
- Theme: #0A0A0A bg, #111 surface, #1E1E1E border, #0070F3 accent, 16px card radius, 8px button radius, blue glow on hover.
- Mobile responsive down to 390px.

## Implemented (2026-12)
- All six sections built and verified.
- Pricing matrix verified for all 6 combinations.
- Form submit → "✔ Message Received!" for 3s, then resets.
- Smooth scroll for all anchor CTAs (with nav offset).
- Zero console errors.

## Backlog / Future Ideas
- P1: Add testimonials carousel section (static).
- P1: Add FAQ accordion (CSS-only via `<details>`).
- P2: Add service-area list / hours grid.
- P2: Wire form to a no-backend service (e.g., Formspree) if owner wants real submissions.
- P2: Add SEO meta tags, OG image, JSON-LD LocalBusiness schema.
