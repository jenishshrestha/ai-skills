# Security Review Standards

Use these principles to identify potential vulnerabilities and ensure secure data handling in the frontend.

## 1. Input Sanitization & XSS Prevention
- **Check:** Use of `dangerouslySetInnerHTML`.
- **Check:** Raw user input being passed into attributes like `href` or `src`.
- **Action:** Ensure all dynamic content is escaped or sanitized.

## 2. Sensitive Data Handling
- **Check:** PII or credentials being stored in `localStorage` or `sessionStorage`.
- **Check:** Sensitive tokens leaked in URL search parameters.
- **Check:** console.log(sensitiveData) left in production paths.

## 3. Secure Communication
- **Check:** Non-HTTPS API endpoints.
- **Check:** Proper handling of CSRF tokens if required by the backend.
- **Check:** Error handling that leaks database schemas or server internals.

## 4. Dependency Safety
- **Check:** Use of outdated or suspicious third-party libraries.
- **Action:** Suggest `npm audit` if dependencies carry high severity risks.

## 5. Authentication & Authorization
- **Check:** Client-side only "security" checks.
- **Principle:** UI can hide/show elements, but the server must always authorize the underlying data request.
