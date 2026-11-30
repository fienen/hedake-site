# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

- **Frequent headache sufferers:** People experiencing recurring headaches or migraines who track episodes over time to recognize patterns or share context with a clinician.
- **Everyday headache trackers:** People who want an uncomplicated personal log to keep track of occasional headaches without clinical overhead.

## Product Purpose

This website is the public home and documentation hub for **Hedake**, a headache tracking app. It introduces what Hedake makes possible, explains its approach clearly, and hosts user documentation and guides (`/docs/`). Success means a visitor—including someone currently dealing with a headache—can quickly understand whether Hedake fits their needs and find clear answers in the documentation without friction or sales pressure.

## Positioning

Hedake combines four qualities that rarely appear together in health-tracking apps:
- **Fast, low-friction logging:** Built to stay usable even during an active headache.
- **Pattern clarity over time:** Helps users look back on their own history to understand triggers, trends, and context.
- **Privacy-first, local data:** Personal health logs remain private and under the user's control, without required accounts or tracking.
- **No costs or subscriptions:** Free to use without paywalls or recurring fees.

## Operating Context

- Visitors may arrive while experiencing a headache, eye strain, or light sensitivity, or afterward while researching tools or looking up documentation.
- People using Hedake log episodes day to day and periodically review their history for personal insight or to bring context to medical appointments.
- The site is deployed as static files (including GitHub Pages) and may be served from either a root domain or a subdirectory.

## Capabilities and Constraints

- **Static HTML/CSS only:** No build step, bundler, or runtime dependencies.
- **Relative links:** All internal links and asset paths must remain relative so the site works when served from a subdirectory as well as a domain root.
- **Current site structure:** Homepage (`index.html`), documentation route (`docs/index.html`), and shared stylesheet (`styles.css`).
- **Undecided / unconfirmed product facts (do not invent):** Supported app platforms (e.g., iOS, Android, web), download/install URLs, release status/dates, and detailed feature workflows not yet documented in the repository.

## Brand Commitments

- Product name: **Hedake**.

## Evidence on Hand

- `index.html`: Existing introductory copy framing Hedake as a simple headache tracking app for building clarity one day at a time.
- `docs/index.html`: Placeholder documentation page noting that guides and app documentation will live there.
- `README.md`: Local preview (`python3 -m http.server 8000`) and static/GitHub Pages deployment instructions.
- **Absences (must not be fabricated):** No app screenshots, product demos, download links, testimonials, user counts, clinical endorsements, or release notes exist in the repository yet.

## Product Principles

1. **Respect the user's headspace:** Assume visitors may be in pain or fatigued; prioritize clarity, brevity, and low cognitive load over marketing flourish.
2. **Earn trust through restraint and privacy:** Make the privacy-first, local-data, zero-subscription stance plain and verifiable—never use dark patterns, upsells, or invasive tracking.
3. **Keep the architecture simple and durable:** Preserve zero-dependency static HTML/CSS and relative routing so the site stays fast, portable, and easy to maintain.
4. **Stay truthful to what exists:** Communicate Hedake's purpose and differentiators clearly without fabricating screenshots, app store availability, testimonials, or unconfirmed features.

## Accessibility & Inclusion

- **Headache-friendly accessibility:** Visitors may be experiencing photophobia, light sensitivity, visual fatigue, or cognitive strain. Future work must prioritize comfortable readability, clear hierarchy, predictable navigation, keyboard focus visibility, and low-stimulus presentation.
