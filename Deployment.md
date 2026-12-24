# Deployment

Hosted on GitHub Pages at https://bitrecruit.dawidolko.pl.

## Workflow: `deploy.yml`

File: [.github/workflows/deploy.yml](https://github.com/dawidolko/BitRecruit-Platform-NextJS/blob/main/.github/workflows/deploy.yml)

**Triggers:** `push` to `main`, `workflow_dispatch`. No schedule.

1. **build** (Node 24, npm cache): `npm ci`, then `npm run verify` (types, lint, unit tests, build, check of the export), then uploads `out/`.
2. **deploy** publishes with `actions/deploy-pages`.

A failed check stops the deployment. No secrets and no environment variables are used.
