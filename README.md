# June News — In-App Preview

A premium mobile-first Arabic RTL app prototype for June News.

## Live preview

https://ha0580389-create.github.io/June-News/

## Current design

- Dark navy interface with red editorial accents and gold details.
- Large lead story, red breaking-news ticker, colorful section shortcuts, premium story cards, and multi-section mobile navigation.
- 26 horizontally scrollable news sections in the mobile bottom bar.
- Internal single-page navigation for category pages and story preview dialogs.
- Original AI-generated illustrative editorial artwork stored locally at assets/news-atlas.webp. These are illustrative visuals, not documentary photographs of the sample stories.
- Search, local saved stories, share links to the preview, and light/dark themes.
- Web app manifest and service-worker caching for the app shell and image atlas.

## Project files

- index.html — app interface, section routing, sample stories, styles, and interactions.
- assets/news-atlas.webp — original generated illustrative image atlas used for article cards and the lead image.
- manifest.webmanifest — installable web app metadata.
- sw.js — app-shell and image caching.
- favicon.svg — June News preview icon.
- june-news-app.zip — earlier archive retained in the repository.

## Deployment

GitHub Actions deploys the repository root to GitHub Pages.

Deployment runs:
https://github.com/ha0580389-create/June-News/actions

Pages settings:
https://github.com/ha0580389-create/June-News/settings/pages

## Content and authorization

This is a demonstration prototype. The displayed story headlines and short summaries are a local sample, not a live news feed. Most category pages are layout previews until approved publisher content is connected.

Article cards use original generated illustrative artwork. It must not be mistaken for actual event photographs. Full articles, official photographs, logos, live headlines, RSS/API data, and public distribution require approval and an authorized content source from June News.

Official website: https://www.yunionews.com/
