---
title: "Silvanuscrew"
subtitle: "Trained crews for steep vineyards — Web Architecture, CSS & Interactivity"
author: "Federico Piergiacomi"
---

# Silvanuscrew
### Trained Crews for Heroic Viticulture

* **Project:** B2B platform providing trained, legally employed crews for vineyards on slopes **> 30%**
* **Target Audience:** Small family wineries (**1–5 hectares**) lacking year-round saturated staff
* **Main Goal:** Generate B2B leads through strategic CTAs and a dedicated contact form (`#contact`)

---

## Visual Choices: Color Palette

Defined via CSS custom properties (`:root`) in `mystyle.css` to convey B2B reliability, avoiding classic wine-shop clichés:

* **60% Primary (`--sil-primary: #EEF1EC` — Light Stone):** Dominant background echoing stone terraces; ensures visual breathing room and high readability
* **30% Secondary (`--sil-secondary: #1F4E3D` — Deep Forest Green):** Represents mountain slopes; used for headings, subpage heroes, badges, and footer headings (`h3`)
* **10% Accent (`--sil-accent: #C85A17` — Operational Copper):** Directs visual hierarchy to CTAs (`.hero-cta`), article links, `.active` nav state, review stars, and `.site-footer` background
* **Ink (`--sil-ink: #18201C`):** High-contrast dark text; `.cookie-banner:empty` hides the top bar when unused
![topbar and hero image with contents](presentation/topbar_hero.jpg){width=60%}

---

## CSS Architecture & Course Principles

* **Single External Stylesheet (`mystyle.css`):** Links all four HTML pages to ensure cross-site consistency (*Cultural Digital Twin*) while separating structure from presentation (*CSS Zen Garden*)
* **Fluid & Accessible Typography:**
  * `rem` units (`1rem = 16px` root) scale proportionally with user browser accessibility settings
  * `clamp()` on `h1` and `h2` enables smooth fluid scaling across viewports
  * `max-width` (`65ch` / `70ch`) caps line length for comfortable reading
* **Responsive Layout & Quality:** Built with Flexbox, a `@media (max-width: 768px)` breakpoint, and validated via **W3C**

---

## Cross-Page Components: Navbar (`.site-topbar`)

Identical across all pages with `position: sticky; top: 0; z-index: 30`:

* **3-Zone Flexbox Layout (`display: flex; justify-content: space-between; align-items: center`):**
  1. **Left (`.site-logo`):** Clickable logo linking to `index.html` (`height: 36px; width: auto`)
  2. **Center (`.site-nav ul`):** `display: flex; gap: 1.5rem; list-style: none`; current page highlighted with `.active` and `aria-current="page"` in `#C85A17`
![site topbar](presentation/topbar.png){width=60%}
  3. **Right (`.nav-cta`):** *Contact us* button (`#contact`) in `#1F4E3D`
* **Mobile (`<= 768px`):** Reduced padding/gaps (`1rem` / `1.1rem`) and `.nav-cta` hidden (`display: none`) to avoid crowding

---

## Cross-Page Components: Footer (`.site-footer`)

Full-width `--sil-accent` (`#C85A17`) container split into two Flexbox columns (`.footer-container`, stacked below `768px`):
![Footer](presentation/footer.png){width=60%}

* **Left Column (`.footer-left`):**
  * *Company* links (`about-us.html`, `happy-consumers.html`, `travel-blogs.html`) and *Contacts* (Valdobbiadene)
  * `.footer-bottom-row` (`display: flex; align-items: flex-end; gap: 75px; margin-top: 48px`) aligns `.footer-logo` and `.footer-social` (`IG`, `FB`, `IN`, `YT`)
* **Right Column (`.footer-right`):** *Request information* form handled by `handleFormSubmit(event)` (`event.preventDefault()`, `.trim()` validation, live confirmation in `#form-feedback`, and `form.reset()`)

---

## Home (`index.html` — Part 1): Hero & Articles

* **Hero Section (`<header class="hero-silvanus">`):**
  * `min-height: 75vh; display: flex; align-items: center` vertically centers the hero copy
  * Semi-transparent `linear-gradient(rgba(24, 32, 28, 0.58), ...)` over `img/hero-image.jpg` guarantees contrast for light `#EEF1EC` text
* **Articles Section (`.articles-section`):**
![articles](presentation/home_articles.png)
  * Semantic `<section>` (`aria-labelledby="articles-heading"`) with 3 `<article class="article-card">` blocks (CERVIM criteria, ~600 vs. ~150 manual hours, mountain territories)
  * `.articles-flex` (`display: flex; flex-wrap: wrap; gap: 1.75rem`), cards sized with `flex: 1 1 300px`, uniform images (`height: 200px; object-fit: cover`), and bottom-aligned links via `margin-top: auto`

---

## Home (`index.html` — Part 2): Our Goal

* **Semantic Anchor Section (`<section id="objective" class="objective-section">`):**
  * Directly reachable via `#objective` anchor links on a `#e6e4df` background
  * `.objective-container`: `display: flex; align-items: center; gap: 60px`
* **50/50 Balance & Responsive Behavior:**
  * Both `.objective-image` and `.objective-content` use `flex: 1` for an exact **50% / 50%** split, vertically centered
  * Highlights *human support* and operational flexibility, paired with a pill-shaped CTA button `.btn-objective` (`border-radius: 50px`)
  * Below **768px**: `flex-direction: column` stacks image and text

---

## About Us (`about-us.html` — Part 1): Hero & Crew Photo

* **Compact Page Hero (`.about-hero`):**
  * Deep forest green (`--sil-secondary`) background with fluid `<h1>` (`clamp(2.1rem, 4.5vw, 3.3rem)`) and B2B subtitle (`max-width: 70ch`) inside `.about-container` (`max-width: 1040px`)
* **Group Photo Frame (`<figure class="crew-photo-frame">`):**
  * Wraps `img/crew-group.jpg` with a semantic `<figcaption>`
  * Uses `width: 100%; max-height: 460px; object-fit: cover; object-position: top` to fill the frame without cropping workers' heads at the top

---

## About Us (`about-us.html` — Part 2): Value Proposition

* **Centered Intro (`.crew-intro`):**
  * `max-width: 860px; margin: 0 auto 2.5rem; text-align: center`
  * Details slope-specific training, PPE/safety gear, insurance, crew badges, and regular employment
* **Two-Column Flexbox Breakdown (`.crew-columns`):**
  * `display: flex; gap: 2.5rem` with two equal `.crew-column` blocks (`flex: 1`), stacked below `768px`:
    1. *What our crews offer:* pruning, tying, suckering, hand harvest, pay-per-use slope tools, and transparent hour reports
    2. *Added value for your winery:* variable hourly cost for 1–5 ha estates without off-season payroll or paperwork

---

## Happy Consumers (`happy-consumers.html` — Part 1): Layout & `<span>`

* **B2B Reviews Container (`.reviews-box`):** White rounded card featuring an aggregate rating bar (`4.8`, `98% satisfied estates`) and 3 `<article class="review-card">` items in `.reviews-flex` (`display: flex; flex-wrap: wrap; gap: 1.5rem`)
* **Semantic Inline Styling with `<span>`:**
  * Used to target granular inline text without breaking flow: `.reviews-score`, `.review-date`, client roles inside `.review-author`, and `.star-muted` for the dimmed 5th star in 4/5 reviews
  * Author avatars built purely in CSS via `.author-initials` (`border-radius: 50%`)

---

## Happy Consumers (`happy-consumers.html` — Part 2): HTML Entities

* **Why HTML Entities Instead of External Icon Libraries:**
  * `&#9733;` renders solid stars (`★`), styled with `.star-muted` when inactive
  * `&ldquo;` and `&middot;` render typographic quotation marks and middle-dot separators (`·`)
* **Technical Benefits:**
  * Zero external icon fonts or extra image requests
  * Consistent cross-platform rendering and clean **W3C HTML validation**

---

## Travel Blogs (`travel-blogs.html` — Part 1): Editorial & Filters

* **Featured Horizontal Post (`.featured-post`):** Two-column Flexbox layout (`display: flex; flex-wrap: wrap`) pairing `.featured-media` (`img/sunset-vineyard.jpg`) and `.featured-body`
* **Interactive Seasonal Filter Bar (`.season-filters`):**
  * Five `.filter-btn` buttons (`All`, `Winter`, `Spring`, `Summer`, `Autumn`) wired via `onclick="filterSeason('...', this)"`
  * 2×2 Flexbox grid `.journal-flex` (`display: flex; flex-wrap: wrap; gap: 1.75rem`) containing 4 `.journal-card` articles tagged with `data-season`

---

## Travel Blogs (`travel-blogs.html` — Part 2): JavaScript Logic

* **`filterSeason(season, clickedBtn)`:**
  * Queries all `.journal-card` and `.filter-btn` elements via `document.querySelectorAll`
  * Resets active states using `forEach` + `classList.remove("active")` and highlights `clickedBtn` with `classList.add("active")`
  * Checks `season === "all" || card.dataset.season === season`: sets `card.style.display = "flex"` (preserving Flexbox card layout) or `"none"`
* **`toggleNote(noteId, btn)`:** Toggles the `hidden` attribute on expandable field notes (`#note-featured`, `#note-1`–`#note-4`) and switches button text between `"Read field note"` and `"Show less"`

---

## HTTP State Management with Cookies (`index.html`)

* **Why Cookies Alongside the Footer Form?**
  * HTTP/HTTPS is **stateless**: the footer form handles one-off inquiries (and resets via JS), whereas cookies persist visitor identity across page reloads and sessions
* **Core Functions:**
  * `checkCookie()`: runs on load, reads `getCookie("username")`; greets returning users in `#cookie-greeting` or prompts new visitors and stores their name for **365 days** via `setCookie()`
  * `getCookie(cname)`: decodes `document.cookie`, splits pairs with `.split(";")`, strips whitespace with `.trim()`, matches `cname + "="` via `.indexOf()`, and extracts the value with `.substring()`
```[cite: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 21, 27, 28, 29, 30, 34, 35, 36, 37, 38]