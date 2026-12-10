# NodeJS-CICD-Template

[![Node.js CI](https://github.com/Tech-Lksh/NodeJS-CICD-Template/actions/workflows/node-ci.yml/badge.svg)](https://github.com/Tech-Lksh/NodeJS-CICD-Template/actions/workflows/node-ci.yml)

A reusable, production-ready **GitHub Actions CI/CD template repository** for **Node.js** and **MERN stack** applications, with optional automated deployment to **Render** via Deploy Hooks.

---

## 1. Project Overview

This repository provides a clean starting point for automating testing, building, and deployment using GitHub Actions. It includes:

- A **reusable Node.js CI workflow** (`workflow_call`) with configurable Node.js version, working directory, npm caching, test execution, and optional build step.
- A **Node.js CI + Render CD pipeline** that runs tests on pushes and pull requests to `main`, and deploys to Render only after tests pass on `main`.
- An **independent MERN Stack CI workflow** supporting separate `frontend/` and `backend/` packages without breaking standard Node.js-only repositories.
- A working **Express 5 starter API** (`app.js`, `server.js`) with automated integration tests (`test/app.test.js`) using Node's built-in test runner (`node --test`).

---

## 2. CI/CD Architecture

- **CI (Continuous Integration)**: Runs automatically on every `push` to `main` and every `pull_request` targeting `main`.
- **CD (Continuous Deployment)**: Runs **only** on `push` to `main` after the `ci` job succeeds. Pull requests never trigger deployment. If `RENDER_DEPLOY_HOOK_URL` is not configured, deployment is safely skipped.

### Node.js CI/CD Pipeline Diagram

```mermaid
flowchart LR
    A["Push or PR to main"] --> B["node-ci.yml"]
    B --> C["reusable-node-ci.yml\n(Checkout, Node 20, npm ci, npm test)"]
    C -->|Tests Fail| D["Pipeline Fails\n(No Deploy)"]
    C -->|Tests Pass on PR| E["PR Check Passed\n(No Deploy)"]
    C -->|Tests Pass on main push| F["render-deploy.yml"]
    F -->|Secret Set| G["POST RENDER_DEPLOY_HOOK_URL\n(Render Deploys)"]
    F -->|Secret Missing| H["Safely Skipped\n(Exit 0)"]
```

### MERN Stack CI Pipeline Diagram

```mermaid
flowchart TD
    A["Push or PR to main"] --> B["mern-ci.yml"]
    B --> D["detect\n(Auto-detect frontend/client/web/app\nand backend/server/api)"]
    D -->|Neither found or invalid override| E["Fail with Clear Error"]
    D -->|Frontend detected| C1["frontend-ci\n(Install, Test, Build)"]
    D -->|Backend detected| C2["backend-ci\n(Install, Test, Build)"]
```

---

## 3. Technologies Used

- **Runtime**: Node.js (20+)
- **Framework**: Express (`^5.3.0`)
- **Testing**: Node.js built-in test runner (`node --test`) & `node:assert`
- **CI/CD**: GitHub Actions (`actions/checkout@v5`, `actions/setup-node@v5`, `workflow_call`)
- **Hosting / CD**: Render Web Service + Render Deploy Hook

---

## 4. Repository Structure

```text
NodeJS-CICD-Template/
│
├── .github/
│   └── workflows/
│       ├── reusable-node-ci.yml   # Reusable workflow_call Node.js CI
│       ├── node-ci.yml            # Main Node.js CI + Render CD trigger
│       ├── mern-ci.yml            # Independent Frontend & Backend CI
│       └── render-deploy.yml      # Reusable Render Deploy Hook CD
│
├── backend/
│   └── README.md                  # Instructions for MERN backend placement
│
├── frontend/
│   └── README.md                  # Instructions for MERN frontend placement
│
├── test/
│   └── app.test.js                # Express API integration tests
│
├── docs/
│   ├── NODEJS-SETUP.md            # Single-package Node.js setup guide
│   ├── MERN-SETUP.md              # MERN stack CI configuration guide
│   └── RENDER-DEPLOYMENT.md       # Render Deploy Hook & secret setup
│
├── app.js                         # Express app routes (/ and /health)
├── server.js                      # HTTP server entrypoint
├── package.json                   # Project metadata and scripts
├── package-lock.json              # Locked dependency tree
├── .gitignore                     # Ignores node_modules, .env, builds, logs
└── README.md                      # Project documentation
```

---

## 5. How CI Works

1. **`reusable-node-ci.yml`** defines a `workflow_call` pipeline accepting:
   - `node-version` (default: `"20"`)
   - `working-directory` (default: `"."`)
   - `install-command` (default: `"npm ci"`)
   - `test-command` (default: `"npm test"`)
   - `build-command` (default: `""`, skipped when empty)
   - `cache-dependency-path` (defaults to `<working-directory>/package-lock.json`)
2. **`node-ci.yml`** triggers on `push` and `pull_request` to `main` (plus `workflow_dispatch`), calls `reusable-node-ci.yml`, and gates `deploy` behind `needs: ci`.
3. **`mern-ci.yml`** runs a `detect` job that automatically locates frontend (`frontend/`, `client/`, `web/`, `app/`) and backend (`backend/`, `server/`, `api/`) directories containing `package.json` (or validates explicit `FRONTEND_DIR` / `BACKEND_DIR` overrides), then runs `frontend-ci` and `backend-ci` in parallel for each detected directory.

---

## 6. How CD Works

`render-deploy.yml` is called by `node-ci.yml` only when:
- `needs: ci` has succeeded, **and**
- `github.event_name == 'push' && github.ref == 'refs/heads/main'`

It reads `RENDER_DEPLOY_HOOK_URL` from GitHub Secrets via `env`:
- **Secret configured**: Sends an HTTP `POST` request using `curl --fail --show-error --silent --output /dev/null --max-time 30`.
- **Secret missing**: Logs a notice and exits with status `0`, keeping CI green.

---

## 7. How to Use This Repository as a GitHub Template

### Enabling Template Repository (Maintainer Step)

1. Open the repository on GitHub (`Tech-Lksh/NodeJS-CICD-Template`).
2. Go to **Settings -> General**.
3. Check **Template repository**.

### Creating a New Repository from This Template

1. Click **Use this template -> Create a new repository** on GitHub.
2. Choose your owner, repository name, and visibility.
3. Click **Create repository**.

### What Is Copied Automatically vs. Configured Separately

- **Copied automatically**: All files, workflows (`.github/workflows/*`), docs, starter app (`app.js`, `server.js`), tests (`test/app.test.js`), `.gitignore`, and `package.json`.
- **NOT copied automatically**:
  - **GitHub Secrets** (such as `RENDER_DEPLOY_HOOK_URL`) — must be added manually in the new repository.
  - **GitHub Repository Variables** (such as `NODE_VERSION` or MERN custom commands).
  - **Branch protection rules** and **Render service connections**.
- **Project-specific settings to update**:
  - `name`, `description`, `author`, and `scripts` in `package.json` (run `npm install` afterward to update `package-lock.json`).
  - Status badge URL in `README.md` to match your new `<owner>/<repo>`.

> [!IMPORTANT]
> GitHub Template Repositories perform a one-time copy of files when creating a new repository. **Future updates pushed to `NodeJS-CICD-Template` do not automatically synchronize** to repositories created from it.

---

## 8. How to Create a New Node.js Repository

1. Create a new repository from this template using **Use this template**.
2. Clone your new repository and install dependencies locally:
   ```bash
   git clone https://github.com/<your-username>/<your-repo>.git
   cd <your-repo>
   npm ci
   npm test
   ```
3. Build your application in `app.js` / `server.js` and add tests in `test/`.
4. Push to `main` — GitHub Actions will automatically run `.github/workflows/node-ci.yml`.

See [docs/NODEJS-SETUP.md](docs/NODEJS-SETUP.md) for customization options.

---

## 9. How to Configure a New MERN Repository

1. Place your frontend app in `frontend/`, `client/`, `web/`, or `app/` (with `package.json` and optionally `package-lock.json`).
2. Place your backend app in `backend/`, `server/`, or `api/` (with `package.json` and optionally `package-lock.json`).
3. Ensure your `package.json` files define `test` and `build` scripts as needed.
4. Optionally configure **GitHub Repository Variables** (`FRONTEND_DIR`, `FRONTEND_TEST_CMD`, `FRONTEND_BUILD_CMD`, `BACKEND_DIR`, `BACKEND_TEST_CMD`, `BACKEND_BUILD_CMD`, `NODE_VERSION`) to override automatic detection or default commands without editing workflow YAML.
   - Note: In Node.js-only repositories (root `package.json` with no MERN subdirectories), `node-ci.yml` runs your CI/CD and `mern-ci.yml` safely skips on `push`/`pull_request` (while manual `workflow_dispatch` on `mern-ci.yml` fails with a clear error if no MERN directory is found).

See [docs/MERN-SETUP.md](docs/MERN-SETUP.md) for the full variable reference.

---

## 10. How to Configure Render

1. Create a **New Web Service** on [Render](https://render.com/) connected to your repository.
2. Set **Build Command** to `npm install` (or `npm ci`) and **Start Command** to `npm start`.
3. Under **Settings -> Build & Deploy**, set **Auto-Deploy** to **Off** so deployments only happen after GitHub Actions tests pass.
4. Copy the **Deploy Hook** URL from **Settings -> Build & Deploy -> Deploy Hook**.

See [docs/RENDER-DEPLOYMENT.md](docs/RENDER-DEPLOYMENT.md) for details.

---

## 11. How to Add GitHub Secrets

1. In your GitHub repository, go to **Settings -> Secrets and variables -> Actions**.
2. Under the **Secrets** tab, click **New repository secret**.
3. Name: `RENDER_DEPLOY_HOOK_URL`
4. Value: Paste your Render Deploy Hook URL.
5. Click **Add secret**.

---

## 12. Troubleshooting Failed Workflows

| Symptom | Likely Cause | Fix |
| --- | --- | --- |
| `npm ci` fails with lockfile mismatch | `package.json` was edited without updating `package-lock.json` | Run `npm install` locally and commit the updated `package-lock.json` |
| `setup-node` fails to find `package-lock.json` | Lockfile is missing or untracked | Generate and commit `package-lock.json` |
| `npm test` fails in CI | Failing assertion or missing test env var | Run `npm test` locally; fix failing tests or provide non-secret test defaults |
| Deployment skipped on `main` push | `RENDER_DEPLOY_HOOK_URL` secret not set | Add `RENDER_DEPLOY_HOOK_URL` in **Settings -> Secrets and variables -> Actions** |
| `curl` returns HTTP 4xx/5xx on deploy | Invalid or rotated Render Deploy Hook URL | Regenerate the Deploy Hook in Render and update the GitHub Secret |
| `node_modules/` appears in git diff | `node_modules` was committed before `.gitignore` | Run `git rm -r --cached node_modules` and commit |

---

## 13. Contribution Guidelines

1. Fork the repository and create a feature branch from `main`.
2. Keep workflows modular, least-privilege (`permissions: contents: read`), and free of hardcoded secrets.
3. Ensure `npm test` passes locally before opening a pull request.
4. Open a pull request targeting `main` and verify all GitHub Actions checks pass.
