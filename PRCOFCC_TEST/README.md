# Presbyterian Reformed Church of Corbin City: website

Website for the Presbyterian Reformed Church of Corbin City, New Jersey.

This folder is a complete, self-contained site. It is plain static HTML with no build step, and every link and image path is relative, so the folder works anywhere: in a subfolder of another site (as it does now, at `reformedri.com/PRCOFCC_TEST/`), at the root of its own repository, or opened straight from disk.

## What's here

| File | Page |
| --- | --- |
| `index.html` | Home |
| `about.html` | About: beliefs, worship, the denomination |
| `leadership.html` | Pastor, elders and deacons |
| `sermons.html` | SermonAudio sermon player and Facebook livestreams |
| `school.html` | Westminster Christian Academy |
| `visit.html` | Service times, directions, contact |
| `assets/school/` | Campus photos for the School page |
| `assets/leadership/` | Photos of the office bearers for the Leadership page |
| `assets/` | Photos, favicon, home-screen icon, and the link-preview image (`share.png`) |
| `assets/logo/` | The logo in every version, as SVG and 2000 × 2000 PNG (transparent background) |

Colours: Jersey blue `#1D4A85`, buff `#EBDBB4`, gold `#C9A866`. Fonts: Bitter (headings) and Public Sans (text), loaded from Google Fonts.

## Logo files (`assets/logo/`)

- `badge`: the round badge with the church's name, Jersey blue with buff (the main logo).
- `badge-reverse`: the same badge in buff with blue, for dark backgrounds.
- `badge-black`: black and white, for one-colour printing.
- `seal`: the circular seal with the name around the ring.
- `mark`: the building and river without words, for small spaces and social media profile pictures.
- `mark-small`: the mark with heavier lines, for small sizes (icons under about 64 px).

The badge and seal use EB Garamond. The PNGs have the lettering drawn in, so they look right anywhere; the SVGs need that font installed to show the lettering correctly.

## Moving it to its own repository and URL

1. Create a new, empty GitHub repository (for example `prcofcc`).
2. Copy the **contents** of this folder (not the folder itself) into the root of the new repository, commit and push.
3. In Cloudflare: **Workers & Pages → Create → Pages → Connect to Git**, pick the new repository, and use these settings:
   - Framework preset: **None**
   - Build command: *(empty)*
   - Build output directory: `/`
4. Once it deploys, add the church's domain under the project's **Custom domains** tab.
5. Point the link previews at the new address. Every page has its full URL in its share tags (so that links pasted into texts and social media show the logo), currently `https://reformedri.com/PRCOFCC_TEST/`. Replace it, using the real domain:

   ```bash
   sed -i '' 's|https://reformedri.com/PRCOFCC_TEST/|https://example.org/|g' *.html
   ```
6. Delete `PRCOFCC_TEST/` from the `reformedri` repository so the test copy goes away.

## Making it public (when it moves to its real URL)

The pages are hidden from search engines while this is a test. To let search engines list the site, remove the robots tag from every page:

```bash
sed -i '' '/<meta name="robots" content="noindex, nofollow">/d' *.html
```

(On Linux, use `sed -i` without the `''`.)

Then add a `robots.txt` and `sitemap.xml` at the root of the new repository, replacing `example.org` with the real domain:

```
User-agent: *
Allow: /

Sitemap: https://example.org/sitemap.xml
```

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url><loc>https://example.org/</loc></url>
  <url><loc>https://example.org/about</loc></url>
  <url><loc>https://example.org/leadership</loc></url>
  <url><loc>https://example.org/sermons</loc></url>
  <url><loc>https://example.org/school</loc></url>
  <url><loc>https://example.org/visit</loc></url>
</urlset>
```

## Editing

Each page is a single HTML file with its styles inline, so text can be changed directly in the file. The header and footer are repeated on every page: a change to either (a new menu item, a new phone number) needs making in all six files.
