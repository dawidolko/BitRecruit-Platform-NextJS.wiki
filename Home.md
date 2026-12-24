# BitRecruit

BitRecruit is a demonstration IT job board that starts with your skills. You pick what you work with and the offers sort themselves: you have it all, one skill away, two skills away. The offers, companies and amounts are invented; the tools, the advice and the code are real.

There is no server and no account. The site is a set of static files, and what you enter stays in your browser.

**Live site:** https://bitrecruit.dawidolko.pl

## Features

- **Living board:** change a skill and the cards move to their new column. A hint names the skill that would open the most offers.
- **Offer list:** search that knows other spellings (`k8s`, `postgres`), filters with counts, a preview beside the list, a filter sheet on the phone. The address holds the filters, so a view can be shared.
- **Offer page:** required and welcome skills against yours, an estimate of take-home pay, similar offers.
- **Comparison** of two offers, with B2B and employment brought to one figure.
- **Calculator** of B2B against an employment contract in Poland in 2026. It is simplified and says what it leaves out.
- **Application tracker:** five columns, drag or menu, notes, next step, backup to a file and import.
- **Pages to read:** 12 technologies, 10 roles and 4 guides.
- Polish and English, light and dark theme, an accessibility panel, work without a connection after the first visit.

## Tech stack

From [package.json](https://github.com/dawidolko/BitRecruit-Platform-NextJS/blob/main/package.json):

| Package | Version |
| --- | --- |
| Next.js | 16 (App Router, static export) |
| React | 19 |
| TypeScript | 5 |

There is no interface library: Next.js and React are the only run-time dependencies. The font and the icons keep their own licences, listed in [CREDITS.md](https://github.com/dawidolko/BitRecruit-Platform-NextJS/blob/main/CREDITS.md).

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]

Changes between versions: [CHANGELOG.md](https://github.com/dawidolko/BitRecruit-Platform-NextJS/blob/main/CHANGELOG.md). License: MIT, see [LICENSE](https://github.com/dawidolko/BitRecruit-Platform-NextJS/blob/main/LICENSE).
