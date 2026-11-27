# AI Work Director

[简体中文说明](README.zh-CN.md)

**Help developers understand, direct, verify, and hand off AI work even when the domain is unfamiliar.**

AI Work Director is a portable [Agent Skill](https://agentskills.io/specification) for accountable AI-assisted engineering and research. It makes domain explanations, boundaries, testable plans, decision records, evidence-based reviews and human control part of a single lightweight workflow.

## Why

Developers are increasingly required to work across unfamiliar fields under mandatory KPIs, limited time, and incomplete domain knowledge. AI can implement a solution faster than its owner can evaluate it. This skill tries to close that gap: the agent must help the human understand what is being done and why, rather than just output more code.

## How it works

A six-field task brief — **goal, hard constraints, evidence, knowledge gaps, acceptance criteria, authority** — feeds a four-phase loop:

1. **Before decision:** frame the problem; teach key concepts; compare options and assumptions.
2. **Before execution:** define the hypothesis, scope, baseline, risk, and verification contract.
3. **During execution:** log consequential decisions and distinguish facts from guesses.
4. **After execution:** verify results, explain them simply, and advise continue/adjust/stop the *approach*/escalate requirements.

Small tasks remain small: the skill should not require a full report for minor fixes.

## Visual decision support

For consequential choices, v0.2 can show a compact comparison of options, a diagram of dependencies and approval points, or a table linking acceptance criteria to results. Tell the skill you prefer visuals to see the view before the detailed explanation.

> `$ai-work-director` Lead with a visual. Compare the options on the same criteria, show the missing evidence, and tell me what would change your recommendation.

[Visual decision guide](.agents/skills/ai-work-director/references/visual-reasoning.md)

## Installation in Codex

The repo already contains `.agents/skills/ai-work-director/SKILL.md` and supporting files. Open Codex at the repo root, or copy `ai-work-director/` from inside `.agents/skills/` into `$HOME/.agents/skills/`. Invoke `$ai-work-director` or inspect `/skills` (commands may depend on client version).

Other Agent Skills-compatible clients can use the same skill folder with their own discovery/install path.

## Examples and evaluation

- Day-to-day prompts: `prompts/quick-start.md`
- Build/refine prompt in Chinese: `prompts/create-or-improve-skill.md`
- Manual behavior scenarios: `tests/scenarios.md`

## Limits

This skill is not a guarantee of model performance, correctness, or compatibility across all clients. An AI consensus is not empirical validation. Always protect sensitive data and respect project authorization boundaries.

Version v0.2 includes visual decision support. See the [manual scenarios](tests/scenarios.md) for behavioral checks. Licensed under MIT.
