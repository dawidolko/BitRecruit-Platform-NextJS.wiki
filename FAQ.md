# FAQ

### Does BitRecruit need a backend or API key?

No. All 48 offers live in `src/data/mockData.ts`, and filtering, sorting and paging run in the browser.

### Will setting `NEXT_PUBLIC_API_URL` connect a real API?

Not today. The variable is in `.env.example` and the workflow, but the service layer (`src/services/jobOffersService.ts`) only calls the mock dataset.

### The README mentions Zustand, React Query and react-world-flags. Where are they?

They are not dependencies in `package.json` and are not imported in `src/`. State is held in a React context (`src/providers/JobOffersContext`). The README badge also says Next.js 13.5, while `package.json` pins Next.js 16.4.2.

### Which Node version do I need?

Node 20.9 or newer, because Next.js 16.4.2 requires it. The README's "Node 18+" is out of date.

### Why does the build succeed with type errors?

`next.config.js` sets `typescript.ignoreBuildErrors: true`. Run `npx tsc --noEmit` yourself if you want a type check; there is no script for it.

### `npm run lint` or `npm start` does not work.

`lint` calls `next lint`, which Next.js 16 no longer provides. `next start` does not serve a static export (`output: "export"`); after `npm run build`, serve the `out/` folder with any static file server.

### Why do URLs end with a slash?

`next.config.js` sets `trailingSlash: true` so GitHub Pages serves `index.html` files for every route.
