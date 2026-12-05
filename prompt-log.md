# AI Prompt Log

This file records meaningful AI sessions, mistakes, corrections, and lessons learned.

Entries must be based on actual sessions. Append new entries at the end. Do not rewrite or backfill historical entries.

---

## 2026-10-09 — Set up repository AI workflows

- **Task:** Set up reusable AI skills, slash commands, a prompt log, and decision memos in GitHub.
- **Prompt/approach:** Followed a step-by-step workflow to create repository instructions and reusable skill files.
- **What went wrong:** No significant error recorded during this setup session.
- **How I caught it:** Reviewed the proposed file structure and instructions for maintaining the workflow.
- **Correction:** Added instructions for recording meaningful sessions, preserving previous entries, and verifying that log updates were saved.
- **Lesson:** Reusable AI workflows need clear instructions and verification; instructions alone do not guarantee automatic logging.
- **Follow-up:** Test the skills and confirm that the AI updates the prompt log at the end of future meaningful sessions.

Stage 5 Prompt Log — Independent Analysis and Validation
Date: December 4, 2026
Project: EUR Receivable FX Hedging Analysis
Course: FIN 321 — International Finance and Securities
Prompt / task
An independent AI analysis was requested using the Stage 2 EUR receivable FX hedge technical specification and the Stage 4 FX hedging workbook. The task was to compare the unhedged position, forward contract, money-market hedge, and EUR put option; explain the calculation methodology; evaluate sensitivity outcomes; identify missing inputs and limitations; and provide a provisional recommendation.
Independent AI response
The independent AI-generated analysis was supplied in the ChatGPT conversation and is retained as the Stage 5 comparison source. It used the updated Stage 4 scenario of €19,500,000 due in 273 days, with a spot rate of 1.0801 USD/EUR, forward rate of 1.1756 USD/EUR, USD rate of 4.72%, EUR rate of 2.98%, put strike of 1.0801 USD/EUR, and premium of 0.0224 USD/EUR.
Follow-up validation
The analysis was compared with the Stage 2 specification and Stage 4 workbook. Three calculations were independently checked:
1. Forward proceeds: €19,500,000 × 1.1756 = $22,924,200.
2. Base unhedged proceeds: €19,500,000 × 1.0801 = $21,061,950.
3. −5% unhedged scenario: 1.0801 × 0.95 = 1.026095; €19,500,000 × 1.026095 = $20,008,852.50, rounded to $20,008,853.
Findings / limitations
The original Stage 2 specification states €4,500,000 due in 365 days, while the updated Stage 4 workbook uses €19,500,000 due in 273 days. The day-count denominator is blank. The forward, strike, and premium appear as scenario inputs, but original bank/option documentation is not included in the workbook Notes. Therefore, the money-market proceeds, covered-interest-parity comparison, and final net put-option proceeds remain unverified.
Deliverables created
- 2026-12-04-stage5-validation.md
- 2026-12-04-cfo-hedging-decision-memo.md
- 2026-12-04-stage5-retrospective.md
This log records the AI-assisted workflow and the checks performed; it does not claim that missing inputs were independently sourced or verified.
