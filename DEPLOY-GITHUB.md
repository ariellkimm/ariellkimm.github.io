# Deploying this site on GitHub Pages

The repo must be named `USERNAME.github.io` (your GitHub username, then `.github.io`). This export links its images, fonts, and scripts from the site root, so it only works at a root address, not inside a subfolder.

1. On GitHub, click **+ > New repository**. Name it `USERNAME.github.io`, set it to **Public**, leave "Add a README" unchecked, and click **Create repository**.
2. Click **uploading an existing file**.
3. Upload the contents of this folder (not the outer folder). If folders don't come along when you drag everything at once, drag `images`, then `fonts`, then `assets` one at a time, then the loose files. Chrome handles folder drops more reliably than Safari.
4. Check the list shows entries like `images/...png` and `fonts/...woff2`, and that `index.html` will sit at the top level. Then click **Commit changes**.
5. Click **Add file > Create new file**, name it `.nojekyll`, leave it empty, and commit.
6. Go to **Settings > Pages**. Set Source to **Deploy from a branch**, Branch to **main** and **/ (root)**, then **Save**.
7. After 1 to 3 minutes, your site is live at `https://USERNAME.github.io/`.

To update the site later, edit in Framer, re-export, and upload the new files over the old ones. Same-named files are replaced.

## Notes

- This is a clean export (no badge). One character was fixed in `index.html`: a stray `)` in the exporter's `framexporter-cdn-rewriter` script that caused a JavaScript error on every page load. Nothing else was changed.
- If the page is blank after deploying, check the browser console for MIME-type errors on `.mjs` files. The fallback is Cloudflare Pages or Netlify, both free and drag-and-drop.
