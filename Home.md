# BitRecruit

![BitRecruit: a picture of the project above a band with its logo, its name and bitrecruit.dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/BitRecruit-Platform-NextJS/images/banner.jpg)

BitRecruit is a front-end-only IT job board built with Next.js and Mantine. It ships with a built-in dataset of 48 job offers in `src/data/mockData.ts`, so the whole app runs in the browser with no server. It is exported as a static site and served by GitHub Pages.

**Live site:** https://bitrecruit.dawidolko.pl

## Features

- Filter offers by technology, category, seniority and salary.
- Sort by date posted (newest or oldest).
- Pagination and a grid/list view toggle.
- Filters and paging are kept in the URL query string.
- Dark emerald-cyan theme, responsive layout.
- Installable as a PWA (`public/sw.js`) and an accessibility panel on every page.

![The BitRecruit home page with the hero section and call to action](https://raw.githubusercontent.com/dawidolko/BitRecruit-Platform-NextJS/main/docs/screenshots/home.webp)

## Tech stack

From [package.json](https://github.com/dawidolko/BitRecruit-Platform-NextJS/blob/main/package.json) and the lockfile:

| Package | Version |
| --- | --- |
| Next.js | 16.4.2 (App Router, `output: "export"`) |
| React / React DOM | ^18 (18.2.0 in the lockfile) |
| TypeScript | ^5 |
| Mantine core / hooks | ^7.17.8 |
| Tailwind CSS | ^3 (PostCSS plugin) |
| Sass | ^1.69.4 (SCSS modules) |
| Tabler Icons | ^2.39.0 |
| Day.js | ^1.11.10 |
| query-string | ^8.1.0 |

Fonts (Figtree, Inter) and a Devicon subset keep their own licences, listed in [CREDITS.md](https://github.com/dawidolko/BitRecruit-Platform-NextJS/blob/main/CREDITS.md).

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]

License: MIT, see [LICENSE](https://github.com/dawidolko/BitRecruit-Platform-NextJS/blob/main/LICENSE).
