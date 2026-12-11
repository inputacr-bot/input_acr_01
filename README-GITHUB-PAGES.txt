INPUTACR — GITHUB PAGES STATIC SITE

This folder is prepared as a static website for GitHub Pages.

PUBLISH:
1. Open your GitHub repository.
2. Upload the CONTENTS of this folder (not the ZIP file) into the repository's root.
3. Make sure index.html is at the repository root.
4. Open Settings > Pages.
5. Under Build and deployment, choose Deploy from a branch.
6. Choose branch main and folder /(root), then Save.
7. Wait for the Pages deployment to finish. Open the URL shown in Settings > Pages.

IMPORTANT:
- GitHub Pages serves static HTML/CSS/JavaScript. It does not run Python build.py or Cloudflare Pages Functions.
- The original contact.js depended on a server API and would not work on GitHub Pages. This package uses a mailto contact form that opens the visitor's email app instead.
- The uploaded files did not include the original brand PNG, so a simple SVG logo has been added.
- The uploaded build.py expects a public/ folder and assets that were not included. It is not needed to publish this ready-to-upload static package.
