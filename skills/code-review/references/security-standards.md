# Frontend Security Standards

Checklist for identifying vulnerabilities in frontend React applications. This is the only review domain that code-review owns directly — architecture and styling standards live in their respective skills.

## 1. Input Sanitization & XSS Prevention

- **dangerouslySetInnerHTML**: Flag any usage. Require DOMPurify or equivalent sanitization before rendering.
- **href/src attributes**: Check for `javascript:` protocol injection via user-controlled values. Allowlist `https://` and relative paths only.
- **Template injection**: Ensure user input in JSX is auto-escaped. No raw string concatenation into HTML attributes.
- **URL parameters**: Validate and sanitize values read from `useSearchParams` or `URLSearchParams` before rendering or using in API calls.

## 2. Sensitive Data Handling

- **Storage**: PII, tokens, or credentials must not be stored in `localStorage` or `sessionStorage`. Use httpOnly cookies for auth tokens.
- **URL leakage**: Sensitive data (user IDs, emails, tokens) must not appear in URL search parameters — they leak via Referer headers, browser history, and server logs.
- **Console logging**: No `console.log(sensitiveData)` in production paths. Use environment-gated logging utilities.
- **Error boundaries**: Error messages shown to users must not expose stack traces, database schemas, or internal API structure. Catch and replace with user-friendly messages.
- **Clipboard**: Avoid programmatically copying sensitive data to clipboard without user-initiated action.

## 3. Secure Communication

- **HTTPS only**: All API endpoints must use HTTPS. Flag any hardcoded `http://` URLs.
- **CORS**: Verify that API responses include appropriate `Access-Control-Allow-Origin` headers. Flag wildcard (`*`) CORS on authenticated endpoints.
- **CSRF**: If the backend requires CSRF tokens, verify they're included in all state-changing requests (POST, PUT, DELETE).
- **CSP**: Check that Content Security Policy headers are configured. Flag inline scripts/styles that would break strict CSP. Prefer nonce-based or hash-based CSP over `unsafe-inline`.

## 4. Dependency & Supply Chain Safety

- **Audit**: Run `npm audit` / `pnpm audit` for known vulnerabilities in the dependency tree.
- **Lockfile integrity**: Ensure `package-lock.json` / `pnpm-lock.yaml` is committed and not manually edited.
- **Suspicious packages**: Flag packages with very low download counts, recent ownership transfers, or typosquatted names (e.g., `lodsah` instead of `lodash`).
- **Pinned versions**: Prefer exact versions over ranges (`^`, `~`) for production dependencies to prevent surprise upgrades.

## 5. Authentication & Authorization

- **Client-side guards are UI-only**: Route guards and conditional rendering hide UI elements but do NOT enforce access control. The server must authorize every data request independently.
- **Token handling**: JWTs should not be decoded client-side for authorization decisions. Use them only for display (e.g., showing username). Validation happens server-side.
- **Session expiry**: Verify that expired or revoked sessions redirect to login, clear local state, and cancel in-flight requests.

## 6. iframe & Embedding Security

- **Clickjacking prevention**: Verify the app sets `X-Frame-Options` or CSP `frame-ancestors` to prevent embedding by malicious sites.
- **Sandboxed iframes**: Third-party embedded content must use the `sandbox` attribute with minimal permissions (avoid `allow-same-origin` + `allow-scripts` together).
- **postMessage validation**: All `message` event listeners must validate `event.origin` against an allowlist. Never trust messages from `*`.

## 7. Client-Side Routing & State

- **Deep link exposure**: Ensure routes don't expose internal object IDs or admin paths without server-side auth verification.
- **State deserialization**: Data read from URL params, localStorage, or sessionStorage must be validated/parsed before use — don't trust previously serialized state blindly.
- **History manipulation**: Be cautious with `history.replaceState` — ensure it doesn't create states that bypass navigation guards.
