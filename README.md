# Edirisinghe Group

Website for Edirisinghe Group: Edirisinghe Rent a Car, Lahan Super and Lalani Printers.

A static site. Everything that is published lives in `public/` (`index.html`, `styles.css`, `img/`, `_headers`). Nothing outside `public/` is served. Open `public/index.html` in a browser to view it.

## Editing
- Content is all in `public/index.html`.
- Styles are Tailwind. After changing classes in `index.html`, rebuild the CSS:
  `npx tailwindcss@3.4.17 -c tailwind.config.js -i tailwind.input.css -o public/styles.css --minify`
- Deploys: Cloudflare Workers Builds runs `npx wrangler deploy` on every push to `main`. `wrangler` is pinned in `package.json` because the unpinned latest release broke deploys on 2026-12-15; update the pin deliberately.

## To do
- WhatsApp numbers for each business (the page uses phone calls for now)
- Name of a contact person per business
- Group story in the owner's words
- Replace `img/eg-monogram.png` with the original vector logo, and regenerate `img/favicon.png`, `img/apple-touch-icon.png` and `img/og-preview.png`

## Brand
Navy `#0B1C3F`, gold `#C5A059`, Cormorant Garamond and Montserrat. Accents: Rent a Car `#E03A3E`, Lahan Super `#228B22`, Lalani Printers `#4B0082`.
