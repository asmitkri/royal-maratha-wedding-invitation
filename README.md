# Wedding invitation – Vercel deploy

Static site, no build step.

## Deploy
1. Install the CLI: `npm i -g vercel`
2. In this folder run `vercel` (first time), then `vercel --prod`.
   - Framework preset: **Other** · Build command: *(empty)* · Output directory: *(empty / root)*
   - Or push this folder to GitHub and import it at vercel.com/new.

## Edit details
Open `index.html`, find `// ---- Change the details here ----` in the script and edit names, dates, programme, venue, map query and the optional WhatsApp number for RSVP.

## Before sharing
- Replace `YOUR-DOMAIN.vercel.app` in the `og:image` meta tag with your real domain so the link preview shows the photo on WhatsApp.
- Replace files in `assets/` with the same file names to swap photos, videos or music.

## Files
- `index.html` – the page
- `assets/` – images, videos, music, `og.jpg` (social preview)
- `vercel.json` – clean URLs and caching
