# Klaire Packs website

Static site. No build step — open `index.html` or serve the folder.

## Pages

| File | Page |
| --- | --- |
| index.html | Home |
| packs.html | The packs |
| for-centres.html | For centres |
| screening-rules.html | Screening rules |
| order.html | Order packs (centres) |
| impact.html | Impact |
| supporters.html | Supporters |
| donate.html | Donate |
| sponsor.html | Sponsor a pack |
| transparency.html | Transparency |
| thank-you.html | Thank you |
| run.html | Run for Klaire — Sydney Marathon 2027 campaign (klairepacks.org/run) |

Every page is plain, self-contained HTML — no runtime, no build step. Edit any file directly and refresh. All pages are mobile responsive (hamburger nav, stacked layout, collapsed embeds) via the shared `mobile.css`.

## Other files

- `mobile.css` — responsive rules shared by every page. Must sit next to the HTML files.
- `img/` — pack photography and favicon.

## Deploying to GitHub Pages

Push these files to the repository root (or a `docs/` folder) and enable Pages on that branch. `index.html` is served at the site root.

## Third-party embeds

- Donation and sponsorship forms are Zeffy embeds; they load from zeffy.com and need a live domain to render.
- The Transparency page embeds a Google Sheet, which must be shared as "Anyone with the link — Viewer".

## Security housekeeping

- **What gets published.** `_config.yml` lists files that stay in this repo but are not published on klairepacks.org (this README, `github.md`, `uploads/`, `*.dc.html`, the folder READMEs). Add anything internal to that list.
- **Security policy (CSP).** Pages without a Zeffy form carry a `Content-Security-Policy` meta tag near the top of `<head>`. It lists the only outside sites the page may load from: Google Fonts and, for the Transparency sheet, docs.google.com. If you add a new embed (video, map, analytics, another form) and it doesn't show up, add its site to that tag. The Zeffy pages (Donate, Sponsor, Order, Run) deliberately have no CSP, because Zeffy's embed loads resources we can't pin down.
- **Photos.** Phone photos carry GPS location in their metadata. Strip it before adding a photo here, for example by exporting with location turned off, or with `exiftool -all= -tagsfromfile @ -icc_profile photo.jpg`.
- **Private pages.** `order.html` and `thank-you.html` are marked `noindex`. This keeps them out of search results, but it doesn't make them secret, because this repository is public.
