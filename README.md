# Westwood Subject Explorer

One stop ECG site for Westwood Students.

This repository contains the complete static website, including the official school logo, alumni portfolio links and preview images, source data, checks, and optional Google Apps Script setup files.

## Run locally

With Python 3 installed, run this command from the repository folder:

```sh
python3 -m http.server 8000 --directory dist
```

Open http://localhost:8000 in your browser. No build step or API key is required.

## Website features

- Home: start page that groups the guides by stage (Sec 2 subject choice, Sec 3 to 5 post-secondary planning) and points to counselling.
- Explore my interests: guided G3/G2/G1 questions, CCA and interest matching, course recommendations, score sources and MOE CourseFinder links.

- Subject options: subject profiles, combination builder, expandable subject descriptions, videos and FAQs.
- Post-secondary options: subject-level route matching and grade conversion information.
- Early Admissions Process: ITE and Poly EAE guidance, write-up practice, portfolio resources, alumni previews and interview preparation.
- Interview preparation: general advice and a mock chatbot window.

The mock chatbot is not a live AI service. External videos, portfolios, documents and chatbots remain links or embeds; linked resources remain external unless a local copy is included in `dist/assets/`.

## Files

- `dist/`: the complete static website; use this directory as the publishing root for static hosting.
- `dist/data.json`: current subject and combination data.
- `dist/app.js`, `dist/eae.js`, `dist/interests.js`: website behaviour.
- `dist/style.css`: appearance and layout.
- `dist/assets/`: school logo and alumni portfolio previews.
- `google-apps-script/`: optional Google Apps Script version and staff administration setup.
- `dist/setup.html` and `dist/google-sites-setup.zip`: setup instructions and downloadable Apps Script package.
- `checks*.cjs`: source validation checks.
- `asset-sources.md` and `descriptor-sources.md`: source references.

## Edit and check

Edit the files in `dist/` and refresh your local preview. With Node.js installed, run:

```sh
node checks.cjs
node checks-pse.cjs
node checks-eae.cjs
node checks-interests.cjs
node checks-search.cjs
```

`dist/data.json` is the single source of truth for subject and combination data. Edit it directly, then run the checks above. (The original `make_data.py` generator was removed in December 2026 because it was out of date and would overwrite newer content; it remains in the Git history if ever needed for reference.)

`package_google.py` regenerates the optional Google Apps Script package. It contains asset URLs pointing to the original hosted website; review those URLs if changing hosting.

## Optional Google Apps Script setup

Follow `dist/setup.html` to install the Apps Script version. Uploading this repository does not automatically deploy Apps Script, create its spreadsheet, or enable a staff dashboard.

## Hosting

The site is published at:
https://mavisteo.github.io/westwood-subject-explorer/

All images, including the school logos, are served from `dist/assets/`. The site no longer loads anything from the older chatgpt.site copy.

The existing GitHub Actions workflow publishes `dist/` to GitHub Pages on updates to `main`. To use another static host, publish the contents of `dist/`. Retain the source references and check external resources when updating the site.

## Transfer status

The interests explorer, G3/G2/G1 labels, personalised course matching, leftmost interests tab and subject updates are included.

The alumni section retains the earlier version already published in this GitHub repository. New alumni PDFs, previews and portfolio links have not been transferred, pending explicit approval for public disclosure. School logos use their existing hosted URLs, so keep the original Westwood site available for those images.

The optional Google Apps Script files and downloadable setup ZIP also retain their earlier GitHub versions.
