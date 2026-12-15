# QA Project Context

* **Project Name:** `<PROJECT_NAME>`
* **Updated At:** `<YYYY-MM-DD>` *(use the actual current session date)*
* **Maturity Level:** `<starter | team-ready>`

## Stack & Runtime Lock
* **Automation Stack:** `<Playwright + TS | Cypress + TS | Appium 3.x + WebdriverIO TS | Postman/Newman + Playwright API>`
* **Language Lock:** `TypeScript (strict: true)` *(do not mix `.js` and `.ts` specs)*
* **Node.js Baseline:** `<v20 LTS / v22 LTS>` (`.nvmrc` pinned)
* **Primary Reporter:** `<Playwright HTML + Trace Viewer | Allure Report (allure-cypress) | Allure + Spec>`
* **CI/CD Target:** `<GitHub Actions | Jenkinsfile | Local only>`

## Target Application & Environment
* **Web / API Base URL:** `<https://...>`
* **Auth Strategy:** `<Playwright setup storageState | cy.session validate | API Bearer token | Mobile session>`
* **Browser / Device Matrix:** `<Chromium, Firefox, WebKit | Chrome Electron | Android Emulator API XX>`
* **Test Data Strategy:** `<API seeding + cleanup | Deterministic mock via intercept | Unique worker-scoped data>`

## Canonical Commands
* **Install:** `npm ci`
* **Typecheck:** `<npm run typecheck>`
* **Lint:** `<npm run lint>`
* **Run Smoke:** `<npm run test:smoke>`
* **Run Full Suite:** `<npm test>`
* **Open Report:** `<npm run report | npm run report:allure:open>`

## Completed Milestones
<!-- Mark [x] ONLY when 100% of scoped items/TCs are implemented and verified (never check off planned-only items). -->
* `[ ]` Milestone 1: Preflight & Stack Discovery
* `[ ]` Milestone 2: Initialize & Project Hygiene
* `[ ]` Milestone 3: Core Architecture & Auth/Data Strategy
* `[ ]` Milestone 4: Runnable Suites, Edge Cases & Anti-Flake Check
* `[ ]` Milestone 5: Reporting & CI/CD Pipeline
* `[ ]` Milestone 6: Final Audit & Portfolio Readiness
