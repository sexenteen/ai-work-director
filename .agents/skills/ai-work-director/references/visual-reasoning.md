# Visual decision support

Put the decision in plain language. Identify the hard constraint, the available evidence, and the uncertainty most likely to change the choice. For a user who prefers visuals, present the view before the detailed explanation.

| Decision point | View | What the user should be able to inspect |
| --- | --- | --- |
| Before choosing a route | Comparison table | Compare the baseline and alternatives on the same criteria. Mark missing evidence and identify the tradeoff that matters. |
| Before authorizing an action | Dependency or decision diagram | Trace the prerequisite, the action it enables, and the available next step if it remains unmet. Show who can approve the action when approval is required. |
| After checking results | Acceptance table | Trace each criterion to its observed result and evidence source. Label it met, failed, or pending, then show how it affects acceptance. |

Use one compact view for the decision at hand. A Markdown table works for aligned comparisons or evidence checks. Use a small diagram when paths or dependencies carry the meaning. If the client cannot display a diagram, use labeled branches or a table in the reply. For a routine edit without a decision, a concise summary is enough unless the user asks for a visual.

- Label the relationships and distinguish observations, interpretations, hypotheses, and missing evidence. Treat a proposed test as pending until it runs. Use the same measures and test conditions when comparing results. Show any mismatch explicitly.
- End with a recommendation, the evidence behind it, and what would change it. Name the choice the user needs to make when one is due. A visual leaves the existing scope and authorization requirements in force.
- Apply the project's data-handling rules to labels, filenames, tool inputs, images, and exported diagrams. Keep local-only material in local tools. Use fictional examples for public documentation.

If `$visual-thinking` is already active and the user wants a rendered diagram, use its guidance for structure, rendering, and preview within the current task's permissions. AI Work Director provides the decision and acceptance criteria. Basic Markdown is sufficient for the default workflow.

## Example

Two reviewers disagree about whether a cache can ship. The team requires unchanged results and a speedup measured under identical workloads.

| Acceptance criterion | Evidence | Status |
| --- | --- | --- |
| Results match the baseline | Equality tests passed for the covered cases | Met for covered cases |
| Faster on the same workload | The reviewers benchmarked different inputs | Pending |

Recommend rerunning both implementations on the same inputs with the same measurement method. Accept after the required speedup is observed and the correctness checks cover the release scope.

This guide is inspired by [Visual Thinking's structure-selection guide](https://github.com/gaoyiiiii/visual-thinking/blob/2161af823651bef2270bf6b8b77ee49e53c2b742/references/structure-selection.md).
