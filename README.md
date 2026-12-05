# Prayer_with_the_Pilots
Website for GIT 515

# Prayer with the Pilots — GIT 515 Capstone Project

**Author:** Ruby Dawson  
**Course:** GIT 515  
**Published Site:** [(file:///C:/Users/rubyt/OneDrive/Documents/GIT-fall2026/Prayer%20with%20the%20Pilots/Prayer_with_the_Pilots/index.html#rsvp)]  
**Repository:**[(https://github.com/RDawson8/Prayer_with_the_Pilots)]

## Project Overview

**Prayer with the Pilots** is a single-page community event website built with semantic HTML5 and CSS. It invites church community members to gather, listen to albums by Twenty One Pilots (*Clancy* and *Trench*), unpack lyrical themes through a faith perspective, check the November 2026 schedule, and RSVP for gatherings—including the "Twenty-One Pie-lots" baking contest.

## Repository Structure
/
├── index.html          # Semantic HTML5 markup, SEO metadata, & Schema.org JSON-LD
├── styles.css          # Layered CSS (@layer), custom properties, Grid, & Container Queries
├── README.md           # Project overview, release notes, & AI disclosure
└── docs/               # Planning artifacts, wireframes, & validation evidence
```

## Architecture & Build Highlights 

* **CSS Cascade Layers & Tokens:** Uses `@layer reset, base, layout, components, utilities;` alongside CSS custom properties (`--color-brand-red`, `--space-fluid`) to manage specificity cleanly without `!important` overrides.
* **Responsive Layout & Container Queries:** Pairs a fluid CSS Grid (`repeat(auto-fit, minmax(min(100%, 320px), 1fr))`) with `@container (min-width: 480px)` on `.events-container` so event cards adapt based on their own parent width rather than only the viewport.
* **Fluid Typography & Spacing:** Uses `clamp()` for headings (`h1`, `h2`) and layout padding so text scales smoothly from 375px mobile screens up to desktop monitors and at 200% browser zoom.
* **Accessibility:**
  * Includes a keyboard-accessible `.skip-link`, semantic landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`), and properly scoped table headers (`scope="col"`, `scope="row"`, `<caption>`).
  * Uses WCAG AA compliant color contrast (`#b92316` on `#ffffff` at 5.98:1) and a high-contrast dual-ring `:focus-visible` indicator.
  * Form inputs include explicit `<label>` pairings, `aria-describedby` hints, `<fieldset>`/`<legend>` radio grouping, and `@media (prefers-reduced-motion: reduce)` support.
* **Discoverability & Print Support:** Includes descriptive `<title>`, `<meta name="description">`, Open Graph tags, Schema.org `Event` JSON-LD structured data, and a clean `@media print` stylesheet.

---

## Release Notes & QA Evidence 
| **HTML Validation** | W3C Markup Validator | 0 Errors, 0 Warnings | Removed invalid `<p></p>` tag nested inside `<select>` `<option>` element; completed Schema.org `Event` enumeration URLs. |
| **CSS Validation** | W3C CSS Validator | 0 Errors | Fixed duplicated `@media print` block and removed stray closing braces at end of `styles.css`. |
| **Broken Links & Anchors** | Manual & Anchor Audit | 100% Valid | Verified all in-page jump links (`#top`, `#featured-events`, `#schedule`, `#rsvp`) and relative `styles.css` link. |
| **Responsive Regression** | Chrome DevTools (375px, 768px, 1280px) & 200% Zoom | No horizontal page overflow | Verified horizontal scroll wrapper (`.table-responsive`) keeps schedule table accessible on narrow screens without breaking page width. |
| **Accessibility Spot Check** | Keyboard Tab Audit & Contrast Check | Passes WCAG 2.1 AA | Switched `.event-card` from `overflow: hidden` to `overflow: clip` and upgraded `:focus-visible` to a dual-ring outline so focus rings never clip or fail 3:1 contrast. |
| **Performance & SEO** | Chrome Lighthouse | Clean static load; valid metadata | Zero render-blocking scripts, system font stack for zero external font latency, and valid JSON-LD event schema. |

### Browser Compatibility & Known Limitations
* **Tested Browsers:** Chrome, Firefox, and Safari/Edge (current desktop and mobile viewports).
* **Known Limitations:**
  * **Static Form Submission:** Per project scope (no JavaScript or server-side backend), the RSVP form uses native HTML5 validation (`required`, `type="email"`) and submits via `GET` to `#rsvp` rather than storing entries in a live database.
  * **Container Queries:** Supported across all modern evergreen browsers; older browsers fall back cleanly to the vertical single-column card layout.



