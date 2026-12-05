# Omar Elhoushi — Personal site

Static one-page personal brand site. Plain HTML, CSS and JS, no build step.

- `index.html` — content and meta tags
- `styles.css` — monochrome styling (same design tokens as the Project THP website)
- `script.js` — scroll-reveal animations
- `styles.min.css`, `script.min.js` — minified copies the page loads. After editing the sources, regenerate them:
  `npx csso-cli styles.css -o styles.min.css && npx terser script.js -c -m -o script.min.js`, then bump `?v=` in `index.html`.
- `assets/omar-*.avif|webp|jpg` — sized profile photo variants; `assets/omar.jpg` is the og:image.

Hosted with GitHub Pages from `main` / root.

Instagram: [@omarelhoushi](https://www.instagram.com/omarelhoushi/)
