# Sridurga Travels, Bargi: website

One static page. No build step.

## Preview

    python3 -m http.server 8000

Then open http://localhost:8000.

## Before going live

Find everything still to be filled in:

    grep -rnE "TODO|YOUR BRAND|YOURDOMAIN|XXXXX" --exclude=README.md --exclude-dir=.git .

- Brand name (include "Kumta" in the name or tagline)
- Phone number, in both `tel:` and `wa.me` links and in the JSON-LD
- Domain, in `index.html`, `robots.txt` and `sitemap.xml`
- Routes, distances and fares
- Car photos
- Reviews: real ones only

## Photos

Put camera originals in `originals/` (not committed). Install the converter with `brew install webp`, then:

    mkdir -p images
    cwebp -q 75 -resize 1200 0 -metadata none originals/front.jpg -o images/ertiga-front.webp

`-metadata none` strips location data. Set each `width` and `height` in `index.html` to match the output, and check the photo is the right way up.

## Deploy

Connect this repo to Cloudflare Pages or Netlify. Leave the build command empty and set the output directory to the repo root.
