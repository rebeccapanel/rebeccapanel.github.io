---
title: "Contributing to the docs"
weight: 12
description: "How to fix a page, add a guide or a translation, add screenshots, and preview the site before you open a pull request."
---

These docs live in the [rebeccapanel.github.io](https://github.com/rebeccapanel/rebeccapanel.github.io) repository and are published to GitHub Pages every time `main` changes. Fixes are welcome: a typo, a wrong step, a missing explanation or a new guide.

## Quick fix on GitHub

Every page is a Markdown file under `content/docs/`. Open the file on GitHub, click the pencil, change the text and propose the change. Each guide has two files, one per language:

- `page.en.md` — English
- `page.fa.md` — Persian (فارسی)

If you change one, please change the other too, or say in the pull request that the other one still needs the same edit.

## Preview on your computer

You need [Hugo](https://gohugo.io) **extended**, version 0.146 or newer, and Go (the Hextra theme is loaded as a Hugo module).

```bash
git clone https://github.com/rebeccapanel/rebeccapanel.github.io.git
cd rebeccapanel.github.io
hugo server
```

Open the address `hugo server` prints. Pages rebuild as you save. Before you push, run `hugo --gc --minify` once; it must finish without errors or warnings.

## Add a page

1. Create `content/docs/<section>/<name>.en.md` and `<name>.fa.md` next to similar pages.
2. Start each file with a front matter block:

```yaml
---
title: "Page title"
weight: 10
description: "One sentence that says what the reader will be able to do."
---
```

`weight` sets the order inside a section (smaller comes first). Use the same `weight` in both languages. Pages inside the Users, Account, Administration and Reference sections show up in the sidebar by themselves. A new top-level page needs one more line in `data/docsnav.yaml`, which decides the sidebar groups (Get Started, Guides, Reference, Help).

3. Write the guide in steps. Say what to click, what the reader will see, and what to do when it does not work. Link to related pages with relative links such as `../nodes/`, and check each link in the preview.
4. Start with the task, not with a feature tour: "Add a user" rather than "About users".

## Style

- Write UI labels in **bold** exactly as they appear in the panel, for example **Save Settings**.
- Put commands, file paths, JSON keys and API routes in `code`, and commands that readers run in fenced blocks with the language (`bash`, `json`).
- In Persian pages keep the English UI label in parentheses on first use, for example **مدیر** (Admin), because the panel interface can be in English.
- Use sample data only: `panel.example.com`, `sample_user`, `rk_replace_with_your_own_key`. Never paste real keys, tokens, domains or IPs.
- Mark Premium-only content with the edition label: `{{</* edition "premium" */>}}` (or `"free"`).
- Use the built-in shortcodes where they help: `callout` for warnings and notes, `details` for collapsible answers.

## Screenshots

Screenshots are WebP files in `assets/screenshots/`. Add a file and show it with the shortcode:

```
{{</* panel-shot "users-list" "Step 1: The users list" */>}}
```

The first argument is the file name without `.webp`; the second is the caption. Take screenshots from a panel with sample data, in the default theme, and crop out anything private such as real usernames, domains, IP addresses, keys and tokens. Keep each image small (a few hundred kilobytes at most).

## Keep the panel's copy in step

The guides also ship inside the panel, from the `tutorials` folder of the [Rebecca repository](https://github.com/rebeccapanel/Rebecca). When you change a guide here, mention it in your pull request so the panel's copy can be updated too.

## Before you open the pull request

1. `hugo --gc --minify` builds without errors.
2. Both language files are updated, with the same `weight`.
3. Links and images work in the preview, in light and dark mode and on a phone width.
4. No secrets or real data appear in text or screenshots.

By contributing you agree that your changes are released under the [MIT License](https://github.com/rebeccapanel/rebeccapanel.github.io/blob/main/LICENSE) of this repository.
