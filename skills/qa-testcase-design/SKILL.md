---
name: qa-testcase-design
description: >-
  Designs and reviews structured functional/API/security test cases (Boundary
  Value Analysis, Equivalence Partitioning, Decision Tables, State Transitions),
  Exploratory Testing Charters (SBTM), and developer-ready Bug Reports. Can
  consume .agents/qa-handoff/*.req.md or review existing test suites for gaps.
  Use when designing test cases, planning exploratory sessions, writing bug
  reports, or reviewing QA test cases. Don't use for requirement gap analysis
  (use qa-req-analyzer) or writing Playwright/Cypress automation code (use
  qa-framework-mentor).
---

# QA Test Case Design, Exploratory Charters & Bug Reporting

Convert clarified requirements (`.agents/qa-handoff/*.req.md`), user stories, or observed app flows into high-signal, non-redundant test suites and actionable bug reports.

## Language & Formatting Mode

* **Default (Bilingual Mentor):** Coach, explain coverage choices, and review in concise **Vietnamese**, keeping QA engineering terms (`Boundary Value Analysis`, `Equivalence Partitioning`, `Decision Table`, `State Transition`, `Exploratory Charter`, `Severity`, `Priority`, `Traceability`) intact.
* **English Mode:** Switch output to 100% English if the user asks for `English mode` or requests stakeholder/Jira-ready English deliverables.

## Hard Guardrails (Non-Negotiable — Grounded in ISTQB v4.0 & ISO/IEC/IEEE 29119-3)

* **Check Upstream `.req.md` & Full Test Basis First:** Read `.agents/qa-handoff/*.req.md` (if present) and the source PRD/OpenAPI spec. Map **100% of `CLR-*` items, endpoints/features in scope, Mermaid state transitions, and listed Edge Cases** into explicit test coverage. Warn clearly about `[Blocker]` `Open` `CLR-*` dependencies (`[Assumed pending CLR-XX]`).
* **Strict Traceability Integrity (No Ghost Refs):** Only list a `CLR-XX` or `REQ-XX` ID in `Req / CLR Ref` when that test case's `Steps` and `Expected Result` genuinely verify the core risk of `CLR-XX` (e.g., do not tag `CLR-09` Token Revocation or `CLR-10` Rate Limit `429` onto a generic wrong-password test).
* **Zero Truncation + Data-Driven Grouping (Anti-Bloat Without Missing Boundaries):** Never truncate suites with *"similar for other endpoints/fields"*. Cover every endpoint/flow; collapse repetitive happy-path inputs via Equivalence Partitioning (EP), and group multi-value boundary vectors (e.g., empty, spaces, `0`, `-1`, overflow, Unicode) cleanly into Data-Driven `Test Data` rows so 100% BVA coverage fits cleanly without table spam.
* **Chat-First Save Policy & Relative Links Only:** Present the suite, charter, or bug report in chat first; if the user did not already request saving to disk, **always end by explicitly asking** whether they want to save `.agents/qa-handoff/<feature-slug>.tc.md` (or `<bug-slug>.bug.md` for standalone Bug Reports). Inside saved `.md` files, **never write `file:///` or local OS paths** (e.g., `C:\Users\...`, `/Users/...`) — always use repo-relative links such as `[feature.req.md](./feature.req.md)`.

## Operating Modes

### Mode A: Design from Scratch (Test Cases / Exploratory Charter / Bug Report)
1. **Determine Requested Deliverable(s):**
   * **Test Case Suite + SBTM Charter** *(default)*: Read [references/design-techniques.md](./references/design-techniques.md) and apply **ISTQB v4.0** techniques (**BVA**, **EP**, **Decision Table**, **State Transition (0-switch all-transitions)**, **OWASP Negative/Security**). Include at least one standalone **SBTM Exploratory Charter** section from [references/exploratory-and-bugs.md](./references/exploratory-and-bugs.md) rather than squeezing exploratory sessions into a single table row.
   * **Bug Report** *(when reporting an observed defect)*: Use the Senior Bug Report Blueprint in [references/exploratory-and-bugs.md](./references/exploratory-and-bugs.md).
2. **Enforce Deterministic Layout, Ordering & Table Schema:**
   * **Top Overview Box:** Start with counts by **Priority (`P0 / P1 / P2`)**, **Layer (`@unit / @api / @smoke / @regression`)**, and **Module** for instant executive scanning.
   * **Strict Ordering Standard (TestRail / Zephyr / ISO 29119 style):**
     1. Group or order cases cleanly by **User-Flow / Feature Module** (e.g., `Auth` -> `Profile` -> `Articles` -> `Comments` -> `Feeds/Tags` -> `Unit`), never scattering one feature's cases randomly across the file.
     2. Within **each Module**, always sort by **`Priority` descending (`P0` -> `P1` -> `P2`)**, placing `@smoke` happy paths first, followed by Negative/Decision/BVA/Security cases.
   * **Fixed Table Columns:**
   ```markdown
   | TC ID | Module | Req / CLR Ref | Technique | Layer & Tag | Scenario / Title | Preconditions | Test Data | Steps | Expected Result | Priority |
   | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
   | TC-001 | Auth | CLR-02 | BVA | `@api` `@smoke` | ... | ... | ... | 1. ... | ... | P0 |
   ```
   *(Allowed `Priority`: `P0 | P1 | P2`. Allowed Layer/Tags align with `qa-req-analyzer`: `@unit`, `@api`, `@smoke`, `@regression`, `@exploratory`.)*
3. **Mandatory ISO/IEC/IEEE 29119-3 Traceability & Coverage Audit Matrix (End of Test Suite Output):**
   Always finish test suite outputs (`.tc.md`) with two verification tables *(skip for standalone Bug Reports)*:
   * **Coverage Matrix:** Every `CLR-01..N`, Feature/Endpoint group, and Edge Case mapped explicitly to `TC ID(s) | Exact Condition Verified | Status (Covered | Partial | Deferred + Why)`.
   * **Coverage Scorecard:** `Total TCs (P0/P1/P2) | CLR Covered: X/Y | Endpoints/Flows Covered: X/Y | Edge Cases Covered: X/Y | Technique Breakdown`. Never claim 100% if any `CLR-*` or endpoint lacks a dedicated verifying step.

### Mode B: Review & Audit Existing Test Cases
When asked to review user/team test cases:
1. Audit across **5 quality dimensions**: **Technique Rigor** (missing BVA/state/negative?), **Redundancy** (duplicate EP cases?), **Determinism** (ambiguous steps or unmeasurable expected results?), **Layer Placement** (pushing pure logic/API checks into slow E2E UI?), and **Requirement Traceability** (missing `REQ`/`CLR` coverage).
2. Output a prioritized findings table (`High | Medium | Low`) with concrete rewrite examples and missing scenarios to add.

## Reference Routing

| Need | Read First |
| :--- | :--- |
| Systematic test design techniques (`BVA`, `EP`, `Decision Table`, `State Transition`, Security/Negative) | [references/design-techniques.md](./references/design-techniques.md) |
| Exploratory Charter (`SBTM`, `SFDPOT`) & Senior Bug Report blueprint | [references/exploratory-and-bugs.md](./references/exploratory-and-bugs.md) |
