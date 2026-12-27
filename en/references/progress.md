# Progress summaries and estimates

Version: 2.1.0

The controller prepares progress summaries alone. Select scope, evidence, progress assessment, forecasts, retrospective checks, or archives as the question requires. To save an earlier answer alone, do not estimate again.

## Scope and read access

Limit progress summaries to results, progress, obstacles, and the chances of success or next checks for existing routes.
If the user asks to check an earlier forecast, use the forecast procedure below.
Reply in the conversation without subagents.

After entry checks, apply the project rules and material permissions for this task.
Use applicable project preferences for this response under `controller.md`.
Use research records as read-only sources. A summary uses no round number, pair slot, or formal submission.
Do not start or resume a round, record a pause, or publish results for a progress summary.

For candidate or selected topic queries alone, answer from the selection report, applicable corrections, or list revisions. Do not create a selection task.
For progress, identify the main target from the fixed records for the requested period.
An edit to the selection list does not change earlier mathematical results.

## Continue an earlier answer

In the original conversation or a new one, require an explicit request to continue that summary.
An earlier reply alone gives no permission. Without permission to save, create no directory, number, checkpoint, or pause file.

Keep the original question, target version, cutoff round, and fixed graph. Check only necessary permitted evidence.
If the cutoff fell within a round, check the fixed submissions, admissions, and publications available then.
Exclude later results from that round. Do not infer the earlier status from the current graph pointer.

For an earlier question about "now", check the original scope if the cutoff is uncertain.
Ask which cutoff to use only if the remaining uncertainty affects the answer.
For a new cutoff, make a separate assessment. Keep earlier assessments and forecasts.

- For a partial reply, check the existing answer and supply the missing parts. Combine them into a complete answer on request.
- If the original answer is unavailable but the question and cutoff are clear, check fixed evidence again.
  Complete the answer. Identify what you checked again. Do not claim to reproduce the original text.
- For estimates and forecast checks, keep the original target, success criteria, starting evidence, and assumed budget.
  Distinguish documented forecasts from new estimates. Do not use new defaults to change the original conditions.

## Cutoff, main target, and evidence

Use the claim and version the user names. Otherwise, select the target from the scope of the question.
State the scope, target version, last round covered, and fixed graph version at the start of the reply.

| Scope | Target and evidence |
| --- | --- |
| New assessment of project progress now | Use the main project target and version most recently specified by the user. Check the fixed problem text and recorded user requirements. Use the original conjecture if it is still the main target. |
| Project progress at the end of `R008` | Use the main target at that time. Under `handoff.md`, assess cumulative results from the fixed handoff and handoff graph. Locate the manifest through `RESULT.yaml` and its `source_graph_ref` or through `FACTS.ref.yaml` in a legacy handoff. |
| Work of `R008` | Use the fixed target version in its `ROUND.yaml`. For a completed round, report the ending status within the scope in `RESULT.yaml`. Use the round's admission records to identify its own contribution. |

If the project has several main targets, report each separately. If the main target is unclear, identify what the user needs to clarify.
For a project summary, identify any obligation for the main target that the subtarget settles at the cutoff.
If the connection still needs proof, state the gap. A round may have proved its lemma while the main conjecture remains open.

For an active or paused round, use its existing fixed records.
Distinguish admitted results already published, admitted results awaiting publication, and work awaiting review.

For a new assessment of current progress, read the three pointers in `CURRENT.yaml` separately.

1. Follow `current_round` to the round's `ROUND.yaml` for its fixed target and existing records.
2. Follow `latest_handoff` to the latest handoff. If it comes from a different round, report its status separately from current work.
3. Follow `current_fact_head` to the current published graph. It can include results from paper tasks between rounds.
   Find relevant changes through the graph index, `RESULT.yaml`, and `FRONTIER.md`.
   Check exact facts, applicable support, fixed records of work in progress, and actual attempts in `ROUTES.md` as necessary.

For a historical summary, assess progress from the fixed records available at the cutoff. Exclude later gains from that assessment.
Normally, report known later corrections, withdrawals, or invalid support separately, using recorded states and formal corrections.
State the earlier recorded judgment and what current valid support establishes.
If the only proof loses its support, report the loss. Refutation requires separate evidence.

If the user requests only information available then, use only that evidence. Attribute the judgment to the record at the time.

For independent work in a redo, use the round's `result_scope` and the support it actually used.
If the redo is `UNRESOLVED` while the project has a valid proof, report each result in its own scope.
Use earlier reviews and contributed material only within the user's request and the existing reading limits.
When comparing summaries, state both cutoffs and any change in target, restrictions, or estimation method.

## Results, reductions, and progress

In one sentence, state the exact target, the progress so far, and the main remaining obstacle.
If applicable evidence settles the target, give the conclusion and its basis.
Assess an additional request for a proof with method restrictions on its own terms.

Select the results that most affect the target or the next route choice. Usually two or three suffice.
For each, state the earlier gap, the admitted result at the cutoff, its conditions, and its fixed evidence.
Count a statement once across different proofs. Include a failed attempt when it explains an obstacle or changes the route choice.

You can also report one admitted result of independent interest. Explain its conditions and use, with a fixed proof or source.
Count it toward the main target only to the extent that fixed evidence shows which obligation it settles.

Before saying that only a lemma remains, compare the proof obligations before and after the reduction.

1. Check the direction under the original hypotheses. With admitted `L ⇒ T`, a proof of L suffices for T.
   With only `T ⇒ L`, L is necessary. The deduction from L to T still needs proof.
   Claim equivalence only with evidence for both directions. State extra hypotheses and any restriction on parameters.
2. Identify which objects, parameters, or boundary cases the earlier proof had to cover.
   State what existing proofs cover and which representative cases now suffice.
   Identify new conditions, uniform estimates, or constructions that still need proof.
3. Name the hardest remaining step. Explain whether the new form makes an existing method applicable to that step.
   For example, a reduction to two endpoints can remove all interior parameter checks.
   Each endpoint may still need a bound uniform in dimension. Writing that the same family has finite supremum leaves this obligation open.

Distinguish case coverage from your estimate of overall proof completion.
For coverage, name the unit and denominator. Three proved cases out of four exhaustive cases give 75% case coverage.
State which proof obligations remain in the fourth case.

For overall completion, identify a recorded route to the exact target. Distinguish supported steps, missing deductions, and the hardest gap.
If the remaining difficulty can be assessed, give a rough range. Label it as your judgment.
Explain the evidence for the upper estimate and the obstacle behind the lower estimate.
Identify the route behind this range and whether alternatives avoid the same obstacle.

If the route to the target or the remaining difficulty is unclear, say that you cannot yet estimate overall completion.
Report the results, the gap, and the first useful check.
Round counts, lemma counts, and route probabilities cannot measure overall completion.

For example, suppose a reduction leaves one boundary term. A bound already holds for nearby parameters.
You might estimate overall completion at 50%–70%. The upper estimate assumes that the bound extends to the boundary.
The lower estimate allows for the need to find a new construction.

## Compare chances under the same conditions

1. Define success. A request to prove a claim needs an admitted proof. A request to settle it also permits an admitted refutation.
   For routes to a lemma, use that lemma as the common target. Relate any intermediate target to the original claim.
2. Use the user's round limits, pair allowances, and restrictions for the estimate.
   Without a specified count, assume two research rounds per route. For a new estimate with unspecified round limits, use current project rules. Use round defaults for any remaining limits. Do not carry expired exceptions forward. Estimates start no research and use no actual budget.
   Include necessary subtasks in each route's budget. Compare routes with the same starting evidence, success conditions, and budget.
   List estimates under different conditions separately. Before ranking those routes, estimate each one under common conditions.
3. For each route, identify its strongest support, likely point of failure, and a check that could change your judgment.
   Use admitted lemmas, proved special cases, or obstacles from recorded attempts.
   When evidence permits, give a rough probability range as your judgment.
   If you cannot estimate the probability yet, identify the missing evidence and report that the chance is unknown.
4. Recommend a route and its first check. Explain what outcome would change your choice.
   A quick test can rule out a family of constructions even on a route with little chance of success.

For example, compare two ways to prove the same boundary lemma within two rounds.

| Route | Estimated chance | Evidence and first check |
| --- | --- | --- |
| Extend a known bound | 30%–50% | The bound holds away from the boundary. Test whether its constant increases without bound as the parameter approaches the boundary. |
| Use an auxiliary construction | Unknown | The boundary value is still unknown in the simplest case. Check the proposed construction in that case. |

Routes can succeed together or depend on the same lemma. Their probabilities need not add up to 100%.
Use admission records for mathematical conclusions. Keep new deductions open until admission. Estimates cannot establish a mathematical claim.

When the user asks for results, overall progress, and route estimates together, present them in that order. For route estimates alone, apply the steps above directly. End with the next useful check.

## Check earlier forecasts

Follow these steps only when the user asks to review an earlier forecast.
Use the earlier reply or saved summary to identify the route, target version, success conditions, and assumed budget.
If the forecast or its conditions are unavailable, state what is missing. You can still report progress from fixed records.
Do not reconstruct a past probability, target, or budget from your present judgment.

Check route, task, and pair records for the resources the route and its necessary subtasks actually received.
Identify the assigned pairs, formal submission allowances, tests, and results. If the records are incomplete, state what you can confirm.
Elapsed project rounds alone cannot establish that the route received the assumed resources.

For example, suppose route A had an estimated 30%–50% chance of proving L in two rounds.
If both rounds went to B, report A as untested. If A received only part of its budget, state that allocation.
Use fixed records to report early success or a target still open when the budget ran out.
Budget exhaustion alone cannot establish impossibility. One outcome cannot establish the reliability of probability ranges.

Evidence from another route can change the forecast for A even if A was untested.
For example, cite B's verified result if it shows that a bound required by A fails at the boundary.
Explain what evidence changes your probability range. For a change in target, restrictions, or budget, give a separate forecast.

## Save or cite a summary

Save a Markdown file only when the user explicitly requests it. Use the project root for relative paths.
For explicit continuation, keep any original save permission and location within the current request.
Continuation alone gives no new permission to write. Apply a new save request within its scope.

- Assign a name under the table below only if none was assigned.
- If you verify a partial file from this save, keep its contents and complete it in place.
- If only notification remains, verify the saved version and report its path. Do not assign another `PROGRESS` number.
- Resolve path conflicts, uncertain ownership, and external changes first. Never overwrite fixed evidence or another person's changes.
  For a file with another purpose, require explicit permission to update or replace it.

| Save request | Destination |
| --- | --- |
| No location specified | Use `progress_summaries/` in the project root. The first file is `progress_summaries/PROGRESS001.md`. |
| Specified directory | Use the next automatic filename in that directory. |
| Specified file | Use the requested path. Replace an existing file only on an explicit request to update or replace it. If the intent is unclear, ask before replacement. |

For automatic names, start at `PROGRESS001.md` or add one to the highest existing `PROGRESS` number in the destination directory.
Create directories only when saving. If the requested path conflicts with a handoff, graph record, or fixed evidence, choose another file.
Report the path actually used.

On a request to save an earlier reply, preserve that reply's cutoff, evidence, and estimates.
If the original reply is missing or incomplete, report what is missing. Do not substitute a new estimate for the original.

A later task can cite the summary to locate the fixed admission evidence. Give each role only content its task permits.
Keep earlier routes and assessments out of independent route review drafts.
For independent work in a redo, exclude any results or comparisons outside that round's permitted inputs.
