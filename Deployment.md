# Deployment

Hosted on GitHub Pages at https://bitrecruit.dawidolko.pl (`CNAME` in the root and in `public/CNAME`).

## Workflow: `deploy.yml`

File: [.github/workflows/deploy.yml](https://github.com/dawidolko/BitRecruit-Platform-NextJS/blob/main/.github/workflows/deploy.yml)

**Triggers:** `push` to `main`, `workflow_dispatch`. No schedule.

**Job `build`** (ubuntu-latest, Node 20, npm cache)

1. `actions/configure-pages@v6` with `static_site_generator: next` and `enablement: true`
2. `npm ci`
3. `npm run build` with `NEXT_PUBLIC_API_URL` set from the repository variable `vars.NEXT_PUBLIC_API_URL`
4. Uploads `./out` with `actions/upload-pages-artifact@v5`

**Job `deploy`** publishes with `actions/deploy-pages@v5`. Concurrency group `pages`.

## Environment variables

| Name | Purpose |
| --- | --- |
| `NEXT_PUBLIC_API_URL` | Listed in `.env.example` and passed by the workflow from `vars.NEXT_PUBLIC_API_URL` as a URL for a job offers backend. No code in `src/` reads it at the moment. |

No secrets are used.
