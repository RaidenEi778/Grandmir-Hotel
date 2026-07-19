# Grandmir — Hotel Landing Page

> *A hotel built around light.*

A polished, single-page marketing site for **Grandmir**, a fictional five-star hotel positioned around the theme of the golden hour. Built with vanilla HTML, CSS, and JavaScript — no frameworks, no build step required.

![Made with HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![Made with CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![Made with JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)

---

## ✨ Features

- **Fully responsive** layout, from mobile to large desktop screens
- **Scroll-reveal animations** via `IntersectionObserver` (with `prefers-reduced-motion` support)
- **Dynamic header** that transitions style on scroll
- **Booking widget** with date/guest/suite selectors
- Sections for rooms & suites, daily "chapters" (morning/midday/evening/night), amenities, gallery, testimonials, and special offers
- Semantic, accessible markup with descriptive `alt`-ready structure
- Zero external JS dependencies — pure vanilla JS
- Google Fonts (`Playfair Display` + `Inter`) for an editorial, boutique-hotel feel

## 📁 Project Structure

```
grandmir/
├── index.html              # Main page markup
├── css/
│   └── styles.css          # All styles (design tokens, layout, components, responsiveness)
├── js/
│   └── main.js              # Header scroll state + scroll-reveal logic
├── assets/
│   ├── images/              # Place photography / OG cover image here
│   └── icons/
│       └── favicon.svg      # Brand favicon
├── robots.txt
├── sitemap.xml
├── package.json
├── .editorconfig
├── .gitignore
├── LICENSE
└── README.md
```

## 🚀 Getting Started

This is a static site — no build tools are required to view it.

### Option 1: Open directly
Simply open `index.html` in your browser.

### Option 2: Local dev server (recommended)
Using a local server avoids issues with relative paths and enables live-reload during development.

```bash
# Install dev dependencies
npm install

# Start a live-reloading dev server on http://localhost:5500
npm start
```

Alternatively, with no install step at all:

```bash
npx serve .
```

## 🎨 Design Tokens

All core design values are defined as CSS custom properties in `css/styles.css`:

| Token | Value | Usage |
|---|---|---|
| `--ink` | `#0F172A` | Primary text / dark backgrounds |
| `--charcoal` | `#111827` | Secondary dark background |
| `--gold` | `#D4AF37` | Accent, CTAs, highlights |
| `--champagne` | `#E8D9A8` | Secondary accent, emphasis text |
| `--warm-white` | `#FAFAF8` | Page background |
| `--mist` | `#E5E7EB` | Borders, dividers |
| `--serif` | `Playfair Display` | Headings |
| `--sans` | `Inter` | Body copy |

Adjust these tokens to re-theme the entire site consistently.

## 🖼️ Imagery

The current build uses inline SVG placeholders (gradient rectangles with a soft gold glow) in place of real photography, so the layout renders correctly with zero external image dependencies. To finish the site for production:

1. Drop real photography into `assets/images/`
2. Replace the `<svg class="tex">...</svg>` placeholder blocks in `index.html` with `<img>` tags pointing at your assets
3. Add a real Open Graph cover image at `assets/images/og-cover.jpg` (1200×630px recommended)

## ♿ Accessibility Notes

- Respects `prefers-reduced-motion` to disable scroll/entrance animations for users who request it
- Color contrast follows AA guidance for primary text against backgrounds
- Interactive elements (nav links, buttons, form fields) are keyboard-focusable by default via native HTML elements

Still recommended before shipping to production:
- Add descriptive `alt` text once real images replace the SVG placeholders
- Add a skip-to-content link for keyboard users
- Wire up the booking form and newsletter input to real form handling/validation

## 🧩 Browser Support

Modern evergreen browsers (Chrome, Firefox, Safari, Edge). Uses `backdrop-filter`, CSS `clamp()`, `aspect-ratio`, and `IntersectionObserver` — all widely supported, but verify on your target browser matrix if you need to support older versions.

## 📄 License

Licensed under the [MIT License](LICENSE). Content, copywriting, and the "Grandmir" name are placeholder/fictional and included for demonstration purposes.

## 🙌 Credits

- Fonts: [Playfair Display](https://fonts.google.com/specimen/Playfair+Display) & [Inter](https://fonts.google.com/specimen/Inter) via Google Fonts
