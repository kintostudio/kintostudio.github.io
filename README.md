# Kinto Studio website

Official static website for **Kinto Studio**, hosted as a GitHub user site.

Repository: `kintostudio.github.io`  
Public site: https://kintostudio.github.io/

The site is plain HTML and CSS. Put these files at the repository root. Do not wrap them in an extra folder.

## Public KINTO legal pages

Use these URLs in Google Play Console:

- Privacy Policy: https://kintostudio.github.io/kinto/privacy.html
- Terms of Service: https://kintostudio.github.io/kinto/terms.html

`app-ads.txt` stays at the domain root: https://kintostudio.github.io/app-ads.txt

## Files

- `index.html` — Kinto Studio home page
- `kinto/` — KINTO: Artisan Block Puzzle pages
  - `kinto/index.html` — game landing page
  - `kinto/privacy.html` — privacy policy
  - `kinto/terms.html` — terms of service
  - `kinto/og.jpg` — KINTO share image
- `styles.css`, `favicon.svg` — shared styling and icon
- `app-ads.txt` — comment-only AdMob template at the site root
- `.nojekyll` — tells GitHub Pages to serve the files as they are

## GitHub Pages

1. Create a public repository named `kintostudio.github.io`.
2. Upload the contents of this folder to the repository root.
3. In the repository settings, open **Pages** and deploy from the branch that contains these files, using the `/ (root)` folder.
4. After Pages publishes, confirm that these URLs load:
   - https://kintostudio.github.io/
   - https://kintostudio.github.io/kinto/
   - https://kintostudio.github.io/kinto/privacy.html
   - https://kintostudio.github.io/kinto/terms.html
   - https://kintostudio.github.io/app-ads.txt

When you receive a Google AdMob publisher ID, paste the authorized seller line into `app-ads.txt`.

## Add a new app folder

1. Create a new folder at the site root, for example `otherapp/`.
2. Add that app’s pages inside the folder, such as `otherapp/index.html`, `otherapp/privacy.html`, and `otherapp/terms.html`.
3. Point those pages at the shared root assets with relative paths: `../styles.css` and `../favicon.svg`.
4. Add a card on the studio home page in `index.html` that links to `otherapp/`.
5. Keep `app-ads.txt` at the site root. Do not move it into an app folder.

## Support

Kinto Studio: [kintostudio.support@gmail.com](mailto:kintostudio.support@gmail.com)
