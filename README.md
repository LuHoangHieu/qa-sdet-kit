# QA & SDET Mentor Kit (`qa-sdet-kit`)

> Tiếng Việt? Xem hướng dẫn chi tiết bằng tiếng Việt tại [README.vi.md](./README.vi.md).

A modular Antigravity plugin that standardizes how QA & SDET automation frameworks are built, documented, reviewed, reported, and wired into CI/CD pipelines across every machine you work on.

## What Is Inside (v2.1.0 — Full QA Lead Suite)

```text
qa-sdet-kit/
├── plugin.json
├── README.md
├── README.vi.md
├── .gitignore
└── skills/
    ├── qa-req-analyzer/
    │   ├── SKILL.md                        # Mode A (PRD/Spec) + Mode B (No-Spec) + Hybrid, 9 lenses, .req.md handoff
    │   └── references/
    │       ├── question-bank.md            # Domain probes (Auth, Checkout, CRUD, Search/TZ, CSV, Webhooks, Migration, Observability)
    │       └── no-spec-discovery.md        # Read-only safe protocol for running apps, Figma, or codebases without docs
    ├── qa-testcase-design/
    │   ├── SKILL.md                        # ISTQB v4.0 + ISO 29119-3 Traceability Matrix, Zero Truncation, Mode A/B
    │   └── references/
    │       ├── design-techniques.md        # ISTQB v4.0 BVA/EP/Decision/State criteria, Pairwise, OWASP Security
    │       └── exploratory-and-bugs.md     # SBTM Exploratory Charter & Developer-ready Bug Report blueprint
    ├── qa-strategy-and-release/
    │   ├── SKILL.md                        # Risk-Based Test Strategy, Release Go/No-Go Scorecard, Blameless Post-Mortem
    │   └── references/
    │       └── risk-and-release-gates.md   # Impact x Probability matrix, Entry/Exit criteria, Scorecard, 5-Whys template
    ├── qa-framework-mentor/
    │   ├── SKILL.md                        # Orchestrator (HARD STOP gates, No Blind Locator Guessing, .req.md/.tc.md, Audit)
    │   ├── references/
    │   │   ├── sdet-standards.md           # Locator/wait policy, runtime-aligned tsconfig, Machine Matrix, Audit
    │   │   ├── playwright-ts.md            # Playwright + TypeScript (split E2E/API projects, fixtures, ESLint v9, Allure)
    │   │   ├── cypress-ts.md               # Cypress + TypeScript (POM, cy.session, cy.intercept, ESLint v9 flat, Allure)
    │   │   ├── mobile-appium.md            # Appium 3.x + WebdriverIO (TypeScript + WDIO/BaseScreen blueprint)
    │   │   ├── api-postman-playwright.md   # Postman + Newman CLI & Playwright APIRequestContext + teardown
    │   │   └── ci-cd-pipelines.md          # GitHub Actions (sharded matrix, caching, setup-java, Allure) & Docker Jenkinsfile
    │   └── templates/
    │       ├── README.template.md          # Deterministic repo README skeleton (PowerShell + Bash)
    │       ├── AGENTS.template.md          # Repo-local AI guardrails & verification gate
    │       ├── qa-project-context.template.md # Context schema for cross-session continuity
    │       ├── package-scripts.template.json  # Standardized npm scripts & Node >=20 engines
    │       ├── .gitignore.template         # Canonical repo .gitignore blueprint
    │       ├── .env.example.template       # Unified .env placeholder variables across Web & API suites
    │       ├── .prettierrc.json            # Cross-OS formatting (LF endings)
    │       └── .nvmrc                      # Pinned Node 22 LTS baseline
    └── qa-lead-ops/
        ├── SKILL.md                        # Executive QA Metrics, 30-day Junior Onboarding, Team Checklists, Confluence/Jira Export
        └── references/
            └── metrics-and-onboarding.md   # KPI formulas, Anti-gaming rules, 4-week onboarding & export standards
```

### Design Philosophy
* **Full STLC Coverage (5 Modular Skills):** From requirement gap discovery (`.req.md`) -> Test Case & Exploratory design (`.tc.md`) -> Risk Strategy & Go/No-Go (`.strategy.md`) -> Automation & CI/CD (`qa-framework-mentor`) -> Leadership Metrics & Onboarding (`.ops.md`).
* **Zero Fabricated Metrics & Grounded Evidence:** Every skill enforces strict data grounding—read-only staging checks, no blind DOM locators, zero fabricated pass rates/bug counts, and explicit `TODO` / `<NEEDS_INPUT>` flags whenever inputs are missing.
* **Standing on proven QA standards:** Synthesizes battle-tested patterns from `microsoft/playwright-cli`, `petrkindlmann/qa-skills`, and `PramodDutta/qaskills`.
* **Strict Language Lock & Templates:** Defaults strictly to **TypeScript (`strict: true`)** for automation repos and scaffolds deterministic files from `templates/` with milestone **HARD STOP** gates.
* **Playwright HTML + Cypress Allure:** Playwright defaults to its built-in HTML Report + Trace Viewer (with optional Allure), while Cypress defaults to **Allure Report (`allure-cypress`)**.
* **Bilingual Mentor Mode (Zero Duplication):** Concise technical English core paired with Vietnamese mentorship by default (`English mode` anytime for 100% English). Generated code, repo `AGENTS.md`, and project `README.md` are always in clean professional English.

## Usage

1. Open your project folder (or QA sandbox workspace) and start a fresh conversation.
2. Trigger the skill matching your STLC stage:
   * `/qa-req-analyzer Analyze docs/openapi.yml, draw Mermaid flow, find gaps, and save .req.md`
   * `/qa-testcase-design Design BVA/EP/State test cases and exploratory charter from .agents/qa-handoff/*.req.md`
   * `/qa-strategy-and-release Build a Risk Matrix and Go/No-Go Release Readiness Scorecard for this release`
   * `/qa-framework-mentor Build a Playwright + TypeScript framework from scratch using saucedemo.com`
   * `/qa-framework-mentor Audit my current tests and suggest refactoring`
   * `/qa-lead-ops Create a weekly QA executive report or 30-day Junior QA onboarding plan`
   * Add `English mode` to any prompt if you prefer English explanations.

## Sync Across Machines (GitHub)

Once verified locally, push `qa-sdet-kit/` to a GitHub repository. On any other laptop:
* **Antigravity CLI:**
  ```bash
  agy plugin install https://github.com/<your-username>/<your-repo>
  ```
* **Manual Clone:**
  ```bash
  git clone https://github.com/<your-username>/<your-repo> ~/.gemini/config/plugins/qa-sdet-kit
  ```

## Release Milestones
* `v1.0–v1.3` — Core `qa-framework-mentor` (PW/Cypress/Appium/API/CI, deterministic `templates/`, Allure, ESLint v9) & `qa-req-analyzer` (Mode A/B/Hybrid, `.req.md` handoff)
* `v2.0` — Full 5-Skill QA Lead Suite (`qa-testcase-design`, `qa-strategy-and-release`, `qa-lead-ops`) wired end-to-end via `.agents/qa-handoff/`
* Optional future expansion: `references/performance-k6.md` inside `qa-framework-mentor` for load/performance testing
