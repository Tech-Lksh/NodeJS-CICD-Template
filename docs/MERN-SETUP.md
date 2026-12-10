# MERN Stack CI Setup Guide

This guide explains how to use `.github/workflows/mern-ci.yml` for full-stack JavaScript/TypeScript repositories (e.g., MongoDB, Express, React/Vite/Next.js, Node.js) with separate `frontend/` and `backend/` packages.

## Key Design Principles

- **Independent Jobs**: `frontend-ci` and `backend-ci` run in parallel with no blocking dependencies between them.
- **Framework-Agnostic**: Works with Vite, Create React App, Next.js, Express, Fastify, NestJS, etc.
- **Zero Impact on Node.js-Only Repos**: If `frontend/package.json` or `backend/package.json` is missing, that job logs a skip message and exits cleanly.

## Directory Layout

```text
your-mern-repo/
├── .github/workflows/
│   └── mern-ci.yml
├── frontend/
│   ├── package.json
│   └── package-lock.json
└── backend/
    ├── package.json
    └── package-lock.json
```

## Default Behavior

Without any extra configuration, `mern-ci.yml`:

- Looks for `frontend/package.json` and `backend/package.json`.
- Uses `npm ci` if `package-lock.json` is present (with npm caching), or `npm install` otherwise.
- Runs `npm run test --if-present`.
- Runs `npm run build --if-present`.

## Configuring Project-Specific Commands

You can customize directories, Node.js version, and commands using **GitHub Repository Variables** (**Settings -> Secrets and variables -> Actions -> Variables**):

| Variable | Default | Description |
| --- | --- | --- |
| `NODE_VERSION` | `20` | Node.js version for both jobs |
| `FRONTEND_DIR` | `frontend` | Path to frontend package |
| `FRONTEND_INSTALL_CMD` | `npm ci` (or `npm install`) | Custom frontend install command |
| `FRONTEND_TEST_CMD` | `npm run test --if-present` | Custom frontend test command (e.g., `npm test -- --watchAll=false`) |
| `FRONTEND_BUILD_CMD` | `npm run build --if-present` | Custom frontend build command (e.g., `npm run build`) |
| `BACKEND_DIR` | `backend` | Path to backend package |
| `BACKEND_INSTALL_CMD` | `npm ci` (or `npm install`) | Custom backend install command |
| `BACKEND_TEST_CMD` | `npm run test --if-present` | Custom backend test command |
| `BACKEND_BUILD_CMD` | `npm run build --if-present` | Custom backend build command (e.g., `tsc` for TypeScript) |

### Note on `package.json` Scripts

- For React / Vite / Next.js frontends, ensure `"build"` is defined in `frontend/package.json`.
- If a test script uses watch mode by default (such as Jest or Vitest), either configure a CI-safe `"test"` script (e.g. `vitest run`) or set `FRONTEND_TEST_CMD` / `BACKEND_TEST_CMD` in Repository Variables.
