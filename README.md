# June News — Gemini UI Connected Preview

This repository hosts the Gemini HTML design supplied for the June News mobile app preview.

## Live preview

https://ha0580389-create.github.io/June-News/

## Interface

The root `index.html` preserves the supplied navy/red mobile UI: header, search/menu, breaking-news ticker, featured-story slider, six category shortcuts, three-column news cards, June editorial files, follow banner, bottom navigation, side drawer, search results, and in-app article reader.

## Real June News content

GitHub Actions reads the official public homepage at `https://www.yunionews.com/`, extracts the published article links and titles, then fetches each article page to collect available title, excerpt, date, category, image, URL, and body paragraphs.

The workflow generates `news-feed.json` in the Pages build artifact on every deployment and every 30 minutes. The app reads that same-origin file and stores the most recently loaded batch locally for offline/repeat visits. This approach avoids depending on a public WordPress REST endpoint (the tested `/wp-json/wp/v2/posts` path returned 404) or third-party CORS proxy services.

The app uses content actually returned by the publisher's pages. It does not invent sample news or comment totals. If a page has no featured image, the app uses local illustrative art and identifies it as illustrative.

## Local illustrative artwork

- `assets/hero-egypt.webp`
- `assets/june-files-atlas.webp`
- `assets/news-cards-atlas.webp`

These files are generated illustrations, not documentary photos of current events.

## Deployment

GitHub Actions publishes the repository root to GitHub Pages and refreshes the article feed every 30 minutes.

Actions:
https://github.com/ha0580389-create/June-News/actions

Pages settings:
https://github.com/ha0580389-create/June-News/settings/pages

Official publisher:
https://www.yunionews.com/
