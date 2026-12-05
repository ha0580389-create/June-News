# June News — Mobile App Preview

Arabic RTL mobile-first news app prototype for June News.

## Live preview

https://ha0580389-create.github.io/June-News/

## Mobile interface

- Deep navy background with red breaking-news accents.
- Centered June News header, search/menu controls, and notification indicator.
- Large lead-story panel with a working five-item headline selector.
- Six colorful section shortcuts.
- Three featured story cards in the first mobile row.
- Four illustrated editorial-section cards and a red/navy follow banner.
- Fixed horizontal bottom navigation containing all 26 sections plus the home item.
- Internal section navigation, search, saved stories, share, and article preview dialog.
- The article preview links to the corresponding article on the publisher's website.

## Local visual assets

All three image assets are original generated illustrations stored in this repository:
- \`assets/hero-egypt.webp\` — Egyptian flag and Giza pyramids hero illustration.
- \`assets/news-cards-atlas.webp\` — football, Cairo/Nile skyline, and financial illustration strip.
- \`assets/june-files-atlas.webp\` — investigation, microphone, verification, and TV studio illustration grid.

These images are illustrative artwork, not the actual photographs attached to the publisher's articles. The app labels them as illustrative visuals.

## Content status — please read

The visible headlines and descriptions are a local sample of published June News stories. **This build is not connected to a live RSS/API feed**, so new stories will not update automatically. Each in-app article preview is a short summary and links out to the original publisher article for the full text.

Connecting a live feed, reproducing the publisher's official photographs, and distributing a branded app require an authorized feed/API and permission from June News.

## Performance

- The three compressed WebP illustration assets are stored locally in the repository.
- The service worker pre-caches the app shell and local artwork for repeat visits and offline shell loading.
- The mobile bottom navigation remains inside the app while categories are opened.

## Deployment

GitHub Actions deploys the repository root to GitHub Pages.

Actions:
https://github.com/ha0580389-create/June-News/actions

Pages settings:
https://github.com/ha0580389-create/June-News/settings/pages

Official publisher:
https://www.yunionews.com/
