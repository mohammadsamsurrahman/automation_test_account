# Automation Test Account — Static Website

A minimal, modern, multi-page site with:
- Landing page (`index.html`)
- Privacy Policy (`privacy.html`)
- Terms of Service (`terms.html`)

## Quick Deploy (GitHub Pages)

1. Create a new GitHub repo (public is fine).
2. Upload these four files: `index.html`, `privacy.html`, `terms.html`, `style.css`, and `favicon.png`.
3. In repo settings → **Pages**, set:
   - **Source**: Deploy from a branch
   - **Branch**: `main` / root
4. Wait ~1–2 minutes. Your site will be live at `https://<your-username>.github.io/<repo>/`

**Policy URLs**
- Privacy: `https://<your-username>.github.io/<repo>/privacy.html`
- Terms: `https://<your-username>.github.io/<repo>/terms.html`

## Alternative Deploy (Netlify)

1. Drag this folder into https://app.netlify.com/drop
2. Netlify will assign a URL like `https://<random-name>.netlify.app/`
3. Update your links accordingly:
   - Privacy: `https://<site>.netlify.app/privacy.html`
   - Terms: `https://<site>.netlify.app/terms.html`

## Customization

- Company name: search and replace "Automation Test Account"
- Contact email: replace `hello@automationtest.example` in `index.html`
- Colors & spacing: edit `style.css`
- SEO/OG: update `<meta>` and JSON-LD in `index.html`

— Generated on 2025-08-11
