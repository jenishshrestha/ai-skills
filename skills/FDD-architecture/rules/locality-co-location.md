---
title: Feature Co-location
impact: CRITICAL
impactDescription: Eliminates directory searching and reduces mental overhead.
tags: architecture, organization, fdd
---

## Feature Co-location

Keep all feature-specific code (components, hooks, API contracts, styles, **tests**) inside the feature's directory. Treat every feature as a self-contained "mini-app."

### Standard feature subfolders

| Folder | Purpose | Example files |
|--------|---------|---------------|
| `api/` | API contracts, endpoint configs, fetch functions, query hooks | `users-table.config.ts`, `get-user.ts` |
| `components/` | React components scoped to this feature | `UserCard.tsx`, `ProfileForm.tsx` |
| `hooks/` | Non-API hooks (UI state, form logic) | `useProfileForm.ts` |
| `lib/` | Pure utility helpers, formatters, column definitions | `columns.tsx`, `format-name.ts` |
| `types/` | Feature-specific types (or use `feature-name.types.ts` at root) | `index.ts` |

### Two-tier API principle

- **Shared** (`src/shared/lib/api/client.ts`) — raw HTTP client, interceptors, auth token injection. This is infrastructure.
- **Feature** (`src/features/X/api/`) — endpoint-specific configs, fetch functions, query options. This is feature logic that talks to a server.

**Incorrect (Scattered files):**

```
src/
  components/
    FeedbackList.tsx
  hooks/
    useFeedback.ts
  api/
    feedback-api.ts            ← don't use a global api/ folder for feature code
  tests/
    feedback-actions.test.ts   ← don't use a global tests/ folder
  features/
    feedback/
      page.tsx
```

**Correct (Co-located):**

```
src/
  features/
    feedback/
      api/
        feedback-table.config.ts
      components/
        FeedbackList.tsx
      hooks/
        useFeedback.ts
      lib/
        columns.tsx
      feedback.types.ts
      FeedbackPage.tsx
      feedback.test.tsx        ← test lives next to the code it verifies
      index.ts
```

See also: `api-boundary`, `naming-consistency`.

