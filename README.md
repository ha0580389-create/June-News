# June News — App Preview

A redesigned Arabic RTL, mobile-first editorial app preview for June News (YUNIO NEWS).

Last interface refresh: 5 December 2026.

## Live preview

https://ha0580389-create.github.io/June-News/

## What is included

- Premium responsive news-reader layout for phones, tablets, and desktop.
- June News section navigation and editorial collections.
- Search across the preview's sample stories.
- Saved stories stored locally on the device.
- Native share support where available, with a copy-link fallback.
- Light and dark themes.
- Bottom navigation for mobile.
- Web app manifest and service-worker shell caching for install/offline resilience.

## Project files

- index.html — complete app interface and client-side behavior.
- manifest.webmanifest — installable web app metadata.
- sw.js — app-shell caching for repeat visits and offline loading.
- favicon.svg — June News preview mark.
- june-news-app.zip — earlier archive retained in the repository.

## Publishing

The repository includes a GitHub Actions workflow at .github/workflows/static.yml. A push to main automatically builds and deploys the repository root to GitHub Pages.

Deployment status:
https://github.com/ha0580389-create/June-News/actions

Pages settings:
https://github.com/ha0580389-create/June-News/settings/pages

## Content and launch notes

This is a demonstration interface, not a production-connected news CMS or live feed. The displayed sample stories link to their corresponding articles on the June News website. The latest headlines and article list in this preview must be refreshed from an approved publisher feed/API or editorial integration before public launch.

The preview uses the June News name and links to the publisher's public website for demonstration. Obtain the publisher's written approval for the final logo, brand assets, article photography, content reuse, and public release.

Official website: https://www.yunionews.com/
