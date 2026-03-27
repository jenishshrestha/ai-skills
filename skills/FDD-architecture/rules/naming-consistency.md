---
title: Naming Conventions
impact: MEDIUM
impactDescription: Ensures consistency across different OS and git environments.
tags: naming, consistency
---

## Naming Conventions

### Component files — PascalCase

React component files (`.tsx`) use **PascalCase**, matching the exported component name.

```
✅ DemoTablePage.tsx
✅ DataTable.tsx
✅ Button.tsx
```

### Hook files — camelCase

Hook files use **camelCase**, matching the exported hook name.

```
✅ useUserProfile.ts
✅ useDataTable.ts
✅ useMobile.ts
```

### Type files — kebab-case with `.types.ts` suffix

```
✅ demo-table.types.ts
✅ user-profile.types.ts
```

### Schema files — kebab-case with `.schema.ts` suffix

```
✅ demo-table.schema.ts
✅ auth.schema.ts
```

### All folders — kebab-case

Every folder, including those containing PascalCase component files, uses kebab-case.

```
✅ src/shared/components/ui/button/Button.tsx
✅ src/shared/components/ui/data-table/DataTable.tsx
✅ src/features/demo-table/DemoTablePage.tsx
✅ src/shared/lib/data-table/useDataTable.ts
```

### Utilities, API, and other files — kebab-case

```
✅ fetch-users.ts
✅ utils.ts
✅ client.ts
```

### Summary

| Type | Convention | Example |
|------|-----------|---------|
| Component files (`.tsx`) | PascalCase | `DemoTablePage.tsx` |
| Hook files | camelCase | `useDataTable.ts` |
| Type files | kebab-case + `.types.ts` | `demo-table.types.ts` |
| Schema files | kebab-case + `.schema.ts` | `demo-table.schema.ts` |
| All folders | kebab-case | `data-table/`, `demo-table/` |
| Utilities / API / config | kebab-case | `fetch-users.ts`, `utils.ts` |

