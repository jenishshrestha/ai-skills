# Architectural Review Standards

Use these principles to evaluate the structure, maintainability, and pattern density of the code.

## 1. KISS (Keep It Simple, Stupid)
- **Check:** Is the logic easy to follow without comments?
- **Avoid:** Over-engineered state management for simple UI toggles.
- **Principle:** Prefer standard React patterns over "clever" one-liners.

## 2. DRY & Rule of Three
- **Check:** Is this logic repeated 3+ times?
- **Principle:** Don't abstract until the third use case. Early abstraction creates rigid code.

## 3. SOLID & Separation of Concerns (SRP)
- **Check:** Does the component handle data, URL sync, and UI?
- **Action:** Extract logic into custom feature hooks (e.g., `useProductListingFilters`).

## 4. YAGNI (You Ain't Gonna Need It)
- **Check:** Are there "just in case" props or optimizations?
- **Action:** Remove speculative code.

## 5. Colocation (FDD Architecture)
- **Check:** Are feature-specific types or helpers in `src/shared`?
- **Rule:** Keep local assets within the feature directory (`src/features/[feature]/*`).

## 6. Composition over Configuration
- **Check:** Are there 10+ boolean props?
- **Action:** Refactor to **Compound Components** (Root, Header, Content).

## 7. Explicit Predictability
- **Check:** Are there hidden side-effects in `useEffect`?
- **Action:** Prefer explicit event handlers and stable callback references.

## 8. A11y & ARIA
- **Check:** Keyboard focus, ARIA attributes, and accessible labels.
