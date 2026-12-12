ISTIAK AHMED ALIN — PORTFOLIO WEBSITE
====================================

This is the standalone HTML/CSS/JavaScript export contained in the ZIP you supplied.
It preserves the supplied website design and its bundled interactions rather than
rebuilding the site with a different visual style.

RUN LOCALLY
-----------
1. Extract this folder.
2. Open index.html in a modern browser.
   If your browser restricts local assets, run: python -m http.server 8000
   from this folder, then visit http://localhost:8000.

DEPLOY
------
Upload the contents of this folder to a static host such as Netlify, Vercel,
GitHub Pages, or any static web host. The included _redirects and vercel.json
are retained from the supplied bundle.

FILES
-----
index.html                 Entry point
assets/style.css           Compiled styles
assets/app.js              Compiled website interactions and page rendering
assets/aistudio/           Profile photograph
src/assets/images/         Project and article imagery
src/assets/projects/       Project imagery
Istiak_Ahmed_Alin_CV.pdf   Downloadable CV

NOTES
-----
- Google Fonts are loaded from Google Fonts when internet access is available.
- This is the static frontend bundle. Backend-only features from the full source
  project (such as POST /api/contact and server-generated CV) require the Node.js
  server project and are not provided by a static-only export.
- The CV PDF included here is served as a static downloadable file.
