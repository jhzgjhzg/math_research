# Targets and problem selection records

Version: 2.0.0

The controller uses these rules to confirm topics, assign target identifiers, or determine the default first topic. They also cover selection inputs and revisions of selected targets. Separate candidate follow-up from target confirmation.

## Confirm and record selected problems

Create `pre/target.md` only when the user explicitly selects a problem in the conversation.
Use the same list for later selections and changes.
"Check the literature for problem 4 again" requests a further check. "I choose problem 4" confirms a selection.
If several reports have that number, use the conversation to identify the entry.
Ask only if the report or problem number remains unclear.

The user can adjust the scope, add hypotheses, or combine proposals before confirmation.
Assign identifiers and revisions across the project. Check both the selection list and formal research records.
Check the report and candidate numbers, applicable corrections, and the user's final requirements.

Give each confirmed target a separate section that the reader can understand on its own.
For an unchanged selection, copy the candidate statement. Include any shared definitions, notation, and hypotheses it needs.
For a change of scope or a combination, reuse only applicable passages. Check each part against the final request.

- Identify the target and revision, confirmation date, report paths, candidate numbers, and applicable corrections.
- Record the complete statement, objects, definitions, quantifiers, hypotheses, scope, conclusion, and additional requirements.
- Record the user's changes, including combined candidates and all their sources.
- Identify the order, method and material restrictions, and preferences.
- Keep only the background necessary to understand the target and start work.
  Summarize the value, known limits, main sources, first check, and outstanding doubts.
  Cite the report entries for the detailed history, searches, and comparisons.

Distinguish admitted facts, literature leads, and suggestions. A copy keeps the original admission status.
If the user confirms only a direction, record its scope and missing information.
Before research, check the specified material for any missing condition that affects the statement.
Ask the user only about choices that remain necessary. Do not add an unconfirmed hypothesis.

If the mathematics changes, keep the old text. Append a revision under the next section.
For changes only to priority, citations, or suggested routes, record the change without a new target revision.
If the user withdraws a problem, keep the entry and its historical references.
Apply the latest instructions to future selections and rounds.

Explain how report corrections affect selected problems. Keep their meaning unchanged unless the user confirms a change.

For example, the user selects problems 2 and 4 from `PRE001` and gives problem 4 priority.
In a new project, you can record problem 4 as `T001@r1` and problem 2 as `T002@r1`.

This leaves both problems in the list without a research round.
If the user also requests research, first verify selected inputs, existing evidence, and start conditions. Otherwise, stop after the list update.

## Target identifiers and revisions

Assign target identifiers and revision numbers across the project.
Before you assign a new identifier or revision, check the formal research records and `pre/target.md` if present.
For this check, read only the necessary identifiers, revision numbers, and fixed source references.
Keep the identifier for the same target. Give each new target a unique identifier.

Each revision identifies one mathematical statement. Keep its fixed source.
For a change to the hypotheses, scope, or conclusion, add one to the highest revision number for that target.
Record the revision from which the change starts. This can be an earlier revision.

For example, the list shows `T001@r1` and a round already uses `T001@r2`.
A different change to `T001@r1` gives `T001@r3`. Record `T001@r1` as its source.

For example, `T001@r1` asks for a proof of $P(d)$ for every integer $d \ge 3$.
If the user says "Start with $d=3$", give that subtarget its own identifier, such as `T003@r1`.
A proof of $P(3)$ alone leaves the general claim open.
If the user limits the main target to $d=3$, record a revision, such as `T001@r2`.
Determine the result for this revision under `handoff.md`. Do not extend it to the original scope.

## Start research on selected problems

If the user selects a topic and requests research, first fix the user's choice.
Use the specified revision or, by default, the last revision the user confirmed.
If the request identifies one problem, use it without further confirmation.

If research has no specified claim or identifiable active target, check valid choices and order in `pre/target.md`. In a new project with 1 confirmed topic, use it directly. If the list or valid choices are missing and the target is unclear, ask the user. Do not select a candidate yourself.

For several selected problems, start with the user's first priority.
If the first problem is unclear, ask which one to start.
Work only on that problem unless the user authorizes research on others.
If the user requests continuation of existing work, use the recorded agreement and its applicable changes.
For a separate claim, skip the selection content unless the user cites it.

Check round start conditions. Specify the main target, first round target, additional requirements, and budget. If the user only wants a truth decision and current usable evidence settles it, explain the evidence. Report 0 completed rounds.

For a first round without a prior handoff, set `input_handoff_ref` to `null`. A selection report such as `PRE001.md` and `pre/target.md` cannot replace a prior handoff or fact graph. Continue project round numbers across topic changes.

## Limits on inputs from problem selection

From `pre/`, read only the selected entry, corresponding report passages, applicable corrections, and necessary source records.
Read the specified original texts within their permissions.
For reused inputs, check current permissions and support restrictions under `evidence.md` and `materials.md`. Include indirect dependencies.
Read an individual researcher's record only if the user requests it.
A reference to another problem does not authorize research on it.

| Round record | Inputs from problem selection |
| --- | --- |
| `PROBLEM.md` | Give the full statement, identifier, and revision for this round. If the target matches the confirmed version, you can copy its statement. For a subtarget, explain its relation to the main target and identify missing deductions. |
| `ROUND.yaml` | Record the user's exact request, the main target version, the report and problem numbers, user changes, and restrictions. Specify the permitted inputs. Keep the necessary extracts or fixed source locations for a redo. |
| `ROUTES.md` | Identify the routes and first checks you select, their sources, and the steps that still need proof. |
| `research_papers/` | Under `literature.md`, record source versions, exact locations, and admission evidence. |

If the round target is the main target, cite its fixed `PROBLEM.md` version in `ROUND.yaml`.
Otherwise, keep the main target text or a fixed reference in the agreement.
Later edits to `pre/target.md` do not change the fixed input.
The path to that file or a target number alone cannot identify the original input.
