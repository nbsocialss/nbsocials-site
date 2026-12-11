# NBSocials website

Plain HTML site for NBSocials (Nikki Bedford, social media manager, Birmingham AL).
No build step: each page is a standalone `.html` file, published by GitHub Pages
from the `main` branch (`.github/workflows/pages.yml`).

## Files
- `index.html` (Home), `services.html`, `portfolio.html`, `about.html`, `contact.html`
- `images/` holds every photo and logo, with descriptive file names

## Shared header and footer
The header (top banner + menu) and footer are copied into every page.
When you change one, make the same change in all five pages.
The current page's menu link has `aria-current="page"` and an olive underline.

## Look
- Fonts: Young Serif (headings), DM Sans (body), from Google Fonts
- Colors: olive #70754F, sage #D0D2A6, cream #FFFBEA, pale blue #E4EAF4,
  dark text #4A4E33, gold accent #F7D488, pink label #EAB3CF
- Styles are inline on each element; keep it that way so pages stay self-contained

## Rules
- Pages must work at phone width (390px): no sideways scrolling
- Every image needs real alt text
- "Work with me" buttons go to https://nbsocials.hbportal.co/public/668b5330e666020024a8109e
- Don't invent stats, testimonials or client names
