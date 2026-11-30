# GUS Drive demo website

Website for https://gusdrive.com, hosted on Vercel from natessideprojects/GUS.

The full demo binaries belong in GitHub Releases, not Git history or the Vercel deployment. The website distinguishes North Georgia Windows/Android from DIY Windows; DIY Android is not supplied.

Edit `content/pages.json` and `content/layout.html` for page content, `public/style.css` for styling and `public/app.js` for interactions. Regenerate HTML with `python -B scripts/build.py`, run `npm run build`, then preview with `npm run dev`. Commit only the site, scripts and documentation. `releases/` and `work/` are ignored. `public/404.html` is generated from the `/404` entry in `content/pages.json`. `npm run build` also checks that every download link on the Downloads page names a file listed in `public/downloads.json` and that the page links only one release tag. Response headers, including the Content-Security-Policy, are set in `vercel.json`; a new external script, font or image host must be added there or the browser will block it.

Release tag: `demo-2026-11-30` (previous: `demo-2026-11-07`). Create it with `gh release create` from the files `scripts/package_demos.py` writes to `releases/`, and upload every file before pushing the site, because the Downloads page links straight to the release assets. Publish the four full app download files (two North Georgia Windows ZIP parts, the APK and the DIY ZIP), `SHA256SUMS.txt`, `downloads.json` and `DEMO-README.txt` together. The project owner confirmed completion of the redistribution review on November 7, 2026. The downloads are demos with known issues, not a full release. Bundled third-party license notices remain included.

Contact is shown behind the Contact page's email button; this avoids displaying the address, but is not a guarantee against address harvesting. No analytics, cookies, accounts or document-upload service is added by this static site.
