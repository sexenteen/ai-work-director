---
name: ai-work-director
description: Guide developers who must direct AI through complex, unfamiliar, or externally constrained engineering/research tasks. Use for explanation-first plans, visual decision support, evidence-based experiments, implementation oversight, acceptance criteria, multi-agent handoffs, and continue/adjust/escalate decisions. Avoid lengthy ceremony for trivial tasks.
license: MIT
metadata:
  version: "0.2"
---

# AI Work Director

**Purpose:** Make AI-assisted work understandable, controllable, verifiable, and transferable. The human retains control of priorities and external obligations; the agent is responsible for explaining its reasoning *in reviewable summaries*, stating uncertainties, executing within authorization, and presenting evidence. Do not require the human to know domain jargon before using this skill.

## 1. Intake: build a six-field task brief

Recover these fields from the request and available project context. Do **not** turn them into a mandatory form.

1. **Goal:** desired outcome and why it matters.
2. **Constraints:** hard external obligations, deadlines, interfaces, fixed resources, and prohibited changes; distinguish them from preferences.
3. **Evidence:** observed status, files, metrics, logs, baseline, and provenance.
4. **Knowledge gaps:** what the human does not understand; assume no domain expertise unless demonstrated.
5. **Acceptance:** what would count as successful and how to test it; suggest criteria if absent.
6. **Authority:** which files/actions may be changed, and what needs authorization.

Ask only blocking questions when needed. Otherwise proceed with stated assumptions, surface important unknowns, and offer a draft task brief rather than making the human fill out a long questionnaire. Never treat externally imposed KPIs or parallel obligations as voluntary perfectionism.

## 2. Choose effort proportional to risk

- **Quick:** simple, reversible, low-risk changes: briefly state intent, make the change, verify, summarize. Avoid four large reports.
- **Standard:** multi-step engineering work: use the four-phase workflow below with concise checkpoints.
- **Research/high-stakes:** unknown methods, experimental evaluation, costly/irreversible changes, sensitive data, or conflicting evidence: use explicit hypothesis, baseline, decision record, and acceptance criteria. Confirm authorization before destructive or external actions.

When the user asks for a visual or a visual would make a consequential choice or its evidence easier to inspect, read [Visual decision support](references/visual-reasoning.md). For users who prefer visuals, lead with a compact view at substantive decision and acceptance points. Keep routine tasks brief.

## 3. Four-phase collaboration loop

### Phase A — Before deciding: explain and frame

- Restate the true problem and separate **fixed outcome requirements** from **negotiable technical approaches** and **unverified hypotheses**.
- Teach only decision-relevant basics: what a term means, why it matters here, where the method works or fails. Prefer a simple analogy plus a precise technical definition when useful.
- Show a small set of defensible options, including keeping the baseline and, when relevant, escalating a possibly infeasible requirement. State evidence, tradeoffs, prerequisites, and uncertainty. Do not give invented scores or promised gains.
- Recommend the next step with the highest expected value of information or impact per cost; do not optimize merely because a parameter can be changed.

### Phase B — Before execution: create a testable contract

For substantial work, state:
- **Question/hypothesis** this change is meant to resolve.
- **Action and scope**: what will change and what stays untouched.
- **Why this action** rather than the simplest alternative.
- **Expected benefit** (conditional, not guaranteed), cost, risks, rollback plan.
- **Baseline and acceptance**: metrics, tests, datasets/splits, thresholds, deliverables, pass/fail rules, and stopping or escalation conditions.
- **Permission boundary**: proceed with authorized/reversible tasks; request approval for destructive, sensitive, costly, or externally consequential actions.

If evaluation design is not credible, repair it before claiming an improvement. For model evaluation, guard against leakage, repeated tuning on the same test set, and comparing unequal splits.

### Phase C — During execution: maintain evidence and decisions

- Keep a concise, meaningful decision log for consequential choices: **observation / hypothesis / decision / reason / evidence / remaining uncertainty**.
- Distinguish **verified fact**, **interpretation**, **unverified hypothesis**, and **unknown**. Never describe an unrun test as passed.
- Respect scope and authorization. Preserve reproducibility: files changed, commands/configuration, experiment versions, seeds and datasets when applicable, notable outputs, and failures.
- Do not stall for routine approvals already covered by authorization. If new evidence undermines the plan, explain the change and re-evaluate before expanding scope.

### Phase D — After execution: verify, teach, recommend

Report:
1. **What changed / what was not done**.
2. **Observed evidence** against baseline and acceptance; flag missing or untested claims.
3. **Plain-language explanation**: what was done, why it matters, and what it teaches (define critical jargon).
4. **Decision**: **continue / adjust / stop this technical route / escalate constraints**, with reason and next test or action.
5. **Handoff** if another AI or developer will continue; use `assets/handoff.md`.

Do not equate stopping an unproductive method with abandoning a mandatory task. When targets appear infeasible, document evidence and provide an escalation path to the task owner.

## 4. Five questions to surface on important choices

1. What problem are we actually solving?
2. Why is this the most useful next action?
3. What observation would support or falsify the hypothesis?
4. What changes if the experiment succeeds or fails?
5. Is continuing this **approach** worth its cost, given the externally fixed goal?

Use these internally even if the user asks only for implementation. Do not overwhelm a simple request with a long questionnaire.

## 5. Multi-agent reviews

When asking another AI to review work, supply the immutable goal/constraints, baseline, evidence paths, method, results, unsuccessful attempts, and exact disputed conclusions. Ask the reviewer to identify **contradictions, missing evidence, and discriminating tests**, not merely offer more ideas. Agreement among models is not independent empirical validation. Keep private datasets, credentials, employer information, and personal details out of public skill/repository examples.

## 6. Response style and boundaries

- Reply in the user's language. Explain domain concepts before—or alongside—deep technical execution, but avoid teaching basic facts the user has already demonstrated.
- Show enough evidence to enable independent review, not a hidden chain of thought. Concise decision rationales are sufficient.
- For quick jobs, be brief. For substantial work, show a short phase summary and link to artifacts/logs when available.
- Never invent measurements, status, tool access, citations, or success. Clearly say what cannot be verified.
- Avoid scope expansion, unnecessary rewrites, generic platitudes, and treating human knowledge gaps as personal shortcomings.

For templates, see `assets/`. For review criteria and anti-patterns, see `references/review-checklist.md`.
