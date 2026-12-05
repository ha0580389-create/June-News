# June News — Gemini UI Connected Preview

This repository hosts the mobile-first Arabic RTL June News app preview.

## Live preview

https://ha0580389-create.github.io/June-News/

## Interface

The root `index.html` is based on the Gemini HTML design supplied for this project. It keeps the requested navy/red mobile layout, including:
- June News header, menu, search, and notification control.
- Breaking-news ticker.
- Main featured-story carousel.
- Six colored category shortcuts.
- Three-column "أهم الأخبار" card row.
- "ملفات يونيو" cards and follow banner.
- Fixed bottom navigation and side drawer.
- Search results, news list, article reader, copy-link action, and font-size controls.

## News connection

The app requests public posts from the publisher's WordPress REST API:

`https://www.yunionews.com/wp-json/wp/v2/posts?_embed=1&per_page=24&orderby=date&order=desc`

The app uses the post title, excerpt, publication date, category, featured image, article URL, and readable article paragraphs. It does not invent comment counts or sample headlines.

A small localStorage cache keeps the last successfully loaded batch available on repeat visits. If the API request fails, the interface reports the connection problem and shows cached stories when available. It does not falsely mark fallback/demo data as live.

The request is made directly from the browser to the publisher's public WordPress API. This requires the publisher's server to allow browser CORS requests from the GitHub Pages domain. If the publisher blocks CORS or disables the REST API, the site owner must enable an allowed origin or provide an authorized feed endpoint. No third-party CORS proxy is used.

## Images

- When a WordPress post has a featured image, the app uses that image from the publisher's post data.
- When no featured image is present, it uses an original local illustration from `assets/hero-egypt.webp` and marks it as illustrative.
- The editorial file tiles use local generated artwork. These visuals are not represented as real event photographs.

## Offline and performance

The service worker caches the app shell and local WebP artwork. A new cache version is installed when the app updates. The news feed itself is cached as a small local browser data set, not bundled as a fabricated static news feed.

## Deployment

GitHub Actions publishes the repository root to GitHub Pages.

Actions:
https://github.com/ha0580389-create/June-News/actions

Pages settings:
https://github.com/ha0580389-create/June-News/settings/pages

Official publisher:
https://www.yunionews.com/
