# Jeevan Portfolio (JEEVAN.DEV)

Portfolio website of Naddi Nava Jeevan Powlu. A static site: one `index.html` (HTML, CSS and JavaScript, no framework) plus assets in `public/`.

## Run locally
- Quick: open `index.html` in a browser.
- Or with a local server (needs Node.js): `npm start`

## Build
`npm run build` copies the site into `dist/`.

## Configure (inside `index.html`, the `CONFIG` object in the script)
- `resumeUrl`: e.g. put `resume.pdf` in `public/assets/` and set `"public/assets/resume.pdf"`. Empty = Resume button disabled.
- `formEndpoint`: a form service URL (e.g. Formspree). Empty = the form opens the visitor's email app.
- `repos`: real GitHub repositories to show.
- Project demo/GitHub links: `DATA.projects` (`demo`, `repo`).

## Deploy to Vercel
1. Push this folder to a GitHub repository.
2. In Vercel: Add New, Project, import the repo.
3. Settings come from `vercel.json` (build `npm run build`, output `dist`). Click Deploy.

## Structure
index.html, build.js, package.json, vercel.json
public/images/profile.jpg, public/icons/favicon.svg, public/fonts/, public/assets/

Fonts load from Google Fonts. Project illustrations are inline SVG.
