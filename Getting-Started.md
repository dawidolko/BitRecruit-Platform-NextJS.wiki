# Getting Started

## Prerequisites

- Node.js 22.18 or newer (the deployment uses 24)
- npm

## Clone and run

```bash
git clone https://github.com/dawidolko/BitRecruit-Platform-NextJS.git
cd BitRecruit-Platform-NextJS
npm install
npm run dev
```

The site opens at http://localhost:3000. It needs no settings and no `.env` file.

## Commands

| Command | What it does |
| --- | --- |
| `npm run build` | Writes the static site to `out/` |
| `npm run serve` | Serves `out/` the way GitHub Pages does |
| `npm run verify` | Types, lint, unit tests, build and a check of the export |
| `npm run test:browser` | Clicks through the export in a headless browser (needs playwright-core and axe-core on the machine) |
| `npm run images` | Draws the pictures in menus, share previews, icons and the README from the running site |
