# No-Spec App, UI & Code Discovery Guide (Mode B)

Use this guide when the team hands QA a **running app (`localhost` / staging), Figma screens, or existing codebase with NO PRD or written Acceptance Criteria**.

## Core Principle: Separate Observed Facts from Unconfirmed Rules

* **Never treat existing behavior as guaranteed-correct specification.** Legacy or rushed UI code frequently ships with missing validation, silent failures, or stubbed demo behaviors.
* **Zero Blind Claims:** Describe only UI states, routes, API calls, or source logic directly observed via live inspection, browser dev tools, or code reading. Never guess hidden backend rules—turn unknowns into `[Blocker]` / `[High]` Clear Req questions.

---

## 1. Evidence Gathering (Choose Matching Source)

1. **Workspace Source Code Available (e.g., Angular / React / Backend repo):**
   * Read route definitions, form validators, table/component handlers, API client services, and backend DTOs/validation rules first to capture actual implemented limits and branching.
2. **Running Web / Staging App (`http://...`):**
   * **Read-Only Safety Guardrail (Staging / Shared Environments):** Inspect page navigation, visible controls (forms, filters, modals, tables, pagination), client validation, console logs, and Network requests in read-only mode first. Ask the user before clicking destructive or persistent mutations (`Delete`, `Cancel Order`, form submissions) unless running against a safe local mock/resettable sandbox.
   * If authentication credentials or environment setup are missing, stop and ask the user rather than guessing.
3. **Screenshots / Figma Only:**
   * Inventory every visible field, CTA button, status badge, validation message hint, and modal trigger; mark every unshown transition (errors, permissions, edge inputs) as `Open` in the Clear Req table.

---

## 2. Six No-Spec Gap Detectors

Scan every discovered feature through these 6 lenses alongside the universal 9 lenses in `SKILL.md`:

1. **Intended Feature vs Demo/Mock Stub:** Are actions backed by real API calls & persistence, or mocked arrays/local-only UI state? Ask PM/Dev what is in real scope.
2. **Client vs Server Validation Gap:** Even if the UI disables Submit or checks regex, what happens if an API caller or DevTools edit sends invalid/negative/oversized data?
3. **Missing Guardrails & Audit Logs on Risky Actions:** Are Delete/Edit/Reset actions missing confirmation dialogs, undo options, duplicate-click protection, or Audit Log tracking (who changed/deleted what and when)?
4. **Silent Failure & Navigation Traps:** What happens on page reload mid-edit, Back button, expired auth, network timeout, `4xx`/`5xx`, or empty search results?
5. **Filtering, Sorting & Pagination Consistency:** Does applying a search/filter on page 3 reset cleanly to page 1? Does editing or deleting an item preserve filter/sort state?
6. **Testability & Data Reset Blockers:** Is there an API seed/reset mechanism or test account per role so automated/manual QA runs remain repeatable without manual DB cleanup?

---

## 3. Question Framing for PM / Dev Sync

In Mode B, frame Clear Req questions concretely so PM/Dev can resolve them in seconds:
> **Pattern:** *"Observed: [what app/code currently does]. Question: Is this intended behavior or a bug — what should happen when [edge case]?"*

Output still follows the **exact same `SKILL.md` schema** (`Scope, Observed Baseline & Assumptions`, Mermaid `As-Is` flow, `CLR-01...` fixed table, Edge Cases, Test Split with **Exploratory focus notes**, and `.agents/qa-handoff/<feature-slug>.req.md`).
