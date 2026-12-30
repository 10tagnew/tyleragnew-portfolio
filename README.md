# tyleragnew.com

Portfolio site for Tyler Agnew, SEO and GEO content strategist, content marketer, and journalist.

## Stack

Plain HTML, CSS, and JavaScript. No build step.

```
public/
  index.html      page markup, SEO meta, Person schema
  styles.css      design system and layout
  main.js         copy-email button, persona tabs, writing sample filters
  assets/         headshot, favicon, grayscale client logos
```

## Run locally

```
python3 -m http.server 8080 --directory public
```

Then open http://localhost:8080.

## Hosting

The live site is still served by Replit as a static deployment (see `.replit`, `publicDir = "public"`), with tyleragnew.com pointed at it from GoDaddy DNS. Keep that setup in place until DNS moves.

This repo also includes a GitHub Actions workflow (`.github/workflows/pages.yml`) that publishes `public/` to GitHub Pages. `public/CNAME` contains `tyleragnew.com` so the published artifact is ready for the custom domain. After Pages is enabled with source **GitHub Actions**, pushes to `main` deploy the site.

## Editing content

- Writing samples live in the `.clips` list in `public/index.html`. Add a `<li class="clip" data-type="content|journalism">` to add one.
- Upwork stats are in the `.proof` list in the hero.
- Logos are 96px-tall transparent PNGs in `public/assets/logos/`.
