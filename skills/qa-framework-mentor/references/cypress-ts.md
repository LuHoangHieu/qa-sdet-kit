# Cypress + TypeScript Framework Standard

Use this blueprint when building or auditing Cypress + TypeScript suites (E2E + Component).

## 1. Core Mental Model (Prevent Classic Bugs)

1. **Command Queue, NOT Promises:** Cypress commands (`cy.get`, `cy.click`, `cy.visit`) enqueue asynchronous commands — **NEVER use `async/await`** on `cy.*`, and **NEVER assign `const btn = cy.get(...)`** expecting an element reference. Chain commands or extract values inside `.then()`.
2. **Queries Retry, Actions Don't:** `cy.get`, `cy.find`, `cy.contains` and `.should(...)` retry until timeout. Actions (`cy.click`, `cy.type`) run once when the target is actionable.
3. **Prefer `data-testid` / `data-cy` / `cy.contains`:** Avoid brittle styling chains like `.btn.btn-primary > span`. Configure `testId` attribute conventions consistently across the repo.
4. **Network Control via `cy.intercept`:** Register `cy.intercept(...).as('alias')` **before** the action that triggers the HTTP call, then wait with `cy.wait('@alias')`. Never synchronize with `cy.wait(3000)`.

## 2. Standard Directory Layout

```text
project-root/
├── .github/workflows/
│   └── cypress.yml
├── .agents/
│   └── qa-project-context.md
├── cypress/
│   ├── e2e/
│   │   ├── smoke/
│   │   │   └── smoke.cy.ts
│   │   ├── auth/
│   │   │   └── login.cy.ts
│   │   └── checkout/
│   │       └── cart.cy.ts
│   ├── fixtures/
│   │   └── users.json
│   ├── pages/                     # Optional POM classes encapsulating cy.* chains
│   │   └── login.page.ts
│   ├── support/
│   │   ├── commands.ts            # Typed custom commands (login via cy.session, getByTestId)
│   │   ├── e2e.ts
│   │   └── index.d.ts             # Chainable TypeScript declarations
│   └── tsconfig.json              # Isolated Cypress TS config (includes ../cypress.config.ts)
├── .env.example
├── .gitignore
├── .nvmrc
├── .prettierrc.json
├── AGENTS.md
├── cypress.config.ts
├── eslint.config.mjs
├── package.json
└── README.md
```

## 3. Production `cypress.config.ts`

```typescript
import { defineConfig } from 'cypress';
import dotenv from 'dotenv';

dotenv.config();

export default defineConfig({
  e2e: {
    baseUrl: process.env.BASE_URL ?? process.env.CYPRESS_BASE_URL ?? 'https://www.saucedemo.com',
    viewportWidth: 1280,
    viewportHeight: 720,
    retries: {
      runMode: 2,
      openMode: 0,
    },
    video: false,
    screenshotOnRunFailure: true,
    setupNodeEvents(_on, config) {
      return config;
    },
  },
});
```

## 4. Custom Commands, `cy.session` & `addQuery` Rules

```typescript
// cypress/support/index.d.ts
// eslint-disable-next-line @typescript-eslint/no-namespace
declare namespace Cypress {
  interface Chainable {
    getByTestId(id: string): Chainable<JQuery<HTMLElement>>;
    loginSession(username: string, password: string): Chainable<void>;
  }
}
```

```typescript
// cypress/support/commands.ts
Cypress.Commands.add('getByTestId', (id: string) => {
  // Standard apps use `data-testid`; for SauceDemo, use `[data-test="${id}"]`.
  return cy.get(`[data-testid="${id}"]`);
});

// ALWAYS pass validate() inside cy.session() so expired sessions are not silently reused.
// Note: POST /api/login assumes an API-backed app; for static SPAs like SauceDemo, perform the UI login steps here.
Cypress.Commands.add('loginSession', (username: string, password: string) => {
  cy.session(
    [username],
    () => {
      cy.request('POST', '/api/login', { username, password })
        .its('status')
        .should('eq', 200);
    },
    {
      validate() {
        cy.request('/api/me').its('status').should('eq', 200);
      },
    }
  );
});
```

```typescript
// cypress/pages/login.page.ts — Enqueue cy.* commands cleanly without async/await
export class LoginPage {
  visit() {
    return cy.visit('/');
  }

  login(username: string, password: string) {
    cy.getByTestId('username').type(username);
    cy.getByTestId('password').type(password, { log: false });
    return cy.getByTestId('login-button').click();
  }
}
```

* **Critical `addQuery` rule:** When writing custom retryable queries via `Cypress.Commands.addQuery('name', function (arg) { ... })`, **always use `function () {}`**, NEVER an arrow function `() => {}`, because Cypress binds `this` to apply retry timeouts.
* **Cross-Origin SSO/OAuth:** Wrap cross-domain steps inside `cy.origin('https://auth.example.com', () => { ... })`. Never set `chromeWebSecurity: false` as a shortcut.

## 5. `cy.intercept` Pattern

```typescript
// Always register intercept BEFORE clicking
cy.intercept('POST', '/api/orders').as('createOrder');
cy.getByTestId('submit-order').click();
cy.wait('@createOrder').then((interception) => {
  expect(interception.response?.statusCode).to.eq(201);
});
```

## 6. Cypress Anti-Patterns, `tsconfig.json` & ESLint v9 Flat Config

* **Dedicated `cypress/tsconfig.json`:** Place `tsconfig.json` inside `cypress/` with `"types": ["cypress", "node"]`, `"module": "NodeNext"`, `"moduleResolution": "NodeNext"`, and `"include": ["**/*.ts", "../cypress.config.ts"]` so Cypress/Chai globals stay isolated, `allure-cypress/reporter` subpath exports resolve cleanly, and root `cypress.config.ts` is still typechecked.
* **No Blind Locator Guessing:** Inspect elements with Cypress App Playground (`npx cypress open`) or browser DevTools / Playwright MCP before locking selectors.

Avoid these Cypress anti-patterns:
* `cy.wait(2000)` fixed millisecond waits -> use `cy.wait('@alias')` or DOM `.should(...)`
* `async/await` with `cy.*` -> chain with `.then()`
* Conditional DOM branching (`$body.find(...).length > 0`) -> control test state deterministically via `cy.intercept` or API seeding
* Reaching into third-party payment iframes (Stripe/PayPal) -> stub payment endpoints with `cy.intercept`
* Sharing mutable variables between `it()` blocks -> set up clean per-test state in `beforeEach`

**Recommended ESLint v9 Flat Config (`eslint.config.mjs`):**
Install `npm install -D eslint @eslint/js typescript-eslint eslint-plugin-cypress` (add `eslint-plugin-chai-friendly` if you want unused-expression checks preserved around Chai chains):
```javascript
// @ts-check
import js from '@eslint/js';
import tseslint from 'typescript-eslint';
import pluginCypress from 'eslint-plugin-cypress';

export default tseslint.config(
  js.configs.recommended,
  ...tseslint.configs.recommended,
  {
    ignores: [
      'node_modules/**',
      'dist/**',
      'cypress/screenshots/**',
      'cypress/videos/**',
      'allure-results/**',
      'allure-report/**',
    ],
  },
  {
    files: ['cypress/**/*.ts', '**/*.cy.ts'],
    plugins: {
      cypress: pluginCypress,
    },
    rules: {
      ...pluginCypress.configs.recommended.rules,
      // Disable base rule on Chai property assertions like expect(x).to.be.true (or use eslint-plugin-chai-friendly)
      '@typescript-eslint/no-unused-expressions': 'off',
    },
    languageOptions: {
      globals: {
        ...pluginCypress.configs.globals.globals,
      },
    },
  },
);
```

## 7. Primary Reporting Standard: Allure Report (`allure-cypress`)

Cypress only includes terminal `spec` and XML `junit` reporters out of the box. Use **Allure Report (`allure-cypress`)** as the primary interactive HTML dashboard alongside failure screenshots/videos:
1. Install reporter + CLI:
   * **Zero-Java option (Allure 3 CLI, recommended):** `npm install -D allure-cypress allure-js-commons allure`
   * **Classic Java CLI option (Allure 2):** `npm install -D allure-cypress allure-js-commons allure-commandline` *(requires **Java 11/17+ LTS** + `JAVA_HOME`; verify with `java -version`)*
2. Register inside `setupNodeEvents(on, config)` in `cypress.config.ts`:
   ```typescript
   import { allureCypress } from 'allure-cypress/reporter';
   // inside setupNodeEvents(on, config):
   allureCypress(on, config, { resultsDir: 'allure-results' });
   return config;
   ```
   *(Note: rename `_on` back to `on` when enabling Allure.)*
3. Add `import 'allure-cypress';` to `cypress/support/e2e.ts` and keep `allure-results/` + `allure-report/` in `.gitignore`.
4. Generate & open locally:
   ```bash
   npx allure generate allure-results --clean -o allure-report
   npx allure open allure-report
   ```

## 8. Verification Commands

```bash
npx cypress verify
npx tsc -p cypress/tsconfig.json --noEmit
npx eslint .
npx prettier --check .
npx cypress run --spec "cypress/e2e/**/*.cy.ts"
```
