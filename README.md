# Rebecca Docs

Standalone documentation site for the Rebecca panel: a landing page plus the
full bilingual (فارسی / English) panel documentation with annotated figures.
Built with Hugo + Hextra. This is the same documentation that ships inside the
panel, separated so it can be published on GitHub Pages.

## Publish on GitHub Pages

1. Create a repository under the `rebeccapanel` organization, e.g.
   **Rebecca-Docs**, and push this directory to its `main` branch.
2. In the repository: **Settings → Pages → Build and deployment →
   Source: GitHub Actions**.
3. The included workflow (`.github/workflows/pages.yml`) builds the site with
   Hugo extended 0.147.7 and deploys it. The site will be live at
   `https://rebeccapanel.github.io/Rebecca-Docs/`.

All URLs in the build are relative (`relativeURLs: true`), so the site works
under any repository name, subpath or custom domain without configuration.

## Local development

Requires Hugo extended ≥ 0.146 and Go (for the Hextra module):

```sh
hugo server
```

## Structure

- `layouts/home.html` — the landing page (fa/en, light/dark).
- `content/docs/` — documentation pages, `.fa.md` and `.en.md`.
- `static/figs/` — annotated panel figures (WebP) used in the guides.
- `assets/screenshots/` — clean panel screenshots.
