# ExpressVPN Clone

A front-end recreation of the ExpressVPN marketing homepage, built with **pure HTML and CSS** — no JavaScript, no frameworks, no build step.

I built this to deepen my understanding of layout, responsive design, and CSS architecture by rebuilding a real, non-trivial production page from scratch.

> **Disclaimer** — This is an unofficial, non-commercial learning project. It is not affiliated with, endorsed by, or connected to ExpressVPN in any way. All brand names, logos, copy, and imagery belong to their respective owners and are used here solely for educational practice. Nothing here is a working VPN or collects any data.

---

## Live demo

<!-- Replace with your Vercel URL -->
**https://your-deployment.vercel.app**

---

## What it covers

A single long-form landing page with 20+ distinct sections:

| | |
|---|---|
| Hero | Headline, CTA, full-bleed background |
| Guarantee | Two-column text + image |
| What is a VPN? | Responsive 16:9 YouTube embed |
| Why ExpressVPN? | 9-card feature grid |
| Server locations | 12-flag wall over a banner background |
| Reviews | Three testimonial cards with pinned attribution rows |
| Press logos | Inline SVG row |
| Benefits | Three alternating image/text sections |
| When to use a VPN | 6-card grid |
| How it works | Side-by-side comparison diagrams |
| Key concepts & VPN types | Long-form copy and 3-card grid |
| FAQ | 9 expandable-style cards |
| Support | Two-column CTA block |
| Footer | 8-column link grid, socials, legal row |

---

## Tech

- **HTML5** — semantic sectioning, no JS
- **CSS3** — Flexbox, `clamp()`, custom media queries
- **No dependencies** — nothing to install, nothing to compile

The only interactive element, the mobile navigation menu, is done with the
**CSS-only checkbox pattern** (a hidden `<input type="checkbox">` plus `:checked ~` sibling selectors), keeping the project genuinely JavaScript-free.

---

## Project structure

```
ExpressVPN-Clone/
└── Test_ExpressVPN/
    └── ExpressVpn/
        ├── index.html          # the entire page (~1,500 lines)
        ├── css/
        │   ├── reset.css       # box-sizing, media defaults, text wrapping
        │   ├── style.css       # global margin/padding reset
        │   └── *-section.css   # one stylesheet per page section (22 files)
        └── Images/             # 48 local assets (.png, .avif, .jpg, .svg)
            ├── Flag-img/
            └── vpn-useful-img/
```

### CSS architecture

Rather than one monolithic stylesheet, **each page section owns its own CSS file**, named to match its section class:

```
.hero-section          → css/hero-section.css
.faq-section           → css/faq-section.css
.customer-assurance-…  → css/customer-assurance-section.css
```

Stylesheets are linked in `<head>` in cascade order: `reset.css` and `style.css` first, then each section file. The tradeoff is deliberate — more HTTP requests in exchange for the ability to find and change any section's styling without scrolling through a thousand-line file. For a static learning project with no bundler, that's a trade worth making.

---

## Responsive design

The page is fluid from **280px to 2560px** with no horizontal scrolling at any width.

### Approach

**Fluid over fixed.** Typography and spacing scale with the viewport using `clamp()` rather than stepping between breakpoints:

```css
.hero-section h1 {
  font-size: clamp(2.25rem, 8vw, 90px);
}

.guarantee-section div h3 {
  padding-left: clamp(0px, 5vw, 80px);
}
```

**Wrap, don't break.** Two-column sections use `flex-wrap` with a flex basis on the text column, so columns reflow into a stack on their own rather than being squeezed:

```css
.change-location-section > div {
  flex: 1 1 300px;   /* shrink to 300px, then let the image drop below */
  max-width: 600px;
}
```

**Images scale by default.** `reset.css` sets `max-width: 100%` and `height: auto` on all media, so images with `width`/`height` attributes keep their aspect ratio when scaled down.

### Breakpoints

| Width | Behaviour |
|---|---|
| `≤ 1149px` | Navigation collapses to a hamburger menu; the top bar un-fixes and scrolls with the page |
| `≥ 1150px` | Full horizontal navigation on one line; top bar fixed and transparent over the hero |
| `≤ 900px` | Side-by-side sections drop their desktop side margins and centre their columns |

The navigation breakpoint sits at 1149px rather than a conventional 768px or 1024px because that's where the layout actually breaks: the logo, seven nav links, and the CTA button need roughly 1150px to fit on a single line.

Everything between these breakpoints is handled by `clamp()` and `flex-wrap` rather than by additional media queries, so the layout adapts continuously instead of jumping at fixed sizes.

---

## Running locally

No build step — just serve the folder.

**VS Code Live Server**

Open `Test_ExpressVPN/ExpressVpn/index.html` and click *Go Live*.

**Python**

```bash
cd Test_ExpressVPN/ExpressVpn
python -m http.server 8000
# http://localhost:8000
```

**Node**

```bash
npx serve Test_ExpressVPN/ExpressVpn
```

Opening `index.html` directly as a `file://` URL mostly works, but a local server is recommended so the YouTube embed and relative paths behave as they do in production.

---

## Deploying

The page lives in a nested folder, so a host pointed at the repository root will not find `index.html`.

**On Vercel**, set the project's **Root Directory** to:

```
Test_ExpressVPN/ExpressVpn
```

Leave the framework preset as *Other* and both the build command and install command empty — it is a static site. The same applies to Netlify (*publish directory*) and GitHub Pages (which needs the files at the repository root or in `/docs`).

---

## Known limitations

- **Two hotlinked assets.** The header logo and the language globe icon load from `expressvpn.com` rather than the local `Images/` folder, so they will not render if that host is unreachable.
- **Links are placeholders.** Footer and navigation links mostly point to `/` or `""`; the external ones go to the real ExpressVPN site.
- **No JavaScript features.** The FAQ cards are always expanded rather than being a true accordion, and the language selector is non-functional.
- **Content is static.** Prices, server counts, and review text are hardcoded snapshots.

---

## What I learned

- Building a layout fluid-first with `clamp()` instead of reaching for a media query at every size change
- Why `flex-wrap` plus a sensible flex basis beats fixed widths for two-column sections
- That a single missing `flex-wrap` can force horizontal scrolling across an entire page
- Replacing brittle negative-margin positioning with `margin-top: auto` inside a flex column
- Choosing breakpoints by measuring where a layout actually breaks, rather than copying standard device widths
- Implementing an accessible, keyboard-focusable navigation toggle without JavaScript

---

## License

Published for educational reference. The code is free to learn from; the ExpressVPN brand assets and copy it reproduces are not mine to license.
