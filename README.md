# Snack Bar one-pagers

Prospect one-pagers, built from Figma as responsive static pages and hosted on Netlify.

## Structure

- `shared/onepager.css`: type, color, and layout shared by every page
- `shared/img/`: Snack Bar logo, Adobe icons, client logos, service icons, device art
- `<prospect>/index.html`: one folder per one-pager, served at `/<prospect>/`
- `<prospect>/img/`: images for that page only

## Adding a one-pager

1. Copy an existing prospect folder and rename it
2. Swap the copy and images
3. Push on a branch to get a Netlify preview link, then merge to go live

## Privacy

Every page is noindex (meta tag plus an `X-Robots-Tag` header in `netlify.toml`). Pages are still public to anyone with the link.
