# Migration Guides

## From Flat Structure to FDD

1. **Identify business capabilities** — each becomes a feature
2. **Group related files** into feature folders (`components/`, `hooks/`, `types/`, `lib/`)
3. **Create `index.ts`** for each feature with public exports
4. **Update imports** to use public APIs (aliases for cross-feature, relative for intra-feature)
5. **Move truly shared code** to `src/shared/` (only if 3+ features use it)
6. **Update aliases** in `vite.config.ts` and `tsconfig.json`

## From Next.js to Vite

1. **Remove Server Component markers** — delete all `'use client'` and `'use server'` directives
2. **Update imports** — replace `next/*` imports (next/image, next/link, next/router) with Vite-compatible equivalents
3. **Replace routing** — swap Next.js file-based routing for TanStack Router
4. **Move data fetching** — replace `getServerSideProps` / Server Actions with React Query / TanStack Query
5. **Update config** — replace `next.config.js` with `vite.config.ts`
6. **Keep FDD structure** — the feature organization pattern is framework-agnostic
