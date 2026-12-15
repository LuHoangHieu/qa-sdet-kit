# Playwright + TypeScript Framework Standard

Use this blueprint when building or auditing Playwright + TypeScript suites (Web E2E + API).

## 1. Standard Directory Layout

```text
project-root/
├── .github/workflows/
│   └── playwright.yml
├── .agents/
│   └── qa-project-context.md
├── tests/
│   ├── fixtures/
│   │   ├── test.fixture.ts        # Injects Page Objects & domain helpers
│   │   └── api.fixture.ts         # Pre-authenticated APIRequestContext
│   ├── pages/
│   │   ├── base.page.ts
│   │   ├── login.page.ts
│   │   └── components/            # Reusable fragments taking root Locator
│   │       └── header.component.ts
│   ├── e2e/
│   │   ├── auth.setup.ts          # Writes .auth/user.json storageState
│   │   ├── auth/
│   │   │   └── login.spec.ts
│   │   └── checkout/
│   │       └── cart.spec.ts
│   ├── api/
│   │   └── health.spec.ts
│   └── data/
│       └── users.data.ts
├── .auth/                         # Git-ignored storageState
├── .env.example
├── .gitignore
├── .nvmrc
├── .prettierrc.json
├── AGENTS.md
├── eslint.config.mjs              # With eslint-plugin-playwright
├── package.json
├── playwright.config.ts
├── README.md
└── tsconfig.json
```

## 2. Production `playwright.config.ts`

```typescript
import { defineConfig, devices, type ReporterDescription } from '@playwright/test';
import dotenv from 'dotenv';

dotenv.config({ quiet: true });

const isCI = !!process.env.CI;
const isGitHubActions = !!process.env.GITHUB_ACTIONS;
const isSharded = process.env.PLAYWRIGHT_SHARDED === 'true';
const baseURL = process.env.BASE_URL || 'https://www.saucedemo.com';
const apiBaseURL = process.env.API_BASE_URL || 'https://restful-booker.herokuapp.com';

const ciReporters: ReporterDescription[] = [
  ...(isSharded
    ? [['blob'] as const]
    : [['html', { open: 'never' }] as const, ['junit', { outputFile: 'test-results/junit.xml' }] as const]),
  ...(isGitHubActions ? [['github'] as const] : []),
];

export default defineConfig({
  testDir: './tests',
  testMatch: '**/*.spec.ts',
  fullyParallel: true,
  forbidOnly: isCI,
  retries: isCI ? 2 : 0,
  // 1 worker on CI avoids CPU throttling on 2-vCPU runners; raise or use --shard once tests scale.
  workers: isCI ? 1 : undefined,
  reporter: isCI ? ciReporters : [['html', { open: 'on-failure' }], ['list']],
  use: {
    baseURL,
    // testIdAttribute: 'data-test', // Enable when targeting apps like SauceDemo that use data-test
    trace: isCI ? 'on-first-retry' : 'retain-on-failure',
    screenshot: 'only-on-failure',
    video: isCI ? 'on-first-retry' : 'off',
    navigationTimeout: 30_000,
    // Keep actionTimeout unset globally unless a specific widget requires it;
    // per-action timeouts avoid masking genuinely slow auto-waits.
  },
  projects: [
    { name: 'setup', testMatch: /auth\.setup\.ts/ },
    {
      name: 'chromium',
      testIgnore: /api\//,
      use: {
        ...devices['Desktop Chrome'],
        // Never hardcode channel: 'chrome' — default to bundled Chromium so every clone works out of the box.
        channel: process.env.PLAYWRIGHT_CHANNEL || undefined,
        storageState: '.auth/user.json',
      },
      dependencies: ['setup'],
    },
    {
      name: 'api',
      testMatch: /api\/.*\.spec\.ts/,
      use: { baseURL: apiBaseURL },
    },
    // Add 'firefox' and 'webkit' as the suite matures for cross-browser CI coverage.
  ],
});
```

* **Note for `starter` / login-focused tests:** If the suite does not use a `setup` project yet, omit the `setup` project and `storageState: '.auth/user.json'` (Playwright fails if `.auth/user.json` does not exist yet). Put login specs in an unauthenticated project with `storageState: { cookies: [], origins: [] }` so they test real login flows cleanly.

## 3. Page Object, Component & Fixture Pattern

```typescript
// tests/pages/base.page.ts
import { type Page } from '@playwright/test';

export abstract class BasePage {
  constructor(protected readonly page: Page) {}
  abstract readonly path: string;

  async goto(): Promise<void> {
    await this.page.goto(this.path, { waitUntil: 'domcontentloaded' });
  }
}
```

```typescript
// tests/pages/components/header.component.ts
import { type Locator } from '@playwright/test';

export class HeaderComponent {
  readonly cartLink: Locator;
  readonly cartBadge: Locator;

  constructor(private readonly root: Locator) {
    // SauceDemo uses `data-test` (set testIdAttribute: 'data-test' in config); standard apps use `data-testid`.
    this.cartLink = root.getByTestId('shopping-cart-link');
    this.cartBadge = root.getByTestId('shopping-cart-badge');
  }
}
```

```typescript
// tests/fixtures/test.fixture.ts
import { test as base } from '@playwright/test';
import { LoginPage } from '../pages/login.page';

type Pages = {
  loginPage: LoginPage;
};

export const test = base.extend<Pages>({
  loginPage: async ({ page }, use) => {
    await use(new LoginPage(page));
  },
});

export { expect } from '@playwright/test';
```

* **Assertion rule:** Keep `expect(...)` calls inside `*.spec.ts`, NOT inside Page Object action methods. Use `test.step('...', async () => { ... })` to make Trace Viewer timelines readable.
* **Assert Every Configured Option (Anti False-Green):** Whenever a test configures multiple UI options (e.g., `position: 'bottom-left'` and `type: 'success'`), assert every configured property rather than leaving options unverified.
* **UI Component Libraries (Nebular / MUI / AntD):** Never use `.locator('...').nth(0)` / `.nth(1)` for form controls or un-exact `{ hasText: value }` substring matches on options/checkboxes; scope by parent label/field or use exact regex / `getByRole('option', { name: value, exact: true })`.
* **Native dialog rule (`alert` / `confirm` / `prompt`):** Start `const dialogPromise = this.page.waitForEvent('dialog')` before triggering `const clickPromise = btn.click()`, `await dialogPromise`, call `dialog.accept()` / `dialog.dismiss()`, and `await clickPromise` afterwards (never `Promise.all([dialogPromise, clickPromise])`, which deadlocks because `click()` blocks until the dialog closes; keep branching in a private helper outside `test.step` to avoid `playwright/no-conditional-in-test`).
* **Middle QA Portfolio Patterns (When Ready Beyond Starter):** Demonstrate **Network Interception / Mocking** (`await page.route('**/api/...', route => route.fulfill(...))` or `page.waitForResponse(...)` for error/empty-state UI tests) and **Cross-Browser Coverage** (`firefox` / `webkit` projects in `playwright.config.ts`).

## 4. Playwright-Specific Do / Don't List

| Never Do | Do Instead |
| :--- | :--- |
| `await page.waitForTimeout(2000)` | `await expect(locator).toBeVisible()` or `page.waitForResponse(...)` |
| `await page.waitForLoadState('networkidle')` | Wait for the actual visible UI landmark or specific API response |
| `await page.click('#submit')` | `await page.getByRole('button', { name: 'Submit' }).click()` |
| `page.getByLabel('Password')` when `"New password"` exists | `page.getByLabel('Password', { exact: true })` |
| `locator.click({ force: true })` | Fix the blocking overlay or wait for actionability |
| `page.locator('//div[3]/button[1]')` | `getByRole` > `getByLabel` > `getByTestId` |
| `expect(await locator.count()).toBe(5)` (non-retrying) | `await expect(locator).toHaveCount(5)` (web-first auto-retry) |
| Commit `test.only` or `await page.pause()` | Enable `forbidOnly: !!process.env.CI` & ESLint `no-page-pause` |

## 5. Recommended ESLint v9 Flat Config (`eslint.config.mjs`)

Install `eslint @eslint/js typescript-eslint eslint-plugin-playwright` and scope Playwright lint rules to test files:
```javascript
// @ts-check
import js from '@eslint/js';
import tseslint from 'typescript-eslint';
import playwright from 'eslint-plugin-playwright';

export default tseslint.config(
  js.configs.recommended,
  ...tseslint.configs.recommended,
  {
    ignores: ['node_modules/**', 'dist/**', 'playwright-report/**', 'test-results/**', 'allure-results/**', 'allure-report/**'],
  },
  {
    ...playwright.configs['flat/recommended'],
    files: ['tests/**/*.ts', '**/*.spec.ts'],
    rules: {
      ...playwright.configs['flat/recommended'].rules,
      'playwright/no-wait-for-timeout': 'error',
      'playwright/no-force-option': 'error',
      'playwright/no-element-handle': 'error',
      'playwright/no-page-pause': 'error',
      'playwright/no-focused-test': 'error',
      'playwright/prefer-web-first-assertions': 'error',
    },
  }
);
```

## 6. Optional Allure Report (`allure-playwright`)

Playwright ships with an excellent built-in **HTML Report + Trace Viewer**. Add **Allure Report** when teams want historical trend charts, severity tags, or unified dashboards across multiple runners:
1. Install reporter + CLI:
   * **Zero-Java option (Allure 3 CLI, recommended):** `npm install -D allure-playwright allure-js-commons allure`
   * **Classic Java CLI option (Allure 2):** `npm install -D allure-playwright allure-js-commons allure-commandline` *(requires **Java 11/17+ LTS** + `JAVA_HOME`)*
2. Add `['allure-playwright', { outputFolder: 'allure-results', detail: true, suiteTitle: true }]` inside `reporter` in `playwright.config.ts` (keep `['html', { open: 'never' }]` too).
3. Ensure `allure-results/` and `allure-report/` are in `.gitignore`.
4. Generate & view locally:
   ```bash
   npx allure generate allure-results --clean -o allure-report
   npx allure open allure-report
   ```

## 7. DOM Inspection & Verification Commands

* **No Blind Locator Guessing:** Always inspect the target DOM via Playwright MCP, `npx playwright codegen <BASE_URL>`, or browser DevTools before finalizing Page Object locators.

```bash
npx tsc --noEmit
npx eslint .
npx prettier --check .
npx playwright test --list
npx playwright test --grep @smoke
npx playwright test tests/e2e/auth/login.spec.ts --repeat-each=3
npx playwright show-trace test-results/<folder>/trace.zip
```
