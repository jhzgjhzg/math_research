# Independent redo of a completed round

Version: 2.0.0

Use only for an explicit redo of a normally closed round. The controller selects historical inputs and the time for comparison. Independent roles take only isolation rules and authorized inputs. The targeted check pair takes only its check and isolation rules.

## Fixed historical inputs

A redo requires an explicit user request to repeat a normally closed round. For a request to continue an interrupted round, resume that round.
Use normal setup for a new number, new pairs, and a new budget. Select models for the new task. Each pair starts at `v01`. Preserve all records, pending reviews, and usage in the original and subsequent rounds.

For example, after `R010`, a redo of `R003` becomes `R011`. The previous round in execution order is still `R010`.

Before setup, the controller checks current round conditions for a new start and the original round's closure separately. For the same round, reuse verified status if still applicable. Otherwise, check only the latest applicable original records against the status criteria. The prior handoff for the original round cannot prove its closure.

Do not start a redo during an effective pause or without confirmation of normal closure. To check eligibility, do not inspect original results, record a missing pause, change pointers, or resume the original round. Withhold original outputs from independent roles. After a redo interruption, check continuation conditions for the new round.

1. Use the original `ROUND.yaml` to locate the fixed target, user requirements, project rules, exceptions, input graph, and input handoff.
2. Read the handoff version that the original round used. A redo of the first round uses its initial question and requirements.
3. Use the original fixed input graph by default, even if a paper task published a graph between rounds.
   For example, `R002` ended at `G0010`. The next round, `R003`, started at `G0011`. A redo of `R003` uses `G0011` by default.
   Use `G0010` only if the user explicitly selects that earlier state.
4. Use the original round's fixed project rules and exceptions. Record the selected rules under `controller.md`.
   Apply current material permissions and any other use restrictions that cover this task.
5. Read the original round's human comments under `controller.md`. List earlier conclusions in comments as claims to check.
6. For the new `ROUND.yaml`, identify the original round for `redo_of`, selected inputs, and each explicit user adjustment.
   Identify any change to the historical inputs that current use restrictions require.

For a selected problem, use only the selection inputs permitted at the start of the original round.
Exclude later solutions, route assessments, and comparisons from independent work.
Do not give independent roles the entire original `ROUTES.md` to reconstruct selection inputs.
Do not infer a missing version from the current selection list.

If you cannot establish a necessary fixed input, including selection material, identify the missing record.
Ask the user to supply or confirm the historical inputs before you proceed.

`CURRENT.yaml.current_fact_head` still points to the project fact graph entry. `HEAD.yaml` still points to the current graph. Historical inputs limit only this work. Do not change graph or handoff pointers to match them.
After external interruption, apply the pause and continuation rules in `recovery.md` to the new round. Retain usage and input limits.

Keep three versions separate. The previous execution determines round number continuity. Fixed original inputs determine the independent starting point. The current graph at publication determines duplicate checks and the parent of the new manifest.

## Inputs for independent work

Read only the necessary fields and exact fact and support versions in the historical manifest.
Follow dependencies within that same manifest. Check each selected fact and support for current availability and use restrictions.
Exclude withdrawn or invalid support. A later proof of the same fact cannot replace it in the starting material.

For a contributed item, supply its permitted fixed manuscript and current permissions.
Exclude attempt results that the original or later tasks added to `human/STATUS.md`.

At startup, skip the original round's own handoff, route outcomes, submissions, reviews, and paper.
Exclude facts, proofs, and deductions that the original round or subsequent rounds and paper tasks added.
Later handoffs, papers, progress summaries, and use records can disclose the same material. Keep it out of independent assignments.

Each independent researcher, worker, and verifier applies these limits in a separate fresh context. Apply isolation within this assignment. Do not start another set of roles.
Specify each role's reading limits in the task records. Supply only permitted historical inputs, applicable rules, and permitted human notes.

Researchers can search sources independently. Pairs can develop new proofs through the usual admission channels.
Record the actual source or deduction even if it gives the same result again.

Prevent access to later support through indexes, the current graph, unfiltered tool output, complete use records, or messages. The controller supplies only authorized status information and evidence. In each pair's `TASK.md`, list permitted support or fixed evidence for each premise.

## Targeted checks and timing of comparisons

If a note identifies an old proof step, assign a targeted check to a fixed pair in the redo.
For old draft permissions, see `proof-check.md`. Use the pair's formal review procedure for the check report.
Charge the pair and its formal submissions to the redo budget.

Keep the old text and comparison findings from pairs that still work independently.
This includes passages from human notes that disclose the excluded work.
Record the actual dependencies of each finding. Apply any change in support availability or permission to the affected work.
Compare each independent result only after its evidence and admission record are fixed.
Compare the round's overall results after the corresponding independent work is fixed.

After admission, duplicate checks, and publication, you can give another independent pair a proof from this round's permitted inputs. The proof must be independent. A common fact identifier gives no access to other proofs. Preserve separate use limits for actual dependencies and comparison conclusions.

## Results, handoff, and next round

Determine results within independent input limits. A failed reproduction alone cannot reverse an earlier verdict. Separate independent results, targeted checks or comparisons, and current status of the earlier verdict in the handoff. Normal closure completes one requested redo attempt even with an open result.

The output graph is the full current graph. Subsequent ordinary rounds use the latest handoff and current graph with ordinary rules, budgets, and scope. Do not extend historical input limits automatically to new requests.
