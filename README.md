# DevWorth Technologies — Premium Website

A responsive static website redesign using HTML, CSS and vanilla JavaScript.

## Pages
- `index.html` — Overview
- `about.html` — Company
- `services.html` — Capabilities
- `business-analytics.html` — Business Intelligence
- `projects.html` — Industry Solutions (wind energy, dairy manufacturing, solar manufacturing, hospitality)
- `careers.html` — Careers
- `contact.html` — Contact
- Legacy admin/client/login routes are retained as clear placeholders; no authentication or admin backend is included.

## Run locally
Open `index.html` in a browser, or run a local static server:
```bash
python -m http.server 8000
```
Then visit `http://localhost:8000`.

## Contact form
The contact form uses `mailto:` to prepare an email to `info@devworthtechnologies.com`. It does not store submissions or send them to a server. Configure a backend or form service before relying on it for production lead capture.

## Deployment
Upload the complete folder to your static hosting provider. The included `CNAME`, `robots.txt` and `sitemap.xml` are configured for `devworthtechnologies.com`.

## Notes
- Fonts are loaded from Google Fonts; Font Awesome and other external icon libraries are not required.
- Existing local image assets are retained and reused.
- The industry page describes analytics focus areas from the supplied Business Analytics page. It does not claim these are completed client case studies.
- Admin, login and client portal pages remain non-functional placeholders until a secure backend is developed.
