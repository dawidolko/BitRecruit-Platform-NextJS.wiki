# Architecture

A single-page App Router app exported to static HTML. All data comes from a local module.

## Folder structure

```text
BitRecruit-Platform-NextJS/
├── .github/workflows/deploy.yml
├── public/                     CNAME, icons, logos, sw.js, pwa.js, a11y panel, sitemap
└── src/
    ├── app/                    layout, page, error, not-found, icons, fonts
    ├── components/
    │   ├── Filters/            sidebar filter panel
    │   ├── Header/  Hero/      navigation and landing hero
    │   ├── JobOffers/          offer list
    │   ├── JobOffer/           single offer card
    │   ├── JobOffersGrid/      grid/list toggle
    │   ├── JobOffersHeader/    sorting and layout controls
    │   ├── JobOfferSalary/     salary display
    │   └── JobOffersPagination/
    ├── css/                    global SCSS, Mantine theme CSS, devicon
    ├── data/mockData.ts        the 48 offers, technologies, categories, filter/sort/page logic
    ├── fonts/                  self-hosted fonts and licences
    ├── providers/              JobOffersContext, ThemeRegistry (Mantine theme)
    ├── services/               jobOffersService.ts (data access over mockData)
    └── utils/                  offer helpers, query params, technology metadata, uuid
```

## Data flow

```mermaid
flowchart LR
  U[URL query string] --> C[JobOffersContext]
  F[Filters / sort / pagination UI] -->|router.push| U
  C --> S[jobOffersService.getJobOffers]
  S --> M[mockData.getStaticJobOffers: filter, sort, paginate]
  M --> C
  C --> L[JobOffers list / grid]
```

`JobOffersContext` reads the query string after hydration (not with `useSearchParams`) and writes changes back with `router.push(..., { scroll: false })`. `jobOffersService.ts` whitelists the accepted query parameters (`page`, `items`, `sort`, `order`, `by_technology`, `by_category`, `by_seniority`, `by_salary` and others).

![The job offers listing with filters, salary info and grid/list views](https://raw.githubusercontent.com/dawidolko/BitRecruit-Platform-NextJS/main/docs/screenshots/offers.webp)
