# QA Lead KPIs, 30-Day Onboarding & Doc Export Standards

---

## 1. Core Executive QA Metrics (Meaningful Only — Zero Vanity Stats)

| Metric | Formula | What It Actually Tells Leadership | Healthy Signal |
| :--- | :--- | :--- | :--- |
| **Defect Escape Rate** | `Prod Bugs / (QA Found + Prod Bugs) × 100%` | Effectiveness of Shift-Left + CI gates | Trending down (`< 5%` critical escapes) |
| **Defect Removal Efficiency (DRE)** | `Pre-Release Bugs / Total Bugs × 100%` | Share of defects caught before production | `>= 90–95%` |
| **Automation Flake Rate** | `Flaky CI Runs (pass on retry) / Total CI Runs × 100%` | Trustworthiness of the automation suite | `< 2%` (`@quarantine` kept near zero) |
| **CI Feedback Time** | `Median minutes from PR open -> @smoke + @api result` | Developer velocity vs QA bottleneck | `< 10–15 min` on PRs |
| **Defect Fix Cycle Time (MTTR)** | `Median hours/days from Bug Reported -> Verified Fixed` | Dev + QA turnaround speed on P0/P1 issues | Within SLA (`< 24h` for P0/P1) |

### Anti-Gaming Guardrails (Never Violate)
* **Never measure individual QA performance by bug count** (encourages splitting 1 bug into 5 trivial tickets or adversarial Dev/QA friction).
* **Never measure automation success by raw test count or UI code coverage %** without checking **Flake Rate** and assertion quality (`qa-framework-mentor` audit).

### Weekly / Sprint Executive Summary Template
```markdown
## QA Executive Quality Update — <SPRINT / PERIOD>

* **Overall Quality Pulse:** `GREEN (On Track) | AMBER (Risks Active) | RED (Blocked)`
* **Key Metrics:** Escape Rate: `<X% | NEEDS_INPUT>` · CI `@smoke` Pass: `<X% | NEEDS_INPUT>` · Flake Rate: `<X% | NEEDS_INPUT>` · Open P0/P1: `<N | NEEDS_INPUT>`
* **Top Wins This Period:** ...
* **Top Risks / Blockers (Need PM/Eng Action):** ...
* **Next Period Focus:** ...
```

---

## 2. 30-Day Junior QA Onboarding & Mentorship Roadmap

Tailor week targets to the team's active stack (`.agents/qa-project-context.md`):

* **Week 1 — Product, Environments & Shift-Left Basics:**
  * Set up local dev/QA environments, DB/API tools (Postman/DevTools), and test accounts cleanly.
  * Shadow 1 feature with `/qa-req-analyzer` -> deliver at least **3 Clear Req questions** in Three Amigos.
* **Week 2 — Systematic Test Design & Crisp Bug Reports:**
  * Apply BVA, EP, Decision Table, and Exploratory Charters (`/qa-testcase-design`).
  * Log reproducible defects with HTTP logs/screenshots/traces; pass first **Peer TC Review**.
* **Week 3 — Automation & CI Fundamentals (`qa-framework-mentor`):**
  * Fix or add 2–3 `@smoke`/`@api` specs in TypeScript following Page Objects, `getByRole`/`getByTestId`, and zero `waitForTimeout`.
  * Pass `tsc --noEmit`, `eslint`, `prettier --check`, and `--repeat-each=3` in PR.
* **Week 4 — Feature Ownership (Graduation Check):**
  * Independently own end-to-end QA for 1 small/medium ticket: Req clarification -> Test Design -> Bug verification -> Sign-off summary.
  * **Graduation Criteria:** Zero ungrounded/flaky PRs, reproducible bug reports without Dev clarification loops, understands CI failure traces.

---

## 3. Team Peer-Review Quick Gates

* **Three Amigos Ready Check:** Acceptance Criteria testable? `CLR-*` `[Blocker]` items closed? Test data/mocks ready?
* **Test Case PR Gate:** Traces to `REQ`/`CLR`? Uses BVA/EP/State instead of copy-paste happy paths? Validations/auth tested at `@unit`/`@api` where cheaper?
* **Automation PR Gate:** Zero `waitForTimeout`/`cy.wait(ms)`/`test.only`/hardcoded secrets? Assertions in specs (not POMs)? Green `--repeat-each=3` + `lint` + `typecheck`?

---

## 4. Confluence / Jira Export Formatting Rules

When formatting `.agents/qa-handoff/*.md` for Confluence or Jira:
1. Remove local machine paths (`C:\...`, `.agents/qa-handoff/...`) and internal skill directives; replace with clean feature/release titles.
2. Convert dense bullet lists into scannable **Markdown tables** (Confluence pastes GitHub-flavored Markdown tables cleanly).
3. Include a top **Metadata Header Box** (`Feature | Jira Epic | Owner | Target Release | Status`) and preserve `CLR-ID` ↔ `TC-ID` traceability.
4. Keep Mermaid blocks optional or clearly labeled (`[Mermaid Diagram — Supported in GitHub / Confluence Mermaid Plugin]`) with a 3-bullet plain-text flow fallback for vanilla Jira descriptions.
