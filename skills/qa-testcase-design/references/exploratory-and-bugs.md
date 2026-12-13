# Exploratory Testing Charter (SBTM) & Senior Bug Report Blueprint

Use this guide when testing apps without strict docs, verifying UX/concurrency/multi-tab edge behavior, or filing bugs for developers.

---

## 1. Session-Based Test Management (SBTM) Exploratory Charter

Keep every exploratory session focused, time-boxed, and reproducible:

```markdown
### Exploratory Charter: <CHARTER-ID> — <Target Feature / Area>
* **Mission:** Explore `<feature/flow>` using `<data/tools/environment>` to discover `<target risk: layout overlap, state loss, validation gaps, race conditions>`.
* **Timebox:** `45 minutes` (Uninterrupted testing + 10 min debrief)
* **Charter Ref:** `<CLR-06, CLR-08, or Risk Area>`
* **Heuristics Applied (pick 2–3):**
  * `SFDPOT` (Structure, Function, Data, Platform, Operations, Time)
  * `Goldilocks` (Too small / Just right / Too big)
  * `CRUD + Reload / Back / Double-Click / Multi-Tab`
  * `Viewport & Accessibility` (`1440px`, `1280px`, `375px` mobile, keyboard-only Tab/Enter)
* **Test Notes & Observations:**
  1. `[Pass / Risk / Bug]` ...
* **Follow-up Actions:** Bugs logged (`BUG-01...`), new automated regressions suggested (`@smoke` / `@regression`), Open questions raised.
```

---

## 2. Senior Bug Report Blueprint (Zero Back-and-Forth with Dev)

Every bug report MUST distinguish **Severity** (technical/business blast radius) from **Priority** (fix urgency) and attach reproducible evidence:

```markdown
### [BUG-01] <Concise Symptom — Component/Endpoint — Trigger Condition>

* **Severity:** `Critical | Major | Minor | Trivial`
* **Priority:** `P0 (Fix Immediately) | P1 (This Sprint) | P2 (Backlog) | P3`
* **Requirement / TC Ref:** `<CLR-XX / TC-XXX / Unspecified>`
* **Environment:** `<Browser + Version | Viewport | OS | Commit/Build | Base URL>`

**Preconditions:**
1. ...

**Steps to Reproduce (Deterministic):**
1. ...
2. ...

**Actual Result:**
* Observed behavior (include exact error text, HTTP status code, or blocked element).

**Expected Result:**
* Expected behavior grounded in PRD/Spec/Contract (or marked `[Expected inferred — confirm with PM]` if no spec).

**Evidence & Diagnostics:**
* Screenshot / Video / Playwright Trace (`trace.zip`)
* Console errors / Failing Network request (`METHOD /endpoint -> status + response snippet`)

**Root Cause Clue (Optional, only if directly observed in code/logs):**
* e.g., `smart-table.service.ts` mixes string `'28'` with numeric `age` values, or `nb-sidebar` overlaps `.ng2-smart-action-add-add` below `1440px`.
```

* **Quality Rule:** Never report "Login doesn't work" or "UI broken". Always isolate the minimal repro path (e.g., reproducible rate `3/3` at `1280x720`).
