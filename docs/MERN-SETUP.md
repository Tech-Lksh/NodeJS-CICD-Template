# MERN Stack CI Setup Guide

This guide explains how to use `.github/workflows/mern-ci.yml` for full-stack JavaScript/TypeScript repositories (e.g., MongoDB, Express, React/Vite/Next.js, Node.js) with separate `frontend/` and `backend/` packages.

## Key Design Principles

- **Automatic Folder Detection**: A dedicated `detect` job automatically locates your frontend and backend directories without requiring manual configuration.
- **Independent Jobs**: `frontend-ci` and `backend-ci` depend on `detect` and then run in parallel with no blocking dependencies between them.
- **Framework-Agnostic**: Works with Vite, Create React App, Next.js, Express, Fastify, NestJS, etc.
- **Fail-Fast Validation**: If no valid frontend or backend directory containing `package.json` is found (or if an explicit override is invalid), `detect` fails with a clear error message.

## Automatic Folder Detection Priority

When `FRONTEND_DIR` or `BACKEND_DIR` is not set, `mern-ci.yml` checks for the first existing directory containing `package.json`:

- **Frontend candidates (in priority order)**: `frontend/`, `client/`, `web/`, `app/`
- **Backend candidates (in priority order)**: `backend/`, `server/`, `api/`

> Note: A directory is only selected if it exists **and** contains a `package.json` file. Repository root (`.`) is never selected as a MERN frontend/backend directory.

## Directory Layout

```text
your-mern-repo/
├── .github/workflows/
│   └── mern-ci.yml
├── frontend/          # or client/, web/, app/
│   ├── package.json
│   └── package-lock.json
└── backend/           # or server/, api/
    ├── package.json
    └── package-lock.json
```

## Default Behavior

Without any extra configuration, `mern-ci.yml`:

- Automatically detects frontend and backend directories and exports them via `detect` job outputs.
- Uses `npm ci` if `package-lock.json` is present (with npm caching on that exact lockfile), or `npm install` otherwise.
- Runs `npm test --if-present`.
- Runs `npm run build --if-present`.

## Configuring Project-Specific Directories and Commands

You can override automatic folder detection, Node.js version, and commands using **GitHub Repository Variables** (**Settings -> Secrets and variables -> Actions -> Variables**):

| Variable | Default | Description |
| --- | --- | --- |
| `NODE_VERSION` | `20` | Node.js version for both jobs |
| `FRONTEND_DIR` | Auto-detected (`frontend/`, `client/`, `web/`, `app/`) | Explicit frontend directory (must exist and contain `package.json`, or `detect` fails) |
| `FRONTEND_INSTALL_CMD` | `npm ci` (or `npm install`) | Custom frontend install command |
| `FRONTEND_TEST_CMD` | `npm test --if-present` | Custom frontend test command (e.g., `npm test -- --watchAll=false`) |
| `FRONTEND_BUILD_CMD` | `npm run build --if-present` | Custom frontend build command (e.g., `npm run build`) |
| `BACKEND_DIR` | Auto-detected (`backend/`, `server/`, `api/`) | Explicit backend directory (must exist and contain `package.json`, or `detect` fails) |
| `BACKEND_INSTALL_CMD` | `npm ci` (or `npm install`) | Custom backend install command |
| `BACKEND_TEST_CMD` | `npm test --if-present` | Custom backend test command |
| `BACKEND_BUILD_CMD` | `npm run build --if-present` | Custom backend build command (e.g., `tsc` for TypeScript) |

### Note on `package.json` Scripts

- For React / Vite / Next.js frontends, ensure `"build"` is defined in `frontend/package.json`.
- If a test script uses watch mode by default (such as Jest or Vitest), either configure a CI-safe `"test"` script (e.g. `vitest run`) or set `FRONTEND_TEST_CMD` / `BACKEND_TEST_CMD` in Repository Variables.
