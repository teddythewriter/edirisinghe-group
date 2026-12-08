# Edirisinghe Group

Website for Edirisinghe Group: Edirisinghe Rent a Car, Lahan Super and Lalani Printers.

A static site: `index.html`, `styles.css` and `img/`. No server and no build needed to run it. Open `index.html` in a browser.

## Editing
- Content is all in `index.html`.
- Styles are Tailwind. After changing classes in `index.html`, rebuild the CSS:
  `npx tailwindcss@3.4.17 -c tailwind.config.js -i tailwind.input.css -o styles.css --minify`
- Deploys: connect this repo to Cloudflare Pages (no build command, output directory `/`) and every push to `main` goes live.

## To do
- WhatsApp numbers for each business (the page uses phone calls for now)
- Name of a contact person per business
- Group story in the owner's words
- Replace `img/eg-monogram.png` with the original vector logo, and regenerate `img/favicon.png`, `img/apple-touch-icon.png` and `img/og-preview.png`

## Brand
Navy `#0B1C3F`, gold `#C5A059`, Cormorant Garamond and Montserrat. Accents: Rent a Car `#E03A3E`, Lahan Super `#228B22`, Lalani Printers `#4B0082`.
