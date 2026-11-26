# Lumina Website

Static marketing site for Lumina — patient-controlled health-data infrastructure.

## Structure

- `index.html` — the full single-page site (inline CSS and JS, no build step)
- `Lumina_Architecture_Technical_Lightpaper_v1.0.pdf` — downloadable technical lightpaper
- `robots.txt`, `sitemap.xml` — crawler files pointing at `https://lumina-website.vercel.app/`

## Deployment

Deploy as a static site on Vercel. No framework preset, build command, or environment variables are required. Vercel will serve `index.html` at the root.

## Notes

Links to dedicated pages (`/solutions/*`, `/platform`, `/research-ai`, `/privacy-security`, `/partner`, `/contact`, `/about`, `/patients`, `/privacy-policy`, `/terms`) are intentional placeholders for future pages. They return 404 until those pages are built.
