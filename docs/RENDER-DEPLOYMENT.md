# Render Continuous Deployment Guide

This repository uses **Render Deploy Hooks** triggered by GitHub Actions (`.github/workflows/render-deploy.yml`) after CI passes on `main`.

## Safety Guarantees

- **CI Gate**: Deployment runs only after the `ci` job succeeds (`needs: ci`).
- **Branch Protection**: Deployment runs only on `push` to `main` (`github.event_name == 'push' && github.ref == 'refs/heads/main'`). Pull requests never deploy.
- **Optional by Design**: If `RENDER_DEPLOY_HOOK_URL` is not set in GitHub Secrets, the deployment step is safely skipped with exit code `0`.
- **Secret Protection**: The hook URL is passed via `env` (`${{ secrets.RENDER_DEPLOY_HOOK_URL }}`), never hardcoded, and `curl` output is silenced (`--output /dev/null --silent --show-error --fail --max-time 30`) so the URL is never exposed in logs.

## Setup Steps

### 1. Create a Web Service on Render

1. Sign in to [Render](https://render.com/) and create a **New Web Service**.
2. Connect your GitHub repository.
3. Configure build and start settings:
   - **Build Command**: `npm install` (or `npm ci`)
   - **Start Command**: `npm start`
4. Disable Render's **Auto-Deploy** if you want deployments controlled strictly by GitHub Actions after tests pass:
   - Go to **Settings -> Build & Deploy -> Auto-Deploy** and set it to **Off**.

### 2. Copy Your Render Deploy Hook URL

1. In your Render service, go to **Settings -> Build & Deploy -> Deploy Hook**.
2. Copy the generated webhook URL.

### 3. Add `RENDER_DEPLOY_HOOK_URL` to GitHub Secrets

1. Open your GitHub repository.
2. Navigate to **Settings -> Secrets and variables -> Actions -> Secrets**.
3. Click **New repository secret**.
4. Name: `RENDER_DEPLOY_HOOK_URL`
5. Value: Paste your Render Deploy Hook URL.
6. Click **Add secret**.

## Troubleshooting

- **Deployment skipped**: Verify the secret name is spelled exactly `RENDER_DEPLOY_HOOK_URL` and is added under **Actions secrets** (not Dependabot or Environment secrets unless using environments).
- **HTTP 4xx/5xx from `curl`**: Confirm the Render Deploy Hook URL is still valid and has not been regenerated in Render.
