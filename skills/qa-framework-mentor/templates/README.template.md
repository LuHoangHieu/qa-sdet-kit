# <PROJECT_NAME>

Automated `<STACK>` test suite written in **TypeScript (`strict: true`)**.

## 1. Tech Stack & Scope
* **Framework / Runner:** `<Playwright | Cypress | Appium 3.x + WebdriverIO | Postman / Newman>`
* **Language:** TypeScript (`strict: true`)
* **Primary Reporting:** `<Playwright HTML + Trace Viewer | Allure Report (allure-cypress) | Spec + Allure>`
* **Target Under Test:** `<BASE_URL / API_BASE_URL / App Binary>`
* **CI/CD:** `<GitHub Actions (.github/workflows/...) | Jenkinsfile>`

### Architecture Highlights
* `<Key architectural decision, e.g., 3-layer POM + Fixtures / Dual-status API parser / Zod contract validation>`

### Environment Variables
| Variable | Purpose | Default |
| :--- | :--- | :--- |
| `<BASE_URL / API_BASE_URL>` | `<Target application or API base URL>` | `<default>` |

## 2. Prerequisites
* **Node.js:** `>= 20 LTS` (recommended: `v22` via `.nvmrc`)
* **Package Manager:** `npm` (uses `npm ci` cleanly with committed `package-lock.json`)
* **Browser / Mobile / Report Runtimes:**
  * *Playwright:* Browsers installed via `npx playwright install chromium` *(or `npx playwright install` when cross-browser is enabled)*
  * *Cypress:* Verified binary via `npx cypress verify`
  * *Allure Report:* Use Node-native `allure` CLI (v3, no Java required) OR `allure-commandline` (requires **Java 11/17+ LTS** + `JAVA_HOME`)
  * *Appium Mobile:* **Java 11/17+**, **Android SDK (`adb`)**, and installed driver (`npx appium driver list --installed`)

## 3. Quick Start

```bash
git clone <REPO_URL> # Replace <REPO_URL> with your real GitHub URL before pushing
cd <REPO_DIR>
npm ci
```

<!-- Optional: Keep this subsection ONLY if the target app must be cloned/started locally (e.g., localhost:4200); delete it for public URLs -->
### Target App Setup (Local Target Only)
1. Clone and start the target application before running tests (e.g., `http://localhost:4200`).
2. Verify the target URL is reachable before running `npm test`.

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
# Playwright (starter chromium-only; use `npx playwright install` if cross-browser is enabled):
npx playwright install chromium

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
| Auto-format | `npm run format` |
| List discovered tests | `npm run test:list` *(Playwright)* |
| Run full suite | `npm test` |
| Run `@smoke` subset | `npm run test:smoke` |
| Run headed mode | `npm run test:headed` *(Playwright)* |
| Interactive UI / Runner | `npm run test:ui` *(Playwright)* / `npm run test:open` *(Cypress)* |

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
<!-- Portfolio Cleanup: Before publishing to a public GitHub portfolio, consider summarizing .agents/ into docs/ if you prefer a cleaner repo root. -->
