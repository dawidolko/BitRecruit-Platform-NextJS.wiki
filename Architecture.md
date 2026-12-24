# Architecture

An App Router project exported to static HTML. Every page is written during the build with its full text.

## Folder structure

```text
BitRecruit-Platform-NextJS/
├── src/
│   ├── app/            addresses: (en) and (pl) with their own layouts, sitemap, robots, llms.txt, 404
│   ├── content/        texts of the pages in both languages
│   ├── lib/            logic without the interface: match, filters, search, pay, tracker, addresses, metadata
│   └── components/     pages and tools
│       └── ui/         the control set: button, select, menu, combobox, fields, dialog, toast, icons
├── tests/              unit tests, a check of the export, a browser check
├── scripts/            local server, pictures, font
└── docs/seo.md         which page answers which search
```

## Data flow

```mermaid
flowchart LR
  O[lib/offers.ts: sample offers] --> M[lib/match.ts: match against skills]
  S[(localStorage: skills, applications, comparison)] --> M
  M --> B[Board on the home page]
  M --> L[Offer list]
  M --> D[Offer page]
  U[Address of the page] <--> F[lib/filters.ts]
  F --> L
  S --> T[Application tracker]
```

## Key design points

- **State in the browser.** Skills, applications and the comparison are small stores over `localStorage`, read with `useSyncExternalStore`, so tabs stay in step.
- **One source for the match.** Required skills weigh twice as much as welcome ones. The board, the list and the offer page all use `src/lib/match.ts`.
- **Native popups and windows.** Popups use the Popover API, windows use `<dialog>`.
- **Ages instead of dates.** Sample offers have an age in days, so they never look a year old. Their pages are kept out of search results.
