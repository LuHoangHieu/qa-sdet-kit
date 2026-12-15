# Project QA Automation Guardrails (`<PROJECT_NAME>`)

Every contributor and AI agent working in this repository MUST follow these rules strictly.

## 1. Stack & Language Lock
* **Stack:** `<Playwright + TypeScript | Cypress + TypeScript | Appium 3.x + WebdriverIO TS>`
* **Language Lock:** Write all specs, page/screen objects, fixtures, and helpers in **TypeScript (`strict: true`)**. Never mix plain `.js` test specs into `.ts` suites *(tooling configs such as `eslint.config.mjs` stay `.mjs`)*.
* **Context Source:** Read `.agents/qa-project-context.md` and any matching `.agents/qa-handoff/*.req.md` before modifying architecture, auth strategy, test cases, or CI workflows.

## 2. Preflight & No Blind Locator Guessing
* **NEVER guess selectors from memory.** Before writing or editing a locator, inspect the live DOM/accessibility tree using Playwright MCP, `npx playwright codegen`, browser DevTools, Appium Inspector, or user-provided HTML/UI snippets.
* If live UI access is blocked or unavailable, mark unverified locators explicitly as `TODO(verify-dom)` and ask the user before claiming the test works.

## 3. Core SDET Standards
* **Locator Priority:**
  * *Web:* `getByRole` (with `{ name, exact: true }` when ambiguous) > `getByLabel` > `getByTestId` / `[data-testid]` > stable semantic CSS > XPath (last resort only; zero auto-generated index XPaths).
  * *Mobile:* Accessibility ID (`~id`) > Android `UiSelector` / iOS Predicate String > XPath (last resort).
* **Zero Fixed Sleeps:** Never use `page.waitForTimeout(...)`, `cy.wait(ms)`, `browser.pause(...)`, or `sleep()`. Wait on auto-retrying assertions, `waitForResponse` / `cy.wait('@alias')`, or explicit element state.
* **No Test Shortcuts:** Never rely on `waitForLoadState('networkidle')`, `{ force: true }` (unless fixing a verified pointer-events edge case with a comment), `test.only`, or `it.only`.
* **POM / Screen Architecture:**
  * Locators and reusable user actions stay inside Page/Screen/Component objects.
  * Expected business assertions stay inside test specs (`*.spec.ts` / `*.cy.ts`). Keep `Page/Screen` assertion methods minimal and avoid hidden assertions that mask test intent.
* **Isolation & Auth Reuse:**
  * Every test must be independent and safe under parallel execution (`fullyParallel` / worker-unique test emails, SKUs, timestamps, or API seeding).
  * Authenticate once via `storageState` setup project (Playwright) or `cy.session(..., { validate })` (Cypress); never repeat full UI login in every spec.
* **Secrets & Clean Git:**
  * Read credentials and URLs exclusively from `process.env` / Cypress `env` backed by local `.env` (never commit `.env`, `.auth/`, tokens, APKs, or generated reports).
  * Keep edits local for user review — NEVER run `git commit` or `git push` automatically unless explicitly requested by the user.

## 4. Verification Gate (Mandatory Before Reporting Done)
Run and verify all applicable checks before concluding:
1. `<TYPECHECK_CMD>` (e.g., `npm run typecheck`)
2. `<LINT_CMD>` (e.g., `npm run lint`)
3. `<FORMAT_CHECK_CMD>` (e.g., `npm run format:check`)
4. `<DISCOVERY_OR_VERIFY_CMD>` (e.g., `npx playwright test --list` or `npx cypress verify`)
5. `<ANTI_FLAKE_CMD>` for new/edited tests (e.g., `npx playwright test <spec> --repeat-each=3`)
