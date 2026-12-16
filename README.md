# Hedley Sydney — SiteNova redesign concept

A complete single-page React concept for Hedley Sydney, with the original homepage information architecture represented as a responsive editorial experience. The project uses React, TypeScript, Vite, Three.js, GSAP ScrollTrigger and Lucide icons.

## Run locally

1. Install Node.js 20 or newer.
2. Open this folder in a terminal.
3. Run `npm install`.
4. Run `npm run dev` and open the local address printed by Vite.
5. Run `npm run build` to create the production build; `npm run preview` serves that build locally.

## What's included

- Responsive header, desktop navigation and accessible mobile menu.
- A real Three.js WebGL scene in the hero (not a static illustration). It responds to pointer movement, pauses when off-screen, limits device pixel ratio, and falls back when WebGL is unavailable or reduced motion is requested.
- Original homepage proposition, AI visibility mini-audit CTA, positioning section, three homepage service cards, four-step methodology, anonymised case studies, published testimonials, insights, founder biography, principles, FAQ and consultation CTA.
- Additional verified service-page detail for Marketing Advisory and the AI Visibility and Positioning Audit.
- Original consultation booking destination, mini-audit destination, readiness check, founder LinkedIn and published article destinations.
- No duplicated contact form: the consultation CTA opens the original Microsoft Bookings journey, and the mini-audit CTA opens Hedley Sydney's existing form.

## Source fidelity and items to confirm with the client

- Content was checked against the public homepage, Services, Work, Insights, About, Contact, AI Visibility Audit and Readiness Check pages on 15 December 2026.
- The three homepage service cards and original four-step method retain the homepage wording. Marketing Advisory and AI Visibility are included from the Services page.
- The three case studies are anonymised on the original website; the project keeps those anonymised descriptions and published figures. The three testimonials and attributions are retained from the homepage.
- Marc Fletcher's portrait, Hedley Sydney's visible logo image, the original booking destination, the AI mini-audit destination, readiness check and direct article links are referenced from the live site.
- The live site's CSS token source could not be extracted in this environment. The accent colours are visually sampled from the published logo artwork; the exact original hex tokens and font declarations have not been independently verified. Neutral dark and warm-light surfaces are supporting design choices, not claims about the official brand guide.
- The homepage displays a “Trusted by these brands” strip, but the logo names/assets were not available in the text capture. No client logos have been invented. Confirm and add the approved logo assets before launch.
- The original pages include some duplicated or inconsistent content in their crawled text; the prototype avoids duplicating repeated case-study metrics and uses the distinct published results.

## Verification status

The React/TypeScript source has been edited and syntax-parsed by the TypeScript compiler. A full dependency install and production build could not be completed in this environment because `npm install` timed out while fetching packages. Consequently, the app has **not** been browser-tested here, and the WebGL scene, external assets, mobile layout and third-party destinations still need a local run and QA pass before presenting it as production-ready.

## Project structure

- `src/main.tsx` — React page, verified content, navigation and Three.js scene
- `src/styles.css` — responsive visual system, motion and accessibility styles
- `index.html` — document metadata and font preconnects
- `vite.config.ts` — Vite + React configuration
