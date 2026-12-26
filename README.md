<div align="center">
  <img src="favicon.png" alt="OnlyArchitects.art logo" width="96" />
  <h1>OnlyArchitects.art</h1>
  <p><strong>A community platform for architects to connect, share ideas, and build meaningful professional relationships.</strong></p>
  <p>
    <a href="https://onlyarchitects.art"><img src="https://img.shields.io/badge/live-onlyarchitects.art-000000" alt="Live site" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT" /></a>
  </p>
  <p>
    <a href="#features">Features</a> &middot;
    <a href="#run-locally">Run locally</a> &middot;
    <a href="#project-structure">Project structure</a> &middot;
    <a href="#testing">Testing</a> &middot;
    <a href="#license">License</a>
  </p>
</div>

## Live Site

[https://onlyarchitects.art](https://onlyarchitects.art)

![OnlyArchitects home](docs/screenshot.png)

A one-page static site for OnlyArchitects, a community founded by Max and Chris for architects to connect and collaborate. It pairs a project showcase and about/connect sections with a custom scroll-aware header, mobile navigation, and Azure Static Web Apps deployment.

## Features

- **Single-page sections**: hero, a six-card project grid (five project cards plus a "Coming Soon" community-build card), About, and a Get in Touch section with a `mailto:hello@onlyarchitects.art` call to action.
- **Responsive layout**: two-column desktop project rows that collapse to a single column on mobile, with a hamburger menu that locks body scroll while open.
- **Scroll interactions**: `main.js` adds a `.scrolled` header state, switches the header between dark and light styling based on the section underneath, and reveals `.reveal` elements with `IntersectionObserver` (with a fallback that shows everything).
- **Smooth anchor scrolling**: in-page links scroll to their section with an 80px offset for the fixed header.
- **Accessibility touches**: skip link with a visible focus style, semantic landmarks, ARIA labels on navigation and social links, and a `prefers-reduced-motion` style block in `style.css`.
- **SEO and sharing metadata**: canonical/Open Graph/Twitter metadata, JSON-LD `Organization` schema, `sitemap.xml`, `robots.txt` (blocks several AI and SEO crawlers), and custom `404.html`.
- **Privacy and security**: `privacy.html` (a privacy policy written for the OnlyArchitects iPhone app), `.well-known/security.txt`, Apple App Site Association rewrites, and security headers in `staticwebapp.config.json` (`X-Content-Type-Options`, `X-Frame-Options`, `X-XSS-Protection`, `Referrer-Policy`, `Permissions-Policy`).
- **Self-hosted analytics**: the page loads the Rybbit script from `analytics.manaiakalani.info` with `defer`.

## Run locally

This is a static site with no build step. Open `index.html` directly, or serve the folder locally:

```bash
python3 -m http.server 8080
# then open http://localhost:8080/
```

Port `8080` is also what `test-fit-finish.js` expects.

## Tech stack

- HTML5 / CSS3 (custom CSS in `style.css`)
- Vanilla JavaScript (`main.js`)
- Font Awesome 6.5.0 and Google Fonts (Doto), both loaded from CDNs
- Azure Static Web Apps

## Project structure

```
├── index.html              # Main one-page site
├── style.css               # Custom styles and responsive rules
├── main.js                 # Header, reveal, mobile menu, smooth scrolling
├── privacy.html            # Privacy policy page
├── 404.html                # Custom not-found page
├── test-fit-finish.js      # Playwright fit-and-finish checks
├── staticwebapp.config.json# Azure SWA headers, rewrites, 404 handling
├── favicon.ico / favicon.png / apple-touch-icon.png / icon-192.png
├── images/                 # Hero background, project images, OG image
├── hero-original.jpg       # Original hero asset
├── robots.txt / sitemap.xml
├── .well-known/            # security.txt and apple-app-site-association
├── docs/screenshot.png     # README screenshot
└── .github/workflows/      # Azure Static Web Apps deploy workflow
```

## Deployment

[`.github/workflows/azure-static-web-apps-wonderful-bush-04a9ef51e.yml`](.github/workflows/azure-static-web-apps-wonderful-bush-04a9ef51e.yml) deploys the repository root to Azure Static Web Apps on pushes to `main`, and manages pull-request previews. Dependabot-authored runs are skipped. There is no build command; the workflow uploads the static files directly.

## Testing

`test-fit-finish.js` is a standalone Playwright script (not wired into a workflow) that checks structure, metadata, project cards, images, scroll states, mobile layouts, the 404 page, console errors, and failed network requests, while saving screenshots to `test-screenshots/`. It requires Playwright and Chromium plus a local server on port `8080`:

```bash
npm install --no-save playwright
npx playwright install chromium
python3 -m http.server 8080
# in a second terminal:
node test-fit-finish.js
```

There is no `package.json` or CI test job in this repository.

## Limitations

- The project card links use `href="#"` placeholders, so clicking a project does not open a case study yet; the sixth card is intentionally "Coming Soon".
- Font Awesome, Google Fonts, and the analytics script are third-party/CDN requests. The page still renders without them, but icons or the Doto typeface may fall back.
- The test script hard-codes `http://localhost:8080` and writes screenshots into the ignored `test-screenshots/` folder.

## Contributing

This is a small community site, but fixes and suggestions are welcome: open an issue or a pull request. Run `node test-fit-finish.js` against a local server before submitting markup changes.

## License

MIT. See [LICENSE](LICENSE).
