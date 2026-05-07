# Pylos — Editorial Fashion Template

A premium, single-page HTML template for a luxury fashion house. Built with vanilla HTML / CSS / JavaScript — no build step, no framework.

## Vibe

Quiet luxury · editorial · serif-led · cream + bronze palette · cinematic motion.

References: The Row, Aesop, Khaite, Jacquemus.

## Features

- **Loading curtain** with progress bar reveal
- **Light / dark theme** toggle (persisted in localStorage)
- **Custom cursor** with magnetic buttons on fine pointers
- **Floating image preview** that follows the cursor on product hover
- **Editorial bento grid** for products — mixed aspect ratios, staggered Y offsets
- **Parallax sections** for About + Lookbook (Unsplash photos)
- **Animated section markers** with Roman numerals + drawn rule
- **Mobile drawer menu** with body-scroll lock + ESC close
- **Responsive** down to 380px small phones, with landscape safety
- **Accessibility**: aria attributes, prefers-reduced-motion, semantic markup
- **SEO**: OG tags, canonical, theme-color, descriptive meta

## Stack

- HTML5
- CSS (custom properties, grid, container queries)
- Vanilla JS (no dependencies)
- Fonts: Fraunces (serif display), Inter Tight (body), JetBrains Mono (mono)

## Run

Just open `index.html` in a browser. No build needed.

```bash
# Quick local server (optional)
python -m http.server 8000
# or
npx serve
```

## Structure

Single-file template — all CSS and JS inline in `index.html`. To split:

- Move `<style>` to `style.css`, link via `<link rel="stylesheet">`
- Move `<script>` to `script.js`, load with `defer`

## Notes

- Photos hot-linked from Unsplash — replace with self-hosted assets for production
- Newsletter form stub — wire to Mailchimp/Klaviyo for production
- Cart count is hardcoded — needs backend integration (Shopify, Medusa, custom)

## License

For now: all rights reserved. Update before publishing as a template.
