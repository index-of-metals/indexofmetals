# Index of Metals

Portfolio site for a full stack creative developer working across web development, branding, and photography.

Static HTML and CSS. No build step, no dependencies, no JavaScript framework. Served by GitHub Pages from the `main` branch.

**Live:** https://index-of-metals.github.io/indexofmetals/

## Layout

```
index.html             landing
about.html             background, process, tools
work.html              project index
contact.html           contact details and what I take on
404.html               not-found page
assets/css/style.css   all styles
assets/favicon.svg     favicon
work/<slug>/           one folder per project
work/_template/        project template — copy to work/<slug>/
robots.txt             crawler directives
sitemap.xml            search engine sitemap
.nojekyll              disables Jekyll so work/_template is served as-is
```

## Adding a project

1. `cp -r work/_template work/<slug>`
2. Edit `work/<slug>/index.html`: title, description, canonical URL, hero, metadata, copy
3. Drop `hero.jpg` (or `hero.mp4`) and gallery images into `work/<slug>/`
   - Keep 16:9, under ~2 MB
   - Every `<img>` needs a real `alt` — empty `alt` only for purely decorative images
4. Add a list item to `work.html`:
   ```html
   <li>
     <span class="num">05</span>
     <a class="title" href="/work/slug/">Project Name</a>
     <span class="meta">2026 / Brand, Photo, Web</span>
   </li>
   ```
5. Add the page to `sitemap.xml`

## Deploy

Push to `main`; Pages rebuilds automatically.

Repository settings (Settings → Pages):
- Source: Deploy from a branch
- Branch: `main` / root

The repository is **public**. That is required: GitHub Pages is only free for public repositories on free plans, and Pages cannot be enabled on a private repo without a paid plan.

## Custom domain

No `CNAME` is committed, so the site serves on the default `index-of-metals.github.io/indexofmetals` URL.

To switch to a custom domain later:
1. Add a `CNAME` file containing the domain, e.g. `indexofmetals.dev`
2. Point the domain's DNS at GitHub Pages — A records to `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`, or a CNAME to `index-of-metals.github.io`
3. Set the domain under Settings → Pages

Until DNS is configured, a committed `CNAME` will fail the Pages domain check and can block the deploy entirely.
