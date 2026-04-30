# Towing Site

One-page static website for a local towing company.

## Local preview

Use any static file server from the project root.

```powershell
python -m http.server 5173
```

Then open:

```text
http://localhost:5173
```

## Hosting

Recommended hosting: Netlify.

- Publish directory: `.`
- Build command: leave empty
- Forms: supported through the existing Netlify form attributes in `index.html`

## Before launch

Replace placeholder company details:

- Company name
- Phone number
- Service area
- Real reviews
- Real photos/logo
- Domain in `robots.txt` and `sitemap.xml`
