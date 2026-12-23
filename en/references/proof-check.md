# Checks of specified proofs or steps

Version: 2.0.1

First distinguish a verdict query, a check of an original proof, and a new proof. For a verdict query alone, check the original verdict and effective corrections without a new round.

## Controller tasks and inputs

| Condition | Action |
| --- | --- |
| The user requests a separate check of a specified proof or step. | This authorizes 1 new check round. Check the proof even if another proof exists. If the version is unclear, ask first. |
| The user specifies an old draft or step in a redo. | Assign a dedicated pair within the redo. Count the pair and formal submissions against redo limits. Do not open another round or add a budget. |
| Normal submission, rework, or repeat review in the current task | Keep the task and pair. Apply the existing submission rules. |
| The user asks to finish an interrupted check round. | Verify recovery conditions. Continue that round with the pending version, pair, and usage. |

For a standalone check, use the latest applicable handoff, current graph, rules, and material permissions for an ordinary new round. Record the following once during normal round setup and dispatch.

- In `ROUND.yaml`, specify the requested proof or step in the user request. Omit `redo_of`.
- In `PROBLEM.md`, state the mathematical claim, hypotheses, scope of checks, and fixed evidence locations.
- In the pair's `TASK.md`, limit access to the old draft and dependencies. Use the new round's pairs and budget. Defaults permit up to 4 pairs and 4 formal submissions per pair, including the first. Apply user limits within scope. Sequence round limits and cumulative limits also apply.

Preserve the original round's submissions, reviews, handoff, and usage. For a targeted redo check, add only pair permissions and check requirements. Keep redo targets, `redo_of`, and independent inputs.

For example, the latest round is `R041`. The user requests a check of the last step of Lemma 4 in `R037P03/v02`.
Start `R042` with `R041` as the preceding round. Pair `R042P01` starts at `v01`, even if `R037P03` used all four submissions.

## Access to an earlier submission

In the pair's `TASK.md`, the controller specifies permitted fixed submissions, passages, necessary context, and dependencies. Supply only the specified material within permissions. Each member reads it in a separate fresh context.

The old draft can be an unaccepted submission. Read only within scope. Preserve each claim's admission status. Isolate the draft, associated comments, additional proofs, and check results from other independent roles.

## Worker checks of the original argument

For a standalone or targeted check, cite the exact location of each specified step in the fixed proof.
Use the original definitions, hypotheses, and conventions to interpret the argument.
Identify the premises of each specified step. Explain whether the conclusion follows.
If the rules differ, distinguish what the proof establishes from what the current task permits.

An earlier verdict or another proof of the claim cannot justify the specified step.
Exclude support that depends directly or indirectly on that step.
Distinguish the original argument from any repair that you propose.
Include these findings in the fixed report for your verifier. New deductions require `DERIVED` admission.

If the user also requests repair, supply a separate complete proof within authorization and budget. Include a proof idea with the check report and each revision. Deliver each formally.

## Verifier verdict and controller handoff

In the pair's `REVIEW.md`, the verifier records these three decisions separately. Report each to the controller within actual scope. Include verdict reasons, open doubts, alternative support, and its use. State admission scope for new derivations separately.

| Decision | Evidence |
| --- | --- |
| Acceptance of the check report | The pair verifier's formal verdict on that fixed version. |
| Gaps in the specified original proof | Check the original argument under the rules then in effect. Do not substitute later repairs. |
| Completion of the check | Compare checked steps with the full specified scope. List missing material and unfinished checks. |

A report that identifies a gap can receive `ACCEPT`. A gap alone does not justify `DISPROVED`. The controller checks all three decisions and versions. Determine the round's mathematical result separately from permitted admission evidence.

- For a standalone check, specify the scope in `result_scope`. With a permitted independent proof, the claim can be `PROVED`. For a check alone, stop after the round handoff.
- For a targeted redo check, list the three decisions, actual dependencies, effects, and current original verdict separately. Do this only in `scope_note` and the handoff. Do not overwrite the independent redo's `result_scope`, `result_status`, or `basis_fact_ids` with isolated material. Do not close the round separately for this check.
