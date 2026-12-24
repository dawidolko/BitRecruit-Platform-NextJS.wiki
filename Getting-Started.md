# Getting Started

## Prerequisites

- Node.js 20.9 or newer. The README says Node 18+, but the installed Next.js 16.4.2 requires `>=20.9.0`; the deploy workflow uses Node 20.
- npm

## Clone and install

```bash
git clone https://github.com/dawidolko/BitRecruit-Platform-NextJS.git
cd BitRecruit-Platform-NextJS
npm install
```

## Commands

From [package.json](https://github.com/dawidolko/BitRecruit-Platform-NextJS/blob/main/package.json):

```bash
npm run dev     # next dev, http://localhost:3000
npm run build   # next build, static export into out/
npm run start   # next start
npm run lint    # next lint
```

There are no tests in the repo. See the [[FAQ]] about `start` and `lint`.

## Configuration

`.env.example` lists `NEXT_PUBLIC_API_URL`, but nothing in `src/` reads it today; the app always uses the built-in dataset. You do not need a `.env` file to run it.
