# app-legal-pages

Public support pages, Privacy Policies and Terms of Use for the apps, published with GitHub Pages at
https://ewi27.github.io/app-legal-pages/.

## Structure

```
index.html                                   list of apps
assets/css/styles.css                        shared look (all pages)
_layouts/legal.html                          template for legal documents (its own styles are scoped
                                             to .legal-document; styles.css stays unchanged)
apps/<slug>/index.html                       app page with links to its documents
apps/<slug>/privacy-policy/<lang>/index.md   Privacy Policy in one language
apps/<slug>/terms-of-use/<lang>/index.md     Terms of Use in one language
apps/<slug>/support/<lang>/index.md          support page in one language (same layout)
```

`<slug>` is the app's short lowercase name; `<lang>` is a language code (`pl`, `en`, ...).

## Rules

- **Same text as the app.** Each `index.md` is the app's approved Markdown file, unchanged, with a
  front-matter header added on top (`layout: legal`, `app`, `title`, `lang`, `language_label`,
  `languages`). The document's own `# Title` line is its heading.
- **Permanent URLs.** Published URLs are used in the apps and in App Store Connect: never rename or move
  them. A new app gets a new `apps/<slug>/` folder; a new language gets a new `<lang>/` folder in each
  document, and is added to `languages` in every page of that app.
- **Each app has its own documents.** They describe only what that app does.
- **Publishing.** Changes go through a pull request; merging it publishes the pages.
