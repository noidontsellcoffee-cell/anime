# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.

## Artifacts

### Anime Browser (`artifacts/anime-browser`)
- **Type**: react-vite web app
- **Preview path**: `/`
- **Description**: Anime discovery app powered by the Jikan API (MyAnimeList public API). 
- **Features**:
  - Filter by genre, rating, year, score range, and sort order
  - Browse anime one at a time with Next/Prev navigation
  - Displays poster, title, synopsis, genres, rating, year, episodes, studio info
  - Characters section with portraits and roles
  - Smooth animated card transitions
- **Data source**: Jikan API (https://api.jikan.moe/v4) — no API key required
