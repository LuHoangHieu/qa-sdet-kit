# <PROJECT_NAME>

Automated `<STACK>` test suite written in **TypeScript (`strict: true`)**.

## 1. Tech Stack & Scope
* **Framework / Runner:** `<Playwright | Cypress | Appium 3.x + WebdriverIO | Postman / Newman>`
* **Language:** TypeScript (`strict: true`)
* **Primary Reporting:** `<Playwright HTML + Trace Viewer | Allure Report (allure-cypress) | Spec + Allure>`
* **Target Under Test:** `<BASE_URL / API_BASE_URL / App Binary>`
* **CI/CD:** `<GitHub Actions (.github/workflows/...) | Jenkinsfile>`

## 2. Prerequisites
* **Node.js:** `>= 20 LTS` (recommended: `v22` via `.nvmrc`)
* **Package Manager:** `npm` (uses `npm ci` cleanly with committed `package-lock.json`)
* **Browser / Mobile / Report Runtimes:**
  * *Playwright:* Browsers installed via `npx playwright install`
  * *Cypress:* Verified binary via `npx cypress verify`
  * *Allure Report:* Use Node-native `allure` CLI (v3, no Java required) OR `allure-commandline` (requires **Java 11/17+ LTS** + `JAVA_HOME`)
  * *Appium Mobile:* **Java 11/17+**, **Android SDK (`adb`)**, and installed driver (`npx appium driver list --installed`)

## 3. Quick Start

```bash
git clone <REPO_URL>
cd <REPO_DIR>
npm ci
```

Create your local `.env` from `.env.example` (never commit `.env`):
* **macOS / Linux / Git Bash:**
  ```bash
  cp .env.example .env
  ```
* **Windows PowerShell:**
  ```powershell
  Copy-Item .env.example .env
  ```

Install framework runtime dependencies (pick matching stack):
```bash
# Playwright:
npx playwright install

# Cypress:
npx cypress verify
```

## 4. Project Structure

```text
<PROJECT_ROOT>/
├── .github/workflows/       # CI pipelines
├── .agents/                 # Project context & QA handoff docs
├── <tests-or-cypress-dir>/  # Pages/Screens, Components, Fixtures, Specs, Data
├── .env.example             # Safe env placeholder variables
├── .gitignore
├── .nvmrc
├── .prettierrc.json
├── AGENTS.md                # AI engineering guardrails for this repo
├── eslint.config.mjs
├── package.json
└── tsconfig.json
```

## 5. Running Tests

| Goal | Command |
| :--- | :--- |
| Typecheck | `npm run typecheck` |
| Lint | `npm run lint` |
| Formatting check | `npm run format:check` |
| Run full suite | `npm test` |
| Run `@smoke` subset | `npm run test:smoke` |
| Interactive UI / Headed mode | `npm run test:ui` *(Playwright)* / `npm run test:open` *(Cypress)* |

## 6. Reports & Failure Diagnostics
* **Playwright HTML Report & Trace:** `npm run report` / `npx playwright show-trace test-results/<folder>/trace.zip`
* **Allure Report:**
  ```bash
  npm run report:allure
  npm run report:allure:open
  ```
* Failure screenshots, videos, and traces live in git-ignored output directories (`playwright-report/`, `test-results/`, `cypress/screenshots/`, `cypress/videos/`, `allure-results/`, `allure-report/`).

## 7. Engineering Rules & CI/CD
All contributors and AI assistants must follow [AGENTS.md](./AGENTS.md) before opening a PR.
