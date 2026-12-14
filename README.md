# Restaurant Notes

A React app for saving and reviewing restaurant visits.

## Tech Stack

- **React 19** with TypeScript
- **Vite** — build tool and dev server
- **TanStack Router** — client-side routing
- **Zustand** — client state management
- **Firebase** — authentication
- **SCSS Modules** — component styles
- **Jest** + **React Testing Library** — unit tests
- **pnpm** — package manager

## Prerequisites

- **Node.js 24** — the version is pinned in `.nvmrc` (CI reads it too), so `nvm use` picks it up.
- **pnpm 12** — see [pnpm.io/installation](https://pnpm.io/installation), for example:

  ```bash
  npm install -g pnpm@latest-12
  ```

  The exact pnpm version is pinned in the `packageManager` field of `package.json`. If your installed pnpm is a different version, pnpm downloads and runs the pinned one for you.

## Getting Started

Install dependencies:

```bash
pnpm install
```

Set up environment variables by creating a `.env` file at the project root:

```env
VITE_FIREBASE_API_KEY=
VITE_FIREBASE_AUTH_DOMAIN=
VITE_FIREBASE_PROJECT_ID=
VITE_FIREBASE_APP_ID=
```

Run the development server:

```bash
pnpm dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

## Scripts

| Command | Description |
| --- | --- |
| `pnpm dev` | Start the Vite dev server |
| `pnpm build` | Build for production |
| `pnpm preview` | Preview the production build locally |
| `pnpm typecheck` | Type-check with `tsc` |
| `pnpm lint` | Run ESLint |
| `pnpm validate` | Type-check, then lint |
| `pnpm test` | Run tests |
| `pnpm test:watch` | Run tests in watch mode |

## Package Management

This project uses pnpm, not npm or Yarn. Only commit `pnpm-lock.yaml`; don't add a `package-lock.json` or `yarn.lock`.

| Task | Command |
| --- | --- |
| Add a dependency | `pnpm add <package>` |
| Add a dev dependency | `pnpm add -D <package>` |
| Remove a dependency | `pnpm remove <package>` |
| Update dependencies within their ranges | `pnpm update` |
| List outdated dependencies | `pnpm outdated` |
| Check for vulnerabilities | `pnpm audit` |

Some differences from npm:

- **Imports must be declared.** pnpm doesn't flatten `node_modules`, so code (including config files such as `eslint.config.mjs`) can only import packages listed in `package.json`. If something fails with `Cannot find package`, add it with `pnpm add -D <package>` rather than relying on it being installed as a dependency of something else.
- **Install scripts need approval.** pnpm only runs a dependency's `install`/`postinstall` scripts when it is approved in the `allowBuilds` list in `pnpm-workspace.yaml`. If an install stops with `ERR_PNPM_IGNORED_BUILDS`, check what the script does, then add the package to `allowBuilds` with `true` (run it) or `false` (skip it).
- **CI uses a frozen lockfile.** CI runs `pnpm install --frozen-lockfile`, which fails if `pnpm-lock.yaml` doesn't match `package.json`. Run `pnpm install` locally and commit the updated lockfile with any dependency change.
