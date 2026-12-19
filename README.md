# FlyBit website

Source of the FlyBit landing page and blog: https://damianhoffman.github.io/flybit-site/

FlyBit is an open-source plugin for Claude that helps small businesses and startups plan, write, check and measure email and SMS automations. The plugin lives in its own repository: https://github.com/DamianHoffman/FlyBit

*Po polsku:* to repozytorium zawiera stronę projektu FlyBit (strona główna, blog, polityka prywatności, regulamin). Wtyczka jest w osobnym repozytorium (link wyżej).

## Structure

```
index.html                         landing page
blog/                              blog index and articles
polityka-prywatnosci.html          privacy policy (draft, review before use)
regulamin.html                     terms (draft, review before use)
404.html                           not-found page
sitemap.xml, robots.txt            SEO files
og-image.png, favicon.ico, ...     sharing image and icons
```

Plain HTML and CSS. There is no build step, no cookies, no analytics and no external requests.

## Run locally

```
python3 -m http.server 8000
```

Open http://localhost:8000/

## Deploy

GitHub Pages: *Settings > Pages > Build and deployment > Deploy from a branch > `main` / `(root)`*.
If you rename the repository or add a custom domain, replace `https://damianhoffman.github.io/flybit-site/` in all files (canonical, Open Graph, structured data, sitemap).

## Content

Texts, graphics and the logo: all rights reserved. The plugin code is MIT-licensed in the plugin repository.
