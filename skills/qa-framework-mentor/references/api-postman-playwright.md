# API Testing Standard (Postman / Newman & Playwright API)

Use this blueprint for standalone API test suites or hybrid API + UI testing.

## 1. Core API Testing Principles

1. **Test contracts, not internals:** Assert HTTP status codes, response headers, response schemas, and documented error behavior — never only `status === 200` or `toHaveProperty` spot-checks.
2. **Happy paths + Error paths:** Every tested endpoint needs valid cases **and** failure cases (`400` malformed input, `401/403` unauthorized/forbidden, `404` missing resource, `422` validation errors).
3. **Zero hardcoded tokens:** Acquire auth tokens dynamically in setup/fixtures and store credentials in `.env` (git-ignored).
4. **Clean up created test data:** Every `POST` test that mutates state should delete its record in teardown or use isolated per-test identifiers.
5. **Unconditional header assertions:** Always assert `content-type` (and `cache-control` / rate-limit headers where applicable) directly — never hide header checks inside an `if (...)` branch that might be skipped. When wrapping `APIRequestContext` or a custom `parseApiResponse()`, always expose `headers: Record<string, string>` on the parsed result.
6. **Dual-status & semantic assertions:**
   * For APIs returning `HTTP 200` with an embedded `responseCode` in the JSON body, always assert **both** `httpStatus` and `responseCode`.
   * For search/filter endpoints, never stop at `items.length > 0` (false green if the endpoint returns an unfiltered default list) — verify returned items actually match the search keyword.
   * Validate helpers/schemas across the **entire array** (`.every()` / `z.array(...)`), not just `items[0]`.
7. **Strict payload types, anchored parsers & strict schemas:**
   * Client methods accepting partial/negative payloads should use `Partial<T> | Record<string, string | undefined>` (union, not `&`, so typed interfaces without index signatures stay assignable) and strip `undefined` keys before sending `form`/`data`.
   * Currency/value parsers must use anchored regexes (`^...$`) to reject negative numbers or noisy text (e.g. `"-500"`, `"Buy 2 Free"`).
   * Avoid `.passthrough()` on Zod schemas where strict contract validation is expected.

---

## 2. Path A: Postman + Newman CLI

### Project Layout
```text
project-root/
├── .github/workflows/
│   └── api-newman.yml
├── collections/
│   └── restful-booker.postman_collection.json
├── environments/
│   └── dev.postman_environment.json   # Safe template values only; pass secrets via --env-var
├── newman/                            # Git-ignored HTML/JUnit reports
├── .env.example
├── .gitignore
├── .nvmrc
├── .prettierrc.json
├── AGENTS.md
├── package.json                       # Scripts wrapping newman commands
└── README.md
```

### Standard `pm.test()` Assertion Checklist
Every key request should verify:
```javascript
pm.test('Status code is 200', () => {
  pm.response.to.have.status(200);
});

pm.test('Content-Type is JSON', () => {
  pm.expect(pm.response.headers.get('Content-Type')).to.include('application/json');
});

pm.test('Response time < 1500ms', () => {
  pm.expect(pm.response.responseTime).to.be.below(1500);
});

pm.test('Body matches expected fields and types', () => {
  const body = pm.response.json();
  pm.expect(body).to.be.an('object');
  pm.expect(body.bookingid).to.be.a('number');
  // Chain ID for subsequent GET / PUT / DELETE requests
  pm.environment.set('bookingId', body.bookingid);
});
```

### Running via Newman CLI
```bash
npx newman run collections/restful-booker.postman_collection.json \
  -e environments/dev.postman_environment.json \
  --reporters cli,junit \
  --reporter-junit-export newman/results.xml
```
*(Optional rich HTML report: install `newman-reporter-htmlextra` and append `,htmlextra --reporter-htmlextra-export newman/report.html`.)*

---

## 3. Path B: Playwright `APIRequestContext` (TypeScript)

Ideal when using Playwright as a unified Web + API framework (shares cookies/auth cleanly and requires no extra HTTP library).

### Recommended Layout
```text
tests/
├── api/
│   ├── auth.spec.ts
│   └── bookings-crud.spec.ts
├── clients/
│   ├── base-api.client.ts
│   └── bookings-api.client.ts
├── models/
│   └── booking.model.ts           # TypeScript interfaces + Zod schema (if installed)
└── fixtures/
    └── api.fixture.ts             # Pre-authenticated APIRequestContext + auto-dispose
```

### Authenticated Fixture, Teardown & Contract Assertion Example
```typescript
// tests/fixtures/api.fixture.ts
// Note: Consider { scope: 'worker' } on auth token setup in large suites to avoid hitting auth rate limits per test.
import { test as base, request, type APIRequestContext } from '@playwright/test';

export const test = base.extend<{ authApi: APIRequestContext }>({
  authApi: async ({ baseURL }, use) => {
    const apiBaseURL = process.env.API_BASE_URL || baseURL;
    const loginCtx = await request.newContext({ baseURL: apiBaseURL });
    const res = await loginCtx.post('/auth', {
      data: {
        username: process.env.API_USERNAME!,
        password: process.env.API_PASSWORD!,
      },
    });
    if (!res.ok()) {
      throw new Error(`API auth failed with HTTP ${res.status()}`);
    }
    const { token } = (await res.json()) as { token?: string };
    if (!token) {
      throw new Error('API auth response did not include a token');
    }
    await loginCtx.dispose();

    const ctx = await request.newContext({
      baseURL: apiBaseURL,
      extraHTTPHeaders: {
        Accept: 'application/json',
        // Standard REST APIs use: Authorization: `Bearer ${token}`
        // Restful-Booker specifically uses Cookie authentication:
        Cookie: `token=${token}`,
      },
    });
    await use(ctx);
    await ctx.dispose();
  },
});

export { expect } from '@playwright/test';
```

```typescript
// Teardown pattern inside a mutating spec (wrap create + assertions inside try/finally so failed assertions still clean up):
test('create and delete booking @api', async ({ authApi }) => {
  let bookingId: number | undefined;
  try {
    const createRes = await authApi.post('/booking', { data: { /* payload */ } });
    expect(createRes.status()).toBe(200);
    bookingId = (await createRes.json()).bookingid;
    // Assert response body and run subsequent lifecycle steps inside try { ... }
  } finally {
    if (bookingId) {
      await authApi.delete(`/booking/${bookingId}`);
    }
  }
});
```

* **Fixture credential-mutation rule:** If a teardown fixture tracks created users by `{ email, password }` for cleanup, verify creation succeeded *before* pushing to the cleanup list — and if a test updates the user's `password` or `email`, update the tracker or handle cleanup inside the test so teardown does not fail with `404`.
* **Schema Validation:** Prefer `zod` (`schema.safeParse(body)`) or `ajv` when installed; otherwise write a shared helper asserting the exact key set and field `typeof` values so missing or silently renamed fields fail immediately.
* **Hybrid UI + API Pattern:** Seed prerequisites via API (`request.post(...)`) -> assert/test the UI journey -> delete created records via API in fixture teardown.

### Verification
```bash
npx tsc --noEmit
npx eslint .
npx prettier --check .
npx playwright test tests/api/ --repeat-each=3
```
