# Results and handoffs

Version: 2.0.2

At round end, the controller checks results, completes the handoff, and publishes it. For startup, historical summaries, or handoff checks, use only the applicable read and verification rules. A closure record query does not trigger a new handoff.

## Mathematical result for the exact target

In `final/RESULT.yaml`, `result_status` applies only to the round's fixed target within its `result_scope`.
For an ordinary round, assess cumulative progress for the exact target version by default.
List new results for this round separately. Count a project derivation as a new claim only after admission and duplicate checks under `publication.md`.

Check paper originality claims under `originality.md`. Cite this round's formal records for verdicts in this round. Incomplete originality checks affect applicable statements and delivery. They do not change mathematical results.

| Result | Required evidence |
| --- | --- |
| `PROVED` | An admitted proof or an exact literature result establishes the round's target. |
| `DISPROVED` | An admitted refutation applies to the round's target. A counterexample must satisfy its hypotheses and violate its conclusion. |
| `PARTIALLY_RESOLVED` | The round's target remains open. At least one admitted project result satisfies the partial-result policy. |
| `UNRESOLVED` | The round's target remains open. No admitted project result satisfies the partial-result policy. |

Partial results include a restricted result, a substantial lemma, a weaker conclusion, or a result for some parameter values.
A rigorous reduction can also qualify. State any extra hypotheses.

If the result status is unknown, omit `result_status`. Record the missing evidence.
Proof failure, budget exhaustion, and an unsuccessful search do not establish proof or refutation.
Report progress on extra requests separately, including a new proof under method restrictions or a stronger result.

Verdicts, claim admissions, and delivery status cannot replace mathematical results. Trace any literature correspondence that settles the main target to fixed evidence. Use unadmitted ideas only as candidate targets.

## Checks, independent redos, subgoals, and additional requirements

For a standalone check, specify check scope in `result_scope`. Keep the report verdict, original gaps, check completion, and mathematical result separate. In `final/START_HERE.md`, explain current evidence for the claim and its effect on the main project target.

For a redo, apply the four mathematical result criteria above only within the independent scope.
Use only permitted historical evidence and evidence independently admitted from permitted inputs in this round.
In `RESULT.yaml`, record the following information.

- In `result_scope`, identify the original round, actual historical inputs, and applicable restrictions.
- In `basis_fact_ids` and the evidence locations, identify the facts and exact support or fixed evidence used within this scope.
- In `scope_note` and the handoff, distinguish the independent result from findings of targeted checks or comparisons.
  Give the current status of the original verdict separately.
- Use publication results under `publication.md` for `new_results_this_round`. Record reproductions separately. Count a new proof as new support.

For example, a redo can end as `UNRESOLVED` even if the original round ended as `PROVED`.
Failure to reproduce the result leaves the original verdict in force unless formal examination changes its basis.
Report findings from checks of excluded evidence with their actual scope and dependencies. They cannot establish independent reproduction.

For example, independent work leaves the claim open with no qualifying partial result. A targeted check report can receive `ACCEPT` and confirm the original proof. The independent result remains `UNRESOLVED`. In `scope_note` and the handoff, separately record the report verdict, original gaps, and completion. Include actual evidence and the validity of the original verdict.

For a selected problem or a problem in a sequence, use its main target as the original claim.
Before a round ends, check the fixed version of that claim and its hypotheses.
Use only admitted evidence that remains available and meets the restrictions. Check each additional requirement separately.

A subtarget can be `PROVED` or `DISPROVED`.
This settles the original claim only if admitted evidence shows how the result proves or refutes that claim.
If other evidence settles the original claim, keep the result for any subtarget that remains open.
In `final/START_HERE.md`, record the round result, the original claim's result, and the status of each additional requirement separately.

If the original claim requires a new derivation from a subtarget, check round limits, cumulative limits, and all reserves.
Assign it to a fixed pair only if those limits and reserves permit the work.
Record any open step in `final/FRONTIER.md`.

## When and how to end a round

For a standalone proof check, complete the round when the pair finishes the check.
A proof of the claim alone does not complete that check.
For other rounds, complete the round when you settle the target or finish the assigned tasks.
Before you end work on that problem, check for outstanding requirements.
Also complete any round at the agreed boundary or when the budget cannot cover any remaining task.

Before you close a problem at its limit, identify the goals and additional requirements that remain open.
Record completed and outstanding work in the handoff.

Pair or formal submission budget exhaustion is not an interruption.
For external interruptions such as platform usage limits, follow `recovery.md`.
Unresolved specifications or conflicts can also end the affected work with a clear explanation.
For completion without interruption, use only necessary pair slots and actual outputs. A paper or PDF is optional.

Complete necessary reviews before handoff. Reuse checks only with unchanged scope, version, evidence, and applicability. Before any replacement, check the archive under the next section. This applies to normal closure, repairs, and closure after recovery.

1. Record the actual reason for completion.
2. Collect formal outcomes and unfinished tasks.
3. Check pending admitted results for duplicates under `publication.md`.
4. Publish any changes from that comparison.
5. Check the target version and output graph against `ROUND.yaml`. Use the complete current graph, even after a redo.
6. Prepare the 3 handoff files below. Before replacement, archive and verify the previous handoff. Then write the new version.
7. Check the results, scope, versions, verdicts, counts, open work, and evidence paths against the original records.
8. Check both fixed references and their records from the project root as specified below.
9. Publish the actual ending declaration in `final/RESULT.yaml`. Include the outcome of the completeness check.
10. Verify this handoff under the completeness and pointer rules below. Set `CURRENT.yaml.latest_handoff` to this version only when update conditions hold.
11. Under `controller.md`, create or keep this round's `human.md` beside `final/`.
12. Keep the actual paper and computation outputs with their source records.
13. Before cleanup, move necessary evidence from `temp/` to stable locations.
14. Delete only temporary material that is safe to remove.

Keep failed proofs, rejected submissions, reviews, graph versions, and drafts necessary for recovery.
Preserve code necessary for review or computation.
Do not delete user papers as temporary material.
Start another round only if the user's instruction or an existing agreement permits it.

## Archives, three handoff files, and two fixed references

### Archive the previous handoff before replacement

If a new handoff replaces an earlier handoff, keep the earlier one in `audit/handoffs/HNNN/`.
When a replacement occurs, create that history directory.
Keep previous pause records and all referenced problem and graph versions.
After archival, resolve both fixed paths from the project root.
Check that `input_handoff_ref` still identifies the exact handoff in use.

Identify the earlier version by original round, actual closure or pause record, and fixed references. Save all existing files for that handoff. Preserve copies in the old five-file format where applicable. Identify omissions.

If the same version already has an archive, check that copy. After interruption, complete only verifiable omissions. Do not allocate another number or mix old and new files. If necessary old records are unrecoverable, suspend replacement. Report the gap. Do not archive for first handoff or read-only queries.

### Prepare the new handoff

| Handoff file | Contents |
| --- | --- |
| `START_HERE.md` | Target, exact result from `RESULT.yaml`, key facts, this round's changes, route outcomes, limits, next actions, and reading paths. |
| `RESULT.yaml` | Ending declaration, fixed problem and graph references, result evidence, scope, remaining obligations, issues, and handoff completeness. |
| `FRONTIER.md` | Open proof obligations, route outcomes, accepted partial results and conditions, failed steps, source requests, issues, and candidate targets. |

Use the following fields for known information in `RESULT.yaml`.

- `record_type: ROUND_END`, `round_id`, `recorded_at`, `target_id`, `target_revision`, `problem_ref`.
- `result_status`, `result_scope`, `basis_fact_ids`, and evidence locations.
- `new_results_this_round`, `scope_note`, `remaining_obligations`.
- `source_graph_id`, `source_graph_ref`, `issues`, `handoff_complete`, `missing_files`.
- When applicable, supply the pause and recovery fields under `recovery.md`.

Use a clear literature correspondence or verifier verdict as the result basis.
Keep changes in `START_HERE.md` and evidence paths in the existing records.

Assign stable identifiers to open items in `final/FRONTIER.md`. Cite them in `final/RESULT.yaml`. Keep specific reasons, scope, and evidence to check for `MISSING_SPECIFICATION` and `LITERATURE_CONFLICT`. For remaining doubts, identify the effect and next check.

Use both references in each new ending record. Keep the original files outside `final/`.
For new handoffs, omit `final/PROBLEM.md` and `final/FACTS.ref.yaml`.
This example shows only the fields for the handoff check in `R008`.

```yaml
record_type: ROUND_END
round_id: R008
recorded_at: "2026-12-16T18:00:00+08:00"
target_id: T001
target_revision: r3
problem_ref: rounds/2026_12_16_round008/PROBLEM_r02.md
source_graph_id: G0010
source_graph_ref: fact_graph/graphs/G0010.json
handoff_complete: true
missing_files: []
```

1. Open `problem_ref` from the project root. Check the statement, target ID, and revision against the fixed version in use.
   Here, `r02` identifies the second problem file for this round. The project target revision is `r3`.
2. Open `source_graph_ref` from the project root. Check the complete output manifest and the records it references.
   The graph ID must match `source_graph_id`.
3. Record actual gaps in `handoff_complete` and `missing_files`. For a conflict, identify the expected and actual versions.

Do not use `pre/target.md` or `HEAD.yaml` as fixed references.
For standalone data packages, collect necessary records and evidence under `publication.md`.

## Format and completeness checks

These checks require confirmed round status and apply only to normal closure records. Reuse verified decisions for unchanged records and status. A completeness check does not repeat interruption confirmation, record updates, recovery, or closure.

| Ending record | Check |
| --- | --- |
| Either `problem_ref` or `source_graph_ref` occurs | Require both values, the three handoff files, and both sets of fixed records. |
| Neither field occurs in an earlier five-file handoff | Check the same three files and the copies of `PROBLEM.md` and `FACTS.ref.yaml` in that handoff. Check the target version and the graph ID, manifest, and records there. |
| Unclear format, missing item, broken reference, or conflict | Identify the defect. Do not mark the handoff complete, count the round, or start the next round on this basis. |

Keep earlier handoffs intact. Never combine files from different handoff versions.
Correct omissions under the same round number. Count each eligible round once.
If you resume an older round, keep its fixed inputs. Use both references in its new handoff.

First verify `ROUND_END`, round number, and any effective `PAUSE`. Check actual files and contents for completeness. Count a complete handoff once only within the applicable scope. A true Boolean value cannot excuse omissions.

Only the controller with handoff maintenance permission can update `latest_handoff`. Check normal closure, matching round number, absence of effective pauses, and completeness. Confirm the latest applicable handoff in execution order. Write only if the pointer differs.

For a delayed pointer alone, correct only the pointer. Do not repeat archive, closure, or count. Historical input reads, old round checks, and read-only queries must not change or reverse the pointer.

## Handoff inputs and subsequent use

The first round has no input handoff. If a required handoff is missing, report the gap.
Do not treat a missing handoff as the start of a new project.

1. Check the latest applicable entry in `RESULT.yaml` for the selected handoff.
   Check the round number, record type, time, pause status, completeness, and missing items.
2. Check files and fixed references against the formats above. For pointer differences, first distinguish the selected historical version from the latest applicable project handoff.
3. Read all of `START_HERE.md`, the fixed problem statement in use, and `FRONTIER.md`.
4. Check the relation to the main target, additional requirements, restrictions, open work, and next action.
   For a standalone proof check, preserve the report verdict, original gaps, check completion, and mathematical result.
   For a redo, also check the independent result, targeted check or comparison scope and evidence, and current original verdict.
5. Read the rest of the ending record except for the lists you can defer below.

You can use tools to select fields from the complete record. Read all fields you do not recognize.
Keep the status, target revision, result, scope, scope notes, references, and gaps.
Include new results, conditions, obligations, issues, restrictions, and additional requests.
If the result is unknown, keep the explanation of the missing evidence.

You can defer long lists such as `basis_fact_ids` if they contain only fact IDs or evidence locations.
Keep the field name and location of each deferred list. Do not treat an unread list as empty.
If a list includes conditions, doubts, or limits, read all of it.
If you cannot separate the fields reliably, read the complete record.
Do not use only the first lines of a file.

Before you use a result, read the necessary entries in any deferred list.
Check the exact statement, support or fixed evidence, and necessary dependencies.
Check current availability, restrictions, and disputes.
Do this also before you declare success, stop early, or skip a problem on existing evidence.

If records disagree or you cannot assess the effect of an omission, read the complete ending record.
Check it against the fixed evidence.
Report unresolved conflicts. Defer actions that depend on them.

The handoff must support a new round without previous execution records or the full conversation history.
Keep unresolved ideas as candidate targets. Only admitted facts can serve as existing premises.

After a redo, the next ordinary round follows the target and frontier in the latest handoff by default.
Use the full current graph and ordinary rules for project requirements, models, budgets, and result scope.
If the user selects an earlier target, read only that target and its necessary frontier from the earlier records.
Use the current graph unless the user explicitly limits the inputs.

At ordinary startup, `problem_ref` permits access only to the specified problem file outside `final/`.
Skip adjacent versions and earlier execution records.
For a new format handoff, verify the handoff graph with `source_graph_ref`. Select the input graph under `round.md`.
These checks grant no additional research access.

Read evidence outside an earlier round's `final/` only for a specific source check or proof check under `proof-check.md`.
Limit selection input reads under `targets.md`.
Before future use of a historical fact, examine its current availability through `CURRENT.yaml`.

Reuse a verified handoff within the same valid context. Recheck affected content only for changed versions, conditions, or doubts. For next round counts and input selection, do not publish or rebuild the preceding handoff again.
