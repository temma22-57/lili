# Lili

Lili is a production-oriented full-stack TypeScript monorepo. It is organized around separate deployable applications and shared packages so frontend, backend, and domain code can evolve without collapsing into a single app folder.

## Requirements

- Node.js 24 LTS
- pnpm 10 or newer

Use the repository Node version with:

```sh
nvm use
```

## Setup

Install dependencies from the repository root:

```sh
pnpm install
```

Copy the example environment file before running local services:

```sh
cp .env.example .env
```

## Scripts

Run scripts from the repository root:

```sh
pnpm dev
pnpm build
pnpm typecheck
```

Each command delegates to workspace packages with matching scripts.

## Architecture

```text
apps/
  api/       NestJS backend application
  web/       Next.js frontend application
packages/
  shared/    Shared TypeScript contracts and utilities
```

### `apps/api`

The API app owns server-side application concerns: HTTP endpoints, application modules, persistence integration, background work, and backend configuration. It can depend on shared packages, but shared packages should not depend on apps.

### `apps/web`

The web app owns the browser-facing product experience. It should call backend APIs through explicit contracts and keep framework-specific UI code inside the app boundary.

### `packages/shared`

Shared code belongs here when it is intentionally used by more than one workspace. Keep this package focused on contracts, validation helpers, and framework-agnostic utilities.

## Workspace Policy

- Put deployable applications in `apps/`.
- Put reusable libraries in `packages/`.
- Keep package names under the `@lili/*` scope.
- Add new tooling only when a workspace script actually uses it.
- Keep environment-specific values out of source control; update `.env.example` when adding required configuration.
