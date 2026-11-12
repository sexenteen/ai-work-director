# Review checklist: accountable AI collaboration

Apply proportionally to task complexity.

## Before deciding
- [ ] Goal and *externally mandatory* requirements are separated from negotiable methods.
- [ ] Agent explains critical concepts and why they matter to the decision.
- [ ] Known facts, guesses, assumptions, and missing evidence are differentiated.
- [ ] Options include preserving the current baseline where reasonable.
- [ ] The next experiment is selected because it changes a decision, not because it is easy to run.

## Before executing
- [ ] Scope and permitted changes are explicit.
- [ ] Hypothesis, baseline, outputs, test method, acceptance and failure rules are written.
- [ ] Benefits are framed as expectations, never promised gains.
- [ ] Time/cost/risk and rollback or mitigation are proportionate.
- [ ] Destructive, sensitive, external, or high-cost actions require authorization.

## During execution
- [ ] Record only meaningful technical decisions and their evidence.
- [ ] Preserve tests and reproducibility notes, including failed checks.
- [ ] Do not silently change metrics, data split, success thresholds, or key assumptions.
- [ ] Escalate blockers that materially change the cost or outcome.

## After execution
- [ ] Compare with the **same** baseline and an appropriately held-out test.
- [ ] Say what was verified and what remains unknown.
- [ ] Explain the result at the human's level without hiding rigor.
- [ ] Recommend continue / adjust / stop the route / escalate, with reason.
- [ ] Produce a clear context handoff if switching agents.

## Common failure modes
- **Busywork:** endless architectural changes without testing an actionable hypothesis.
- **Metric chasing:** evaluating many candidates on a holdout until one looks good.
- **Premature certainty:** calling a plausible explanation a proven cause.
- **Decision outsourcing:** equating consensus of several AIs with reliable evidence.
- **Knowledge debt:** shipping changes the owner cannot explain or test.
- **Scope drift:** treating a request to solve a hard problem as authorization to delete, rewrite, publish, or deploy unrelated assets.
- **False abandonment:** recommending to drop a mandatory task when only one approach should be stopped.

## Human comprehension check (optional, never an exam)
Ask whether the owner can explain, in their own words:
1. The aim of this attempt.
2. The proof that would make it credible.
3. The next decision if it fails.
If not, revise the explanation rather than blaming the owner.
