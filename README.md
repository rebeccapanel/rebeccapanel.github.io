# Rebecca Docs

Documentation website for the [Rebecca panel](https://github.com/rebeccapanel/Rebecca), published at
**https://rebeccapanel.github.io**.

It contains a landing page and the full bilingual (English / فارسی) panel guides with annotated
screenshots. The site is built with [Hugo](https://gohugo.io) and the
[Hextra](https://github.com/imfing/hextra) theme.

## Deployment

Every push to `main` runs `.github/workflows/pages.yml`, which builds the site with Hugo extended
0.147.7 and deploys it to GitHub Pages. In the repository settings, **Pages → Build and deployment →
Source** must be set to **GitHub Actions**.

All links are relative (`relativeURLs: true`), so the same build also works under a repository
subpath or a custom domain.

## Local development

Requires Hugo extended 0.146 or newer and Go (Hextra is loaded as a Hugo module):

```sh
hugo server
```

## Structure

| Path | Purpose |
| --- | --- |
| `content/` | Landing page text and the guides, as `.en.md` and `.fa.md` pairs |
| `layouts/` | Landing page, navbar, table and screenshot templates |
| `i18n/` | UI strings for English and Persian |
| `data/docsnav.yaml` | The grouped sidebar and the header tabs of the docs |
| `assets/` | Custom CSS and JavaScript, plus the clean panel screenshots |
| `static/` | Logo, fonts, annotated figures and landing images |
| `hugo.yaml` | Site configuration |

## Contributing

Edit or add a page under `content/docs/`, keeping the English and Persian files side by side, then
open a pull request.

## License

Released under the [MIT License](LICENSE).
