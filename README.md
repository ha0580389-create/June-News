# June News — In-App Preview

A mobile-first Arabic RTL app prototype for June News.

## Live preview

https://ha0580389-create.github.io/June-News/

## Current experience

- 26 horizontally scrollable news sections in the mobile bottom bar.
- Internal single-page navigation for category pages; category navigation stays inside the preview.
- A redesigned section landing screen with a deep red/navy editorial banner.
- Local in-app article preview dialogs.
- Local vector artwork for preview cards; the news preview does not fetch article photos from the publisher's domain.
- Search, local saved stories, share links to the preview, and light/dark themes.
- PWA manifest and service-worker app-shell caching.

## Project files

- index.html — app interface, section routing, sample stories, and interactions.
- manifest.webmanifest — installable web app metadata.
- sw.js — app-shell caching.
- favicon.svg — June News preview mark.
- june-news-app.zip — earlier archive retained in the repository.

## Deployment

GitHub Actions deploys the repository root to GitHub Pages.

Deployment runs:
https://github.com/ha0580389-create/June-News/actions

Pages settings:
https://github.com/ha0580389-create/June-News/settings/pages

## Content and authorization

This is a demonstration prototype. The displayed story titles and short summaries are a small local sample, not a live news feed. Most category pages are layout previews until approved publisher content is connected.

The in-app article dialogs are short previews only. Full articles, official photographs, logos, live headlines, RSS/API data, and any public distribution require approval and an authorized content source from June News. The prototype does not conceal copying, traffic, or content use from the publisher.

Official website: https://www.yunionews.com/
