# Universal Senior SDET Engineering Standards

Apply these non-negotiable standards across every framework you build or audit.

## 1. Locator Strategy & Stability Scale (0–5)

Pick the most resilient semantic selector available:

| Score | Pattern | Survives |
| :--- | :--- | :--- |
| **5** | Dedicated test attribute (`getByTestId` / `[data-testid]` / `accessibility id`) | CSS, copy/i18n, layout changes |
| **4** | Semantic role + accessible name (`getByRole('button', { name: 'Submit' })`) | CSS and DOM structure changes |
| **3** | Form label (`getByLabel('Email', { exact: true })`) | CSS changes; breaks only if label copy changes |
| **2** | Exact visible text (`getByText` / `cy.contains`) | Breaks on copy changes; ok for read-only labels |
| **1** | CSS class / attribute chain (`.btn-primary.submit`) | Fragile — breaks on styling/refactor |
| **0** | Index / deep structural XPath (`//div[3]/button[1]`, `nth-child`) | **BANNED** except verified legacy escape hatch with comment |

**Rules:**
* Prefer **Score 4 (`getByRole`)** first for web buttons/links/headings/inputs so accessibility is verified for free; use **Score 5 (`data-testid`)** when elements lack unique accessible roles/names or text varies by locale.
* Never generate dynamic/brittle selectors like `div > ul > li:nth-child(3)`.
* Always check strict-mode collisions (e.g., `'Password'` matching `'New password'` -> pass `{ exact: true }`).

## 2. Wait & Synchronization Policy

* **ZERO arbitrary sleeps:** Never use `page.waitForTimeout(ms)`, `cy.wait(ms)`, `browser.pause(ms)`, or `Thread.sleep(ms)` as synchronization.
* **No non-retrying count/text snapshots:** Never write `expect(await locator.count()).toBeGreaterThan(0)` — `.count()` is an instant snapshot that flakes before async UI renders. Use web-first auto-retrying assertions (`await expect(locator.first()).toBeVisible()` or `await expect(locator).not.toHaveCount(0)`).
* Synchronize on **state**: web-first assertions (`expect(locator).toBeVisible()`, `.should('be.visible')`), specific network responses (`waitForResponse` / `cy.wait('@alias')`), or framework explicit waits (`waitForDisplayed`).

## 3. Test Isolation & Data Independence

* Each test must run cleanly **alone, in any order, and in parallel** (`fullyParallel` / `--shard`).
* Never share mutable module-level variables (`let createdId`) across independent `test()` / `it()` blocks.
* Browser isolation does **not** isolate backend state: generate unique per-test IDs/emails using `crypto.randomUUID()` or `testInfo.parallelIndex` (never short `Math.random().toString().slice(-4)` suffixes that collide under parallel workers), and clean up created resources in fixture teardown / `afterEach`.
* **Setup & Teardown Integrity:** Assert that setup creation succeeded (`httpStatus`/`responseCode`) *before* pushing the resource to the teardown cleanup list; in inline lifecycle tests, place creation assertions *inside* `try { ... } finally { ... }` so a failed assertion still cleans up the created resource.
* Reuse auth via session caching (`storageState` / `cy.session`) instead of repeating UI login in every test — unless the test specifically tests login.

## 4. Architecture: POM, Components & Assertion Boundaries

* **Compose, do not inherit deep:** Keep `BasePage` minimal (`path`, `goto()`). Extract reusable UI pieces (tables, modals, navbars, cart badges) into **Component Objects** taking a root locator/container.
* **Assertions belong in test specs, not POM methods:** POM methods encapsulate selectors and user actions (returning locators or values). Putting `expect()` inside POM actions hides which test expectation failed in stack traces. *(If a helper exists solely as a named assertion check, prefix it unambiguously with `expect...` or `should...`.)*
* **Calibration rule:** Avoid over-engineering a huge class hierarchy for a tiny 3-test smoke starter; establish clean POM + Fixtures as soon as pages/flows repeat across tests.

## 5. Clean Code, Language Lock & Edge-Case Coverage

* **Strict Language Lock:** Default strictly to **TypeScript (`strict: true`)** for Playwright, Cypress, and Appium + WebdriverIO. Never mix `.js` and `.ts` specs in the same repo *(tooling configs such as `eslint.config.mjs` remain `.mjs`)*, and never switch languages mid-project. Record the locked language in `.agents/qa-project-context.md` and `AGENTS.md`.
* **Naming & Clean Code Conventions:**
  * Files: `kebab-case` with explicit role suffixes (`login.page.ts`, `header.component.ts`, `test.fixture.ts`, `users.data.ts`, `cart.spec.ts` / `cart.cy.ts`).
  * Classes: `PascalCase` (`LoginPage`, `HeaderComponent`). Methods/variables: `camelCase` (`submitOrder`, `cartBadge`).
  * DRY helpers: Extract repeated API payloads, auth setup, or data generators into `helpers/` or `data/`; keep test bodies concise (Arrange -> Act -> Assert).
  * No dead code: Delete unused imports, commented-out tests, or `console.log` debug leftovers before committing.
* **Edge-Case & Negative Coverage Matrix (Beyond Happy Paths):**
  Every core feature or endpoint should cover relevant scenarios from:
  * **Validation & Boundary:** empty/null fields, whitespace-only, max-length overflow, special characters.
  * **Auth & Permissions:** invalid credentials, locked/expired user, unauthorized (`401`/`403`) direct URL/API access.
  * **Error & Resilience:** server `500`/network error handling, invalid IDs (`404`), double-click / duplicate submit prevention.
  * **State & Viewport:** empty cart/list states, reload persistence, mobile/responsive viewport (if responsive web).

## 6. Suite Organization & Tagging

* Group specs by **product feature / domain** (`tests/e2e/auth/`, `tests/e2e/checkout/`, `tests/api/users/`), not by technical type alone.
* Use standard tags for selective CI execution:
  * `@smoke` — fast critical path (run on every PR)
  * `@regression` — full functional suite (merge / nightly)
  * `@api` — fast API contract/CRUD checks
  * `@quarantine` — known flaky test isolated to a non-blocking CI job with a tracked ticket and max 14-day expiry (never leave `test.skip` or `test.only` silently)

## 7. Mandatory Repo Hygiene (Every New Project)

Never finish bootstrapping a framework without these mandatory hygiene files:

### A. `.gitignore` (Stack-Pruned Starter)
Copy from [templates/.gitignore.template](../templates/.gitignore.template) and **delete unused stack entries** (e.g., remove `cypress/*`, `newman/`, `*.apk`, `*.ipa` from Playwright-only repos):
```gitignore
# Dependencies & Environment
node_modules/
.env
.env.local
.env.*.local

# Auth & Test State
.auth/
playwright/.auth/

# Reports & Debug Artifacts
test-results/
playwright-report/
blob-report/
allure-results/
allure-report/
cypress/screenshots/
cypress/videos/
cypress/downloads/
newman/
screenshots/
reports/
*.webm
*.zip

# Mobile Binaries & Logs
*.apk
*.ipa
*.log

# OS & IDE
.DS_Store
Thumbs.db
.vscode/
.idea/
```

### B. `.env.example`
Copy from [templates/.env.example.template](../templates/.env.example.template) and document every required variable with safe dummy values (never real passwords/tokens):
```dotenv
BASE_URL=https://www.saucedemo.com
API_BASE_URL=https://restful-booker.herokuapp.com
TEST_USER_EMAIL=standard_user
TEST_USER_PASSWORD=secret_sauce
API_USERNAME=admin
API_PASSWORD=password123
```

### C. `tsconfig.json` (Strict Mode, Runtime-Aligned)
Enable strict typechecking, matching `moduleResolution` to each runner's execution runtime so subpath exports work cleanly:
```json
{
  "compilerOptions": {
    "target": "ES2022",
    "lib": ["ES2022", "DOM"],
    "module": "CommonJS",
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noImplicitAny": true,
    "esModuleInterop": true,
    "resolveJsonModule": true,
    "forceConsistentCasingInFileNames": true,
    "skipLibCheck": true,
    "types": ["node"]
  },
  "include": ["**/*.ts"]
}
```
* **Playwright TS:** Use `"module": "CommonJS"` (or `"NodeNext"` if `"type": "module"` is set in `package.json`) with `"types": ["node"]`. Since Playwright strips types without type-checking, always run `npx tsc --noEmit`. Also audit for dead `export type` definitions and unused `public` POM methods (`noUnusedLocals` does not flag exported symbols).
* **Cypress TS (`cypress/tsconfig.json`):** Isolate Cypress inside `cypress/tsconfig.json` with `"types": ["cypress", "node"]`, `"module": "NodeNext"`, and `"moduleResolution": "NodeNext"` (or `"ESNext"` + `"bundler"` for Vite/Webpack apps) so subpath exports such as `allure-cypress/reporter` resolve without `TS2307`.
* **Appium + WebdriverIO TS:** Use `"module": "NodeNext"`, `"moduleResolution": "NodeNext"` (or `"ESNext"` + `"bundler"` for native ESM) and `"types": ["node", "@wdio/globals/types", "@wdio/mocha-framework", "expect-webdriverio"]`.

### D. Deterministic Scaffolding Templates (`templates/`)
Always scaffold repo files from the canonical templates in [templates/](../templates/) instead of rewriting ad-hoc structures:
* **`README.md`:** Scaffold from [README.template.md](../templates/README.template.md) (overview, Node/Java prerequisites, PowerShell + Bash Quick Start, directory tree, commands, reporting, CI/CD).
* **`AGENTS.md` (project root):** Scaffold from [AGENTS.template.md](../templates/AGENTS.template.md) (language lock, No Blind Locator Guessing, selector priority, zero sleeps, POM boundary, mandatory verification gate).
* **`.agents/qa-project-context.md`:** Scaffold from [qa-project-context.template.md](../templates/qa-project-context.template.md) (stack, URLs, auth strategy, maturity level, canonical commands, milestone checklist).
* **`package.json` scripts & formatting:** Align scripts/engines to [package-scripts.template.json](../templates/package-scripts.template.json), copy [.prettierrc.json](../templates/.prettierrc.json) (`"endOfLine": "lf"` prevents Windows CRLF noise), and copy [.nvmrc](../templates/.nvmrc) (`22`).

### E. Machine Version Matrix & Cross-Platform Compatibility (Windows / macOS / Linux)
* **Node.js Baseline:** Pin **Node `>= 20 LTS`** (`22` in `.nvmrc`, `"engines": { "node": ">=20.0.0" }` in `package.json`).
* **Allure CLI Runtime Choice:**
  * Install Node-native **Allure 3 CLI** (`npm install -D allure`) when you want **zero Java dependency** (`npx allure generate allure-results --clean -o allure-report`).
  * If using classic **`allure-commandline`** (Allure 2), **Java 11/17+ LTS** + `JAVA_HOME` is mandatory on local machines and CI runners.
* **Appium Android Mobile:** Requires **Java 11/17+ LTS**, **Android SDK Platform-Tools (`adb`)**, and installed driver (`npx appium driver list --installed`).
* **Cross-Platform Commands:** Never assume POSIX-only commands (`cp`, `rm -rf`, `grep`, `&&`) in user instructions without noting Windows PowerShell equivalents (`Copy-Item`, `Remove-Item -Recurse -Force`, `Select-String`, `;`).

## 8. Mode B: Audit & Code Review Checklist

When reviewing existing tests, check all 7 dimensions and report as `[Severity: High | Medium | Low] File:Line — Issue — Why it matters — Concrete Fix`:

1. **Locator Stability:** Index XPath / deep CSS chains / un-exact ambiguous labels (`Score 0–1`), `.nth()` on form controls, or unverified selectors guessed without DOM inspection.
2. **Wait & Flakiness:** `waitForTimeout`, `cy.wait(ms)`, `sleep`, `networkidle` reliance, `force: true`, non-retrying `expect(await loc.count()).toBeGreaterThan(0)`.
3. **Test Isolation:** Shared mutable state across tests, missing cleanup, missing per-worker uniqueness (`Math.random()` short suffixes), setup/create assertions outside `try/finally`.
4. **Design & Boundaries:** Assertions buried inside POMs, bloated God Page Objects, duplicated UI login instead of `storageState`/`cy.session`, `async/await` misuse in Cypress, dead exports/methods.
5. **Config & Security:** Hardcoded credentials/tokens, unpruned `.gitignore` or missing `.env`/`.auth/` entries, missing `forbidOnly: !!process.env.CI`, committed `test.only` / `.skip` without ticket, `??` on env vars.
6. **Coverage & Diagnostic Value:** Happy-path-only API tests (missing 4xx/error checks), weak assertions (`toBeTruthy()`, `length > 0` without keyword match), unasserted UI options, missing trace/screenshot on failure.
7. **CI/CD & Repo Readiness:** GitHub Actions `if:` referencing step-level `env:`, missing `steps.test.outcome != 'skipped'` on Allure/artifact steps, `README.md` <-> `package.json` script mismatch, `<REPO_URL>` / `file:///` / `C:\Users\` leaks, stale `Updated At` or open `CLR-*` / `Docs <-> Code` drift.

**Required Verification Before Marking Done:**
* Typecheck passes (`npx tsc --noEmit` or `npx tsc -p cypress/tsconfig.json --noEmit`)
* Linter & formatting check pass (`npx eslint ...` and `npx prettier --check .`)
* Test discovery parses cleanly (`--list` or `cypress verify`)
* Anti-flake check passes on new/modified specs (`--repeat-each=3` in Playwright or repeated Cypress run)
