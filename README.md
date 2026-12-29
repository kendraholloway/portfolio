# Kendra Holloway portfolio

One-page portfolio site for Kendra Holloway (Premiere design), served by GitHub Pages at https://kendraholloway.github.io/portfolio/.

- `index.html`: the site
- `thanks.html`: page shown after the callback form is sent
- `assets/`: photos, book covers, logos and reel stills

## Callback form

The form sends each request to Kendra's inbox through FormSubmit. A small script at the bottom of `index.html` sends it in the background (FormSubmit's AJAX endpoint), shows "Sending to Kendra…" on the button, then opens `thanks.html` on this site. If sending fails, visitors see a message with Kendra's phone and email instead, never FormSubmit's own page.

With JavaScript turned off, the form falls back to a normal post. That uses the hidden `_next` field, which must be the full address of `thanks.html` (FormSubmit ignores relative paths). If the site's address changes, for example to a custom domain, update `_next` in `index.html`.

The form also sends `_captcha=false`, so visitors go straight to the thank-you page; the hidden `_honey` field still filters bots.

## Representation

The Representation card in the contact section is hidden in a comment in `index.html`. Uncomment it and fill in the agent or manager details when there are some.


## QR page

`qr/` is a hidden page for events: Kendra opens `/qr/` on her phone and people scan the code to reach the site. It is not linked from the site and is marked `noindex`. The code in `qr/kendra-qr.svg` holds the site's address, so if the address changes (for example a custom domain), the code must be regenerated with the new address and the link under it updated in `qr/index.html`.

## Search and sharing

- `index.html` has the page title, description, canonical address, sharing tags (Open Graph and Twitter) and structured data about Kendra. If the address changes, update every `kendraholloway.github.io/portfolio` in `index.html`, `sitemap.xml` and `robots.txt`.
- `assets/share.jpg` (1200 by 630) is the picture shown when the site is shared.
- `sitemap.xml` lists the home page only. `qr/`, `thanks.html` and `404.html` are kept out of search with `noindex`.
- `404.html` is shown for any address on the site that doesn't exist.

## Custom domain (kendraholloway.info)

The custom domain was taken off on Dec 29, 2026 because its DNS still pointed to Wix. To add it back, first set these records in the Wix account that manages kendraholloway.info (Domains > kendraholloway.info > Manage DNS Records):

- A records for @ (the main domain): 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153 (remove Wix's own A records)
- Optional AAAA records for @: 2606:50c0:8000::153, 2606:50c0:8001::153, 2606:50c0:8002::153, 2606:50c0:8003::153
- CNAME for www: kendraholloway.github.io

Once those show up (usually within an hour), enter kendraholloway.info under Settings > Pages > Custom domain, wait for the check to pass, then tick Enforce HTTPS. After that, update `_next`, the canonical and sharing addresses, `sitemap.xml`, `robots.txt` and the QR code to the new domain.

## Photos, union logos and reels (Dec 29, 2026)
- Main-page photos load straight away (no lazy loading). Some photos showed as empty boxes in Safari on a Mac; only the full-size lightbox copies still wait until opened. A small script retries any photo that fails once.
- Union logos sit on the dark page background in white, as SAG-AFTRA's and Equity's guidelines ask for dark backgrounds. `logo-sag-white.png` and `logo-equity-white.png` are stopgaps made from the old site's cutouts. Replace them with the official white files: Equity's are at actorsequity.org/news/logos (members in good standing may use the logo); SAG-AFTRA sends its logo on request (info@sagaftra.org). APA has no public download (member area).
- Reels play on this site in a pop-up player (`#rv-v01` to `#rv-v10`). The clips still stream from Kendra's Squarespace video storage (HLS). If that Squarespace site is closed, the clips stop playing: put the original video files in `assets/video/` and point each `<source>` at them (MP4, H.264).
