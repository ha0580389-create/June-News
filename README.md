# June News — Gemini UI Connected Preview

This repository hosts the supplied Gemini HTML design as the June News mobile app preview.

## Live preview

https://ha0580389-create.github.io/June-News/

## Interface

The root `index.html` keeps the supplied navy/red app design:
- June News header, menu, search, and notification control.
- Breaking-news ticker and main featured-story carousel.
- Six colored category shortcuts.
- Three-column "أهم الأخبار" cards.
- "ملفات يونيو" cards and follow banner.
- Fixed bottom navigation and side drawer.
- Search results, news list, article reader, copy-link action, and font-size controls.

## Live publisher content

A GitHub Actions workflow fetches published posts from the public June News WordPress REST API every 30 minutes and immediately before each Pages deployment:

`https://www.yunionews.com/wp-json/wp/v2/posts?_embed=1&per_page=24&orderby=date&order=desc`

The workflow writes the response to `news-feed.json` in the Pages build artifact. The app reads this same-origin JSON file, so ordinary visitors do not need cross-origin browser access to the publisher's domain. The app also tries the public WordPress API directly as a fallback.

The app uses the actual post title, excerpt, date, category, featured image, link, and available article paragraphs. It does not invent comment totals or sample news. A localStorage copy keeps the most recently downloaded batch available on repeat visits.

When the publisher API is temporarily unavailable during a scheduled build, the workflow creates an empty feed with an error status rather than inventing article content. A browser may then use its saved articles or try the direct API fallback.

## Images

- When a WordPress post has a featured image, the app uses that image from the publisher's post data.
- When a post has no valid featured image, the app uses a local illustration and labels it as illustrative.
- The editorial file cards use local generated artwork. These images are not represented as actual event photographs.

## Local visual assets

- `assets/hero-egypt.webp`
- `assets/june-files-atlas.webp`
- `assets/news-cards-atlas.webp`

The service worker pre-caches the app shell and local artwork, but uses network-first caching for `news-feed.json` so a newer news batch can replace the offline copy.

## Deployment

GitHub Actions publishes the repository root to GitHub Pages and refreshes the news feed every 30 minutes.

Actions:
https://github.com/ha0580389-create/June-News/actions

Pages settings:
https://github.com/ha0580389-create/June-News/settings/pages

Official publisher:
https://www.yunionews.com/
