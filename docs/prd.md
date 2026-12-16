# Product Requirements Document: The Lamplight Repertory Cinema

- Repository: `w0014-indie-cinema-program`
- Concept: Independent cinema program and film archive
- Owner: gtkrshnaaa
- Status: Implemented (v1)
- Design direction: Retro newsprint cinema program with marquee bulbs and ticket stubs

## 1. Product Summary
The Lamplight is a design stock independent cinema site with a monthly film program, ticket stub tray, schedule, projection journal, and visit guide.

## 2. Goals
- Present each film with clear credits and print details.
- Make showtimes and ticket holds simple.
- Share projection and programming notes.
- Create a retro film-poster design distinct from every other stock repo.

## 3. Non-Goals
- No user accounts, payments, or backend service in v1.
- No third-party booking, ticketing, or e-commerce API integrations.

## 4. Target Audience
Local film lovers, students, and visitors who prefer repertory screenings and restored prints.

## 5. Brand and Visual Direction
Warm newsprint cream, near-black ink, cinema red and teal accents, Anton poster display type with Courier Prime typewriter body, marquee bulb borders, and perforated ticket shapes. This repository ships a bespoke `src/styles/site.css` with no shared stock template stylesheet.

## 6. Routes and Information Architecture
| Route | Purpose |
| --- | --- |
| `index.html` | Home with hero, featured items, story band, journal preview, and visit call to action |
| `pages/films.html` | This month on screen catalog with search, filters, and tickets |
| `pages/films/<slug>.html` | Eight detail pages with facts, notes, and related items |
| `pages/journal.html` | Journal index |
| `pages/journal/<slug>.html` | Four full journal articles |
| `pages/schedule.html` | Schedule |
| `pages/visit.html` | Visit |

## 7. Content Model
- Catalog item: id, name, category, price, unit, badge, short copy, description, notes, story, four fact pairs (Director, Year, Runtime, Print), three detail sections, tint, and Three.js model metadata.

## 8. MVP Features
- Home, catalog, eight detail pages, journal index and four articles, and 2 info pages.
- Live search, category filters, empty state reset, quick look modal with focus trap, favorites, and persistent ticket stub tray drawer.
- Eight procedural Three.js renders screenshotted through headless Chromium and optimized to 720px PNGs.
- Automated Playwright coverage and sealed 100/100 visual verification evidence.

## 9. Interaction and State
- Storage prefix: `indie-cinema-program` for favorites and ticket stub tray state in localStorage.
- Modal and drawer trap focus, close on Escape, and restore focus on close.

## 10. Accessibility and Performance
- Semantic landmarks, skip link, visible focus rings, live status region, and zero automated axe violations.
- Images use intrinsic dimensions, lazy loading below the fold, and compressed optimized PNG renders.

## 11. Technical Constraints
- Static HTML, modular CSS, and classic deferred JavaScript through `window.LamplightApp`.
- Works from `file://` and from an unprivileged nginx container with dynamic 50% host resource caps.
- Pinned dependencies: `@axe-core/playwright` 4.14.1, `@playwright/test` 1.65.2, `three` 0.187.0.

## 12. Implementation Status
All PRD routes, data models, interactions, Three.js item renders, automated checks, and sealed verification evidence are implemented in v1. Verification package: `tests/verifications/tasks/task-002-indie-cinema-program/VERIFICATION.md`.
