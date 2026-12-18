# Presbyterian Reformed Church of Corbin City: website

Website for the Presbyterian Reformed Church of Corbin City, New Jersey.

This folder is a complete, self-contained site. It is plain static HTML with no build step, and every link and image path is relative, so the folder works anywhere: in a subfolder of another site (as it does now, at `reformedri.com/PRCOFCC_TEST/`), at the root of its own repository, or opened straight from disk.

## What's here

| File | Page |
| --- | --- |
| `index.html` | Home |
| `about.html` | About: beliefs, worship, the denomination |
| `pastor.html` | Rev. Michael Ives |
| `sermons.html` | SermonAudio and Facebook livestreams |
| `visit.html` | Service times, directions, contact |
| `assets/` | Photos, favicon, and logo files (`assets/logo/`) |

Colours: Jersey blue `#1D4A85`, buff `#EBDBB4`, gold `#C9A866`. Fonts: Bitter (headings) and Public Sans (text), loaded from Google Fonts.

## Moving it to its own repository and URL

1. Create a new, empty GitHub repository (for example `prcofcc`).
2. Copy the **contents** of this folder (not the folder itself) into the root of the new repository, commit and push.
3. In Cloudflare: **Workers & Pages → Create → Pages → Connect to Git**, pick the new repository, and use these settings:
   - Framework preset: **None**
   - Build command: *(empty)*
   - Build output directory: `/`
4. Once it deploys, add the church's domain under the project's **Custom domains** tab.
5. Delete `PRCOFCC_TEST/` from the `reformedri` repository so the test copy goes away.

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
  <url><loc>https://example.org/pastor</loc></url>
  <url><loc>https://example.org/sermons</loc></url>
  <url><loc>https://example.org/visit</loc></url>
</urlset>
```

## Editing

Each page is a single HTML file with its styles inline, so text can be changed directly in the file. The header and footer are repeated on every page: a change to either (a new menu item, a new phone number) needs making in all five files.
