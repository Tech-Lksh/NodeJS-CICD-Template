# Node.js CI/CD Setup Guide

This guide explains how to use this template for a standard single-package Node.js / Express application.

## Included Starter Application

- `app.js`: Express 5 application exposing `GET /` and `GET /health`.
- `server.js`: HTTP server entrypoint reading `process.env.PORT || 5000`.
- `test/app.test.js`: Integration tests using Node.js built-in `node:test` and `node:assert`.
- `package.json`: Defines `start` (`node server.js`) and `test` (`node --test`).

## How `node-ci.yml` Works

`.github/workflows/node-ci.yml` runs on:

- `push` to `main`
- `pull_request` targeting `main`
- Manual `workflow_dispatch`

It calls two reusable workflows:

1. **`.github/workflows/reusable-node-ci.yml`**:
   - Checks out the repository.
   - Sets up Node.js `20` with npm caching.
   - Runs `npm ci` and `npm test`.
2. **`.github/workflows/render-deploy.yml`**:
   - Runs **only** if `ci` succeeds **and** the event is a `push` to `main`.
   - Pull requests never trigger deployment.
   - Triggers `RENDER_DEPLOY_HOOK_URL` if configured, or safely skips deployment if the secret is missing.

## Customizing for Your Project

Edit `.github/workflows/node-ci.yml` to change inputs passed to `reusable-node-ci.yml`:

```yaml
jobs:
  ci:
    uses: ./.github/workflows/reusable-node-ci.yml
    with:
      node-version: "22"        # Change Node.js version
      working-directory: "."    # Change if package.json is in a subfolder
      install-command: "npm ci"
      test-command: "npm test"
      build-command: "npm run build" # Optional build step
```

## Running Locally

```bash
npm ci
npm test
npm start
```
