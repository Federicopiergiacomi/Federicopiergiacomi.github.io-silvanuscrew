---
title: "Silvanuscrew"
subtitle: "B2B platform of trained, regularly employed crews for heroic viticulture"
author: "Federico Piergiacomi"
date: "Web Communication – project presentation"
lang: en
---

## The concept: from fixed to variable cost

- **For whom:** micro wine businesses of 1–5 ha, no stable staff, small budget
- **Idea:** "hero" crews work for you only when needed, and you pay only those hours
- **Included:** training, safety, PPE and replacements

::: notes
Alternatives considered: the Exoviti product (Tecnovict) and sites about harvesting robots (discarded: many well-made sites already exist, e.g. the Bacchus project). The most interesting candidate was the crew platform.
Variable cost: you don't hire them for the whole year. This avoids off-season payroll, recruiting, training and contract paperwork (About us text).
:::

## The B2B need and the gangmastering issue

- **Manual work:** about 600 h/ha per year on steep hills vs about 150 on flat land
- **Seasonal peaks:** pruning, tying, suckering, hand harvest
- **Safety:** hillside training, full equipment and insurance
- **No *caporalato*:** crews are regularly employed, with contracts and protections

::: notes
The 600 vs 150 hours/ha figure is in the second card of the home page (e.g. Valdobbiadene). Gangmastering is an explicit warning in the project notes: that is why the site states clearly that crews are regularly employed (About us and Travel blogs).
:::

## Colour palette: the 60-30-10 scheme

| Share | Colour | Role |
|:--|:--|:--|
| **60%** | <span style="background:#EEF1EC;border:1px solid #18201C">&nbsp;&nbsp;&nbsp;&nbsp;</span> `#EEF1EC` | Light stone: base |
| **30%** | <span style="background:#1F4E3D;border:1px solid #18201C">&nbsp;&nbsp;&nbsp;&nbsp;</span> `#1F4E3D` | Forest green: identity |
| **10%** | <span style="background:#C85A17;border:1px solid #18201C">&nbsp;&nbsp;&nbsp;&nbsp;</span> `#C85A17` | Copper/amber: actions |
| Text | <span style="background:#18201C;border:1px solid #18201C">&nbsp;&nbsp;&nbsp;&nbsp;</span> `#18201C` | Sil-ink: dark text |

::: notes
Primary 60%: recalls stone and terraces in a light, clean way; gives content room to breathe and makes text easy to read.
Secondary 30%: balances the light base and recalls the natural environment and the slopes in a sober, reliable way; suited to hero, headers and key blocks.
Accent 10%: guides the eye to CTAs and points of interest; used in targeted portions it keeps the visual hierarchy clear.
:::

## Why this palette 

- **Operational B2B:** it must convey order, concreteness and reliability
- No classic winery imagery; 3-colour scheme from class (*54-design-landing*)
- Forest-green hero (`--sil-secondary`), light text, copper CTA

::: notes
An overly decorative or "classic wine bar" look would distract from the operational value of the service.
:::

## CSS architecture: a hand-written external stylesheet

- One `mystyle.css` for every page: consistency, navbar and footer edited in one place
- **Cultural digital twin:** the site as the project's digital identity
- **CSS Zen Garden:** the stylesheet gives the character, the structure stays separate
- Identity changes **without rewriting the HTML**

::: notes
How to justify it orally: (a) content and presentation kept separate; (b) the 3-colour scheme applied consistently; (c) Flexbox without overloading the code; (d) full mastery of every line of CSS, verified with the W3C validator on the published page. The viewport meta tag ensures correct adaptation to different screens.
:::

## CSS tools from the course

- **`rem`:** relative to the `<html>` font-size (16px → `2rem` = 32px)
- **`ch`:** `max-width: 65ch` on the articles intro
- **`clamp()`:** fluid title in the About us hero
- **Flexbox** and **`@media` at `768px`**
- **W3C validation** on the published page

::: notes
rem: proportioned type scale that respects the user's accessibility settings; 3.2rem ≈ 51.2px.
65ch: about 65 characters per line makes reading comfortable; it is a relative unit, so it adapts if the font size changes. The About us hero paragraph uses 60ch.
[CSS detail not present in the attachments: the exact clamp() values are in mystyle.css]
:::

## Navbar: three zones

- Logo · links · "Contact us" button
- `display: flex; justify-content: space-between; align-items: center; gap: 1.5rem`
- Translucent band `rgba(238, 241, 236, 0.88)` + thin border
- `.active` marks the current page; CTA hidden below `768px`

![Navbar screenshot](imgs/topbar.png){width=100%}&nbsp;

::: notes
`gap: 1.5rem` = 24px. The border is `rgba(31, 78, 61, 0.12)`. The transparency reuses the primary `#EEF1EC`, so the bar doesn't stand out as a hard block. The logo has `height: 36px; width: auto`. The links use `list-style: none` and `flex-wrap: wrap`; accent `#C85A17` on `:hover` and `:focus-visible`. The current page also has `aria-current="page"`.
:::

## Footer: structure

- `.footer-left` (links, contacts, bottom row) + `.footer-right` (form)
- **`.footer-bottom-row`:** logo and social side by side, `display: flex; gap: 24px; align-items: center`
- Same footer on all four pages; `id="contact"` is the CTA target

![Footer screenshot](imgs/footer.png){height=260px}&nbsp;

::: notes
Steps: 1) bottom row with logo and social in the same div; 2) flex with gap; 3) vertical centring; 4) old margins reset on `.footer-social` and `.footer-logo` so they don't add up.
[CSS detail not present in the attachments: exact rules of .footer-container]
:::

## Footer: the form

- Form `infoForm`: name, surname, email, message, all `required`
- `preventDefault()`, fields read with `.trim()`, `alert` if one is empty
- Otherwise: thank-you in `#form-feedback`, then `form.reset()`
- No server: handled in the browser's memory

::: notes
The alert and the confirmation message are in Italian. Possible evolution: PHP to collect emails (note "94-php" in myproject.pdf), which would make the form the main CTA and objective of the page.
:::

## Home: the hero

- Vineyard photo + semi-transparent `linear-gradient` overlay → readable light text in any light
- `display: flex; align-items: center` centres the text; CTA in `#C85A17`

![Topbar and hero screenshot](imgs/topbar_hero.png){height=300px}&nbsp;

::: notes
Hero H1: "Trained crews for steep vineyards." Title, subtitle and button use the agreed palette: `#EEF1EC` for light text and `#C85A17` for the action accent.
:::

## Home: articles and *Our Goal*

- Three `<article>` cards in `.articles-flex` (`flex: 1 1 300px`, `gap: 1.75rem`)
- `object-fit: cover` on images; `margin-top: auto` keeps links at the bottom
- *Our Goal* (`#objective`): two 50/50 columns with `flex: 1`, pill button

![Home articles screenshot](imgs/home_articles.png){height=280px}&nbsp;

::: notes
Articles: `<section aria-labelledby>`; cards on CERVIM criteria, manual hours vs flat land, territories and seasonal work. `.articles-flex` uses `flex-wrap: wrap`; `.article-body` is a flex column, so `margin-top: auto` pushes the link down even if a description has an extra line.
Our Goal: `.objective-container` with `display: flex; align-items: center; gap: 60px`; `.btn-objective` is an `<a>` set to `inline-block` with `border-radius: 50px`; below `768px` it switches to `flex-direction: column`. Keywords in bold: human support, operational flexibility, reliability.
:::

## About Us: hero and team photo

- Compact forest-green hero (`--sil-secondary`), `clamp()` on the title
- `.about-container`: `max-width: 1040px; margin: 0 auto`
- `.crew-photo-frame`: `object-fit: cover` fills the frame, `object-position: top` avoids cropping the top

![About us screenshot](imgs/about_us.png){height=280px}&nbsp;

::: notes
`<h1>` "Our heroic team" + subtitle on the target (micro-wineries on slopes > 30%). The photo is inside a `<figure>` with `<figcaption>`; the image has `display: block; width: 100%; max-height: 460px`.
[CSS detail not present in the attachments: clamp() values in the hero]
:::

## About Us: introduction and two columns

- `.crew-intro` centred: training, safety equipment and insurance, badge, regular employment
- `.crew-columns`: two Flexbox columns, stacked below `768px`
- **Offer:** seasonal peaks, pay-per-use tools, hours report
- **Added value:** pay only the hours you need → variable cost

::: notes
`.crew-intro`: `text-align: center; max-width: 860px`. `.crew-columns`: `display: flex; gap: 2.5rem`, `.crew-column { flex: 1 }`. For the oral: photo with caption, centred introduction and two Flexbox columns that stack on narrow screens.
:::

## Happy Consumers: structure

- Hero like About Us (`.about-hero`)
- Summary bar: 4.8, stars, "98% satisfied estates" (labelled *Illustrative summary*)
- Three `<article class="review-card">` side by side with Flexbox

![Happy consumers screenshot](imgs/happy_consumers.png){height=280px}&nbsp;

::: notes
Each card has stars and date, a quote, and the author with initials and role. The cards sit in `.reviews-flex` inside `.reviews-box`.
:::

## Happy Consumers: HTML entities

- **`<span>`:** neutral inline container, no line break; a hook to style a small piece of text
- Uses: a single star, the grey last star (`.star-muted`), the date, the role
- **Entities:** `&#9733;` → ★ · `&ldquo;` → “ · `&middot;` → ·
- No external libraries: portability and safe W3C validation

::: notes
`<span>` has no meaning of its own; the semantic tags on the page are `<section>` and `<article>`. With `<meta charset="utf-8">` you could paste ★ directly, but the entity avoids display or validation problems on other computers.
:::

## Travel Blogs: structure

- Featured post in two Flexbox columns; "Read field note" → `toggleNote()` (`hidden` attribute)
- *Seasonal Field Journal*: 4 `.journal-card` cards in a 2×2 grid
- Five filters: All, Winter, Spring, Summer, Autumn

![Seasonal filters screenshot](imgs/seasonal_filters.png){height=240px}&nbsp;

::: notes
toggleNote: `document.getElementById(noteId)` gets the hidden paragraph, checks whether `note.hidden` is true or false and flips it, updating the button text with `btn.textContent` between "Read field note" and "Show less".
[CSS detail not present in the attachments: rules of .featured-post and .journal-flex]
:::

## Travel Blogs: the javascript filter

```javascript
function filterSeason(season, clickedBtn) {
  const cards = document.querySelectorAll(".journal-card");
  const buttons = document.querySelectorAll(".filter-btn");
  buttons.forEach(function (btn) { btn.classList.remove("active"); });
  clickedBtn.classList.add("active");
  cards.forEach(function (card) {
    if (season === "all" || card.dataset.season === season) {
      card.style.display = "flex";
    } else {
      card.style.display = "none";
    }
  });
}
```

- Each card has `data-season`; each button calls `filterSeason('spring', this)`
- `display: flex` (not `block`) because `.journal-card` uses Flexbox

::: notes
In three sentences: each article has a data-season attribute in the HTML. On click, filterSeason uses querySelectorAll to get buttons and cards, moves the .active class with classList and, with a forEach loop and an if/else, shows with style.display = 'flex' only the cards of the chosen season (or all with 'all'), hiding the others with 'none'.
The page reloads nothing: the 4 cards are already in the HTML.
:::

## Cookies: why remember the visitor

- HTTP/HTTPS is **stateless**
- A cookie is a name-value pair in the browser: `username`, **365 days**
- Next visit → welcome-back greeting
- The footer form saves nothing for later visits; the cookie recognises even who never fills it in

::: notes
The cookie is present only in `index.html`. The greeting appears in `#cookie-greeting`.
:::

## Cookies: the functions

- **`setCookie(cname, cvalue, exdays)`:** expiry in ms, `path=/`
- **`checkCookie()`:** cookie found → welcome back; otherwise `prompt()` → `setCookie("username", user, 365)`
- The console shows the available cookies

![Console showing the cookies](imgs/cookie_console.png){height=220px}&nbsp;

::: notes
Expiry = today + `exdays * 24 * 60 * 60 * 1000` ms. If the visitor cancels the prompt or leaves it empty, the site is not blocked. The console line is `console.log("Now, the available cookies are:", document.cookie)`; `checkCookie();` is called at the end of the script.
:::

## Cookies: `getCookie(cname)`

- `document.cookie` is **one string**, cookies separated by `;`
- `.split(";")` → array; `.trim()` removes spaces
- `indexOf(name) === 0` finds the cookie, `substring(...)` extracts the value
- Not found → `return ""`

::: notes
Example string: `"username=Marco; tema=verde"`. `name = cname + "="`, and `decodeURIComponent(...)` decodes special characters.
In two sentences: document.cookie returns all cookies in a single string separated by semicolons. getCookie splits the string with .split(";"), loops over the elements, looks for the one starting with cname + "=" and extracts its value; if it doesn't find it, it returns an empty string.
:::