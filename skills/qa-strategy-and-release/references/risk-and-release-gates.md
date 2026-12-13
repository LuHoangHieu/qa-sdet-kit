# Risk Matrix, Release Gates & Post-Mortem Templates

---

## 1. Risk Matrix Scoring Rubric (`Impact × Probability`)

Score **Impact (1–5)** and **Probability (1–5)** per risk area:
* **15–25 (`Critical`):** Money loss, security/PII leak, auth bypass, data corruption -> Must gate release with `@smoke` + `@api` + targeted manual verification.
* **8–14 (`High`):** Core user journey degraded, major third-party failure -> Automated `@api`/`@regression` + fallback verification.
* **4–7 (`Medium`):** Secondary UX issue or edge validation -> Targeted unit/API or time-boxed exploratory charter.
* **1–3 (`Low`):** Cosmetic/rare edge quirk -> Exploratory or next sprint backlog.

```markdown
| Risk ID | Area / Scenario | Impact (1-5) | Probability (1-5) | Score | Level | Mitigation Layer & Tags | Owner |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| RSK-01 | ... | 5 | 3 | 15 | Critical | `@api` + `@smoke` + Staging mock | QA / Dev |
```

---

## 2. Entry & Exit Criteria Blueprint

* **Entry Criteria (Ready to Test):**
  * All `[Blocker]` `CLR-*` items resolved (`Answered` or signed-off `Assumed`).
  * Feature merged to QA/Staging with passing build, DB migrations applied, and health check green.
  * Seed test accounts / sandbox mocks (payment, SMS, webhooks) verified reachable.
* **Exit Criteria (Ready to Release):**
  * **Zero** open `Critical / P0` defects (and zero unapproved `Major / P1` defects).
  * `100%` pass rate on `@smoke` and `@api` contract gates.
  * `@regression` suite pass rate meets release threshold (`>= 98%`, remaining non-blocking failures triaged with ticket IDs).
  * Rollback procedure or feature-flag kill switch verified.

---

## 3. Release Readiness Scorecard (`Go / Conditional-Go / No-Go`)

```markdown
## Release Readiness: <RELEASE_VERSION / FEATURE>

* **Recommended Verdict:** `GO | CONDITIONAL GO | NO-GO`
* **Prepared Date:** `<YYYY-MM-DD>`

| Gate Criterion | Target Threshold | Actual Observed | Status | Notes / Waivers |
| :--- | :--- | :--- | :--- | :--- |
| Unresolved `[Blocker]` CLR items | `0` | `<count or NEEDS_INPUT>` | `PASS | FAIL` | ... |
| Open `Critical / P0` Bugs | `0` | `<count or NEEDS_INPUT>` | `PASS | FAIL` | ... |
| Open `Major / P1` Bugs | `0` (or waived by PM + Eng Lead) | `<count or NEEDS_INPUT>` | `PASS | WARN | FAIL` | ... |
| `@smoke` + `@api` CI Gate | `100% pass` | `<rate or NEEDS_INPUT>` | `PASS | FAIL` | ... |
| `@regression` Flake Rate | `< 2%` | `<rate or NEEDS_INPUT>` | `PASS | WARN` | ... |
| Rollback / Feature Flag Plan | Verified | `<Yes / No / NEEDS_INPUT>` | `PASS | FAIL` | ... |
```

* **Verdict Rule:** Any `FAIL` on `[Blocker]` CLR, open `P0` bug, `@smoke` gate, or unverified rollback defaults strictly to **`NO-GO`** (unless Leadership formally signs a documented exception under `CONDITIONAL GO`).

---

## 4. Blameless Quality Post-Mortem Blueprint

```markdown
# Quality Post-Mortem: <INCIDENT_ID — Short Title>

* **Severity:** `<SEV-1 | SEV-2>` | **Detected By:** `<Customer | Monitoring | Internal>`
* **Duration / Blast Radius:** `<Observed facts only or NEEDS_INPUT>`

## 1. Timeline (UTC / Local)
* `HH:MM` — Change deployed / Trigger event
* `HH:MM` — Anomaly detected
* `HH:MM` — Mitigated / Rolled back

## 2. 5 Whys (Code Root Cause + QA Escape Gap)
1. **Why did the defect reach users?** ...
2. **Why did staging/CI tests pass?** ...
3. **Why wasn't that edge condition in `@api` or `@unit` suites?** ...
4. **Why wasn't it flagged during Clear Req / Test Design?** ...
5. **Systemic Fix:** ...

## 3. Prevention Action Matrix
| Action ID | Concrete Fix (Spec, Test Layer, Monitoring, CI) | Owner | Due Date | Done Check |
| :--- | :--- | :--- | :--- | :--- |
| PM-01 | Add missing `403`/boundary test in `@api` gate | QA / Dev | `<YYYY-MM-DD>` | Green CI run |
```
