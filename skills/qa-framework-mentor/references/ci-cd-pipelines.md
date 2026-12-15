# CI/CD Pipeline Standard (GitHub Actions & Jenkins)

Use these templates when wiring QA suites into CI/CD pipelines.

## 1. Fast-Feedback CI Strategy

* **Every Push / PR:** Typecheck (`tsc --noEmit`), Lint (`eslint`), and fast `@smoke` / API suite.
* **Merge to Main / Nightly / Public Targets:** Full `@regression` suite across browser matrix + non-blocking `@quarantine` job. When testing external public sites (e.g. `automationexercise.com`), include `workflow_dispatch` / `schedule` triggers and note `503`/rate-limit burst risks on push/PR CI.
* **Mandatory Guardrails:**
  1. Set `concurrency` (`cancel-in-progress: true`) so superseded pushes don't waste runner minutes.
  2. Set `timeout-minutes` on every job so hung browsers don't stall runners.
  3. Always upload reports/traces/screenshots on `if: ${{ !cancelled() }}` (or `if: failure()` for `test-results/`) with explicit `retention-days` and `if-no-files-found: ignore` when a file may not exist on early static-check failures.
  4. **GitHub Actions `if:` vs Step-Level `env:` Trap:** `if:` expressions evaluate **before** step-level `env:`. Never reference a step-level `env.X` inside that same step's `if:` — put `HAS_BASE_URL` in **job-level** `env:` (or check `vars.*` / prior step `outputs.*`).
  5. **Local Target App in CI:** When CI must clone and boot a local target app (only if `BASE_URL` is not provided), pin a commit/tag (never unpinned `--depth 1` of moving `main` without reason), never swallow `npm ci` errors with `|| npm install`, and wait on the healthcheck URL before running tests.
  6. Never hardcode credentials — reference `${{ secrets.X }}` (GitHub) or `credentials(...)` (Jenkins).
  7. **Pinned GitHub Action Versions (No Downgrades):** Always use Node 24-compatible action tags (`actions/checkout@v6`, `actions/setup-node@v6`, `actions/cache@v5`, `actions/upload-artifact@v7`, `actions/download-artifact@v7`, `actions/setup-java@v6`, `cypress-io/github-action@v7`) — NEVER downgrade to `@v3` or `@v4` from memory (which triggers Node 20 deprecation annotations).

---

## 2. GitHub Actions: Playwright Starter & Sharded Matrix

### Option A: Clean Starter (Small / Medium Suites)
```yaml
name: Playwright Tests

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

concurrency:
  group: pw-${{ github.ref }}
  cancel-in-progress: true

jobs:
  e2e:
    timeout-minutes: 20
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with:
          node-version: 22
          cache: npm

      - run: npm ci
      - run: npx tsc --noEmit
      - run: npx eslint .
      - run: npx prettier --check .

      - name: Cache Playwright browsers
        id: pw-cache
        uses: actions/cache@v5
        with:
          path: ~/.cache/ms-playwright
          key: pw-${{ runner.os }}-${{ hashFiles('package-lock.json') }}

      - name: Install Playwright browsers
        if: steps.pw-cache.outputs.cache-hit != 'true'
        run: npx playwright install --with-deps chromium
      - name: Install OS browser deps on cache hit
        if: steps.pw-cache.outputs.cache-hit == 'true'
        run: npx playwright install-deps chromium

      - name: Run Playwright tests
        id: test
        env:
          BASE_URL: ${{ secrets.BASE_URL }}
        run: npx playwright test --project=chromium

      - name: Upload Playwright report
        uses: actions/upload-artifact@v7
        if: ${{ !cancelled() && steps.test.outcome != 'skipped' }}
        with:
          name: playwright-report
          path: playwright-report/
          if-no-files-found: ignore
          retention-days: 14

      - name: Upload failure traces and screenshots
        uses: actions/upload-artifact@v7
        if: ${{ failure() && steps.test.outcome != 'skipped' }}
        with:
          name: test-results
          path: test-results/
          if-no-files-found: ignore
          retention-days: 7
```

### Option B: Sharded Matrix + Merged Report + Quarantine (Growing/Established Teams)
When running `--shard=${{ matrix.shard }}/4`:
1. Add `fail-fast: false` to the matrix job so one failing shard does not cancel remaining shards, and pass `PLAYWRIGHT_SHARDED: 'true'` in `env` so `playwright.config.ts` emits `blob` reports instead of `html` per shard:
   ```yaml
   e2e:
     timeout-minutes: 20
     runs-on: ubuntu-latest
     strategy:
       fail-fast: false
       matrix:
         shard: [1, 2, 3, 4]
     steps:
       - uses: actions/checkout@v6
       - uses: actions/setup-node@v6
         with: { node-version: 22, cache: npm }
       - run: npm ci
       - run: npx playwright install --with-deps chromium
       - env:
           BASE_URL: ${{ secrets.BASE_URL }}
           PLAYWRIGHT_SHARDED: 'true'
         run: npx playwright test --shard=${{ matrix.shard }}/4 --grep-invert @quarantine
       - uses: actions/upload-artifact@v7
         if: ${{ !cancelled() }}
         with:
           name: blob-report-${{ matrix.shard }}
           path: blob-report/
           retention-days: 7
   ```
2. Run `@quarantine` in a separate non-blocking job with `continue-on-error: true`.
3. Merge shard reports in a downstream `merge-reports` job (`needs: [e2e]`, `if: ${{ !cancelled() }}`):
   ```yaml
   - uses: actions/download-artifact@v7
     with:
       pattern: blob-report-*
       path: all-blob-reports
       merge-multiple: true
   - run: npx playwright merge-reports --reporter=html ./all-blob-reports
   ```

---

## 3. GitHub Actions: Cypress & Postman/Newman

* **Cypress (`cypress-io/github-action@v7`):**
  ```yaml
  - uses: actions/checkout@v6
  - uses: cypress-io/github-action@v7
    with:
      browser: chrome
  - uses: actions/upload-artifact@v7
    if: failure()
    with:
      name: cypress-artifacts
      path: |
        cypress/screenshots
        cypress/videos
      retention-days: 14
  ```
* **Postman / Newman** (requires `newman` in `devDependencies`):
  ```yaml
  - uses: actions/checkout@v6
  - uses: actions/setup-node@v6
    with:
      node-version: 22
      cache: npm
  - run: npm ci
  - run: npx newman run collections/restful-booker.postman_collection.json -e environments/dev.postman_environment.json --reporters cli,junit --reporter-junit-export newman/results.xml
  - uses: actions/upload-artifact@v7
    if: ${{ !cancelled() }}
    with:
      name: newman-report
      path: newman/
      retention-days: 14
  ```

---

## 4. Jenkins (`Jenkinsfile` Declarative Template)

Useful for enterprise teams hosting Jenkins (free open-source, runs locally via Docker for practice):

```groovy
// Use the official Playwright Docker image matching your package.json Playwright version
// so non-root Jenkins agents do not fail running `playwright install --with-deps` via sudo.
pipeline {
  agent {
    docker {
      image 'mcr.microsoft.com/playwright:v1.50.0-noble'
      args '--ipc=host --init'
    }
  }

  options {
    timeout(time: 30, unit: 'MINUTES')
    disableConcurrentBuilds()
  }

  environment {
    CI = 'true'
    BASE_URL = credentials('qa-base-url') // Jenkins Secret Text credential ID
  }

  stages {
    stage('Install & Static Checks') {
      steps {
        sh 'npm ci'
        sh 'npx tsc --noEmit'
        sh 'npx eslint .'
        sh 'npx prettier --check .'
      }
    }
    stage('E2E Tests') {
      steps {
        // Because playwright.config.ts checks GITHUB_ACTIONS (not CI) before enabling the 'github' reporter,
        // Jenkins console output stays free of ::error GitHub annotations.
        sh 'npx playwright test --grep-invert @quarantine'
      }
    }
  }

  post {
    always {
      junit allowEmptyResults: true, testResults: 'test-results/junit.xml'
      archiveArtifacts artifacts: 'playwright-report/**,test-results/**', allowEmptyArchive: true
    }
  }
}
```

## 5. Optional Allure Report in CI (GitHub Actions & Jenkins)

* **GitHub Actions:** When `allure-playwright` or `allure-cypress` is enabled:
  1. If using Java-based `allure-commandline` (Allure 2) instead of Node-native `allure` (Allure 3), add `- uses: actions/setup-java@v6` (`distribution: 'temurin'`, `java-version: '17'`) before generating reports.
  2. Give the test step `id: test` and run tests (produces `allure-results/`).
  3. Run `npx allure generate allure-results --clean -o allure-report` with `if: ${{ !cancelled() && steps.test.outcome != 'skipped' }}` (prevents Allure from failing when `typecheck`/`lint` fails before tests even run).
  4. Upload `allure-report/` via `actions/upload-artifact@v7` (`retention-days: 14`, `if: ${{ !cancelled() && steps.test.outcome != 'skipped' }}`) or publish to GitHub Pages. Also upload `test-results/` on `if: ${{ failure() && steps.test.outcome != 'skipped' }}` (`if-no-files-found: ignore`) when `junit` / traces are enabled.
* **Jenkins:** Install the **Allure Jenkins Plugin** and add inside `post { always { ... } }`:
  `allure includeProperties: false, jdk: '', results: [[path: 'allure-results']]`
