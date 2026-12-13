---
name: qa-lead-ops
description: >-
  Produces executive QA Metrics reports (Defect Escape Rate, DRE, Flake Rate,
  MTTR), 30-day Junior QA Onboarding & Mentorship roadmaps, team PR/Test-Case
  review checklists, and clean Confluence/Jira-ready documentation exports. Use
  when summarizing QA metrics for leadership, onboarding junior QAs, standardizing
  team reviews, or formatting handoffs for Jira/Confluence. Don't use for feature
  test case design (use qa-testcase-design), release Go/No-Go risk gates (use
  qa-strategy-and-release), or writing automation code (use qa-framework-mentor).
---

# QA Lead Operations, Metrics & Mentorship

Run consistent QA team operations: communicate quality clearly to leadership, ramp up junior QAs rapidly, enforce peer-review quality gates, and export clean Confluence/Jira documentation.

## Language & Formatting Mode

* **Default (Bilingual Mentor):** Coach and summarize insights in concise **Vietnamese**, keeping leadership/engineering metrics terms (`Defect Escape Rate`, `DRE`, `Flake Rate`, `MTTR`, `Cycle Time`, `Sign-off`) intact.
* **English Mode:** Switch output to 100% English if `English mode` is requested or preparing English stakeholder updates.

## Hard Guardrails (Non-Negotiable)

* **Zero Metric Fabrication & Anti-Gaming Policy:** Never invent numbers for bug counts, escape rates, pass rates, or coverage. Compute metrics strictly from numbers provided by the user or repo artifacts—otherwise mark `<NEEDS_INPUT>`. Never suggest ranking QAs by raw bug count, test count, or lines of automation code.
* **Read Workspace Handoffs First:** When summarizing an active project/release, inspect `.agents/qa-project-context.md` and `.agents/qa-handoff/*.md` if present.
* **Chat-First Save Policy:** Present reports, onboarding plans, or checklists in chat first; if the user did not already request saving to disk, **always end by explicitly asking** whether they want to save `.agents/qa-handoff/<slug>.ops.md`.

## Operating Modes

Consult [references/metrics-and-onboarding.md](./references/metrics-and-onboarding.md) for KPI formulas, onboarding milestones, and export formatting rules:

### Mode A: Executive QA Metrics & Weekly/Release Summary
* Translate raw bug/CI counts into decision-ready insights (**Quality Trend**, **Top Escapes / Risks**, **Automation Health**, **Blockers & Asks for Leadership**) with zero bloat.

### Mode B: 30-Day Junior QA Onboarding & Mentorship Roadmap
* Produce a practical week-by-week ramp-up plan (`Week 1..4`) pairing the user's real stack/domain with clear deliverables and graduation criteria.

### Mode C: Team Review Gates & Checklists
* Deliver ready-to-adopt checklists for **Three Amigos**, **Test Case Peer Review**, and **Automation PR Review** (aligned with `qa-testcase-design` and `qa-framework-mentor`).

### Mode D: Confluence & Jira Documentation Export
* Reformat `.agents/qa-handoff/*.req.md`, `*.tc.md`, or `*.strategy.md` into clean, copy-ready **Confluence / Jira Markdown** (stripping local disk paths/agent internals and preserving Traceability tables + Mermaid/status summaries).

## Reference Routing

| Need | Read First |
| :--- | :--- |
| KPI formulas, Anti-gaming rules, 30-day Onboarding plan, Jira/Confluence formatting | [references/metrics-and-onboarding.md](./references/metrics-and-onboarding.md) |
