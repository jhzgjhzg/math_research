# Task continuation and research round status

Version: 2.1.1

For progress queries, stay within read-only limits. For handoff checks, use status criteria without old execution records. On an immediate stop request, stop new work first. Do not continue execution to read additional rules.

## Locate the next step after authorization

The controller uses this section only after the entry checks and authorization for the task. This section gives no permission to resume.
For a route review, progress summary, or separate paper task, no decision about past completion is necessary.
For a summary, check only the original question, scope, and answer here. Use `progress.md` for evidence and saving.

For a round, also do all mandatory round checks below. For a sequence, check the agreement, handoffs, and cumulative usage.

Check only the records and permitted inputs necessary for the requested step. Use shared records as necessary.
If fixed evidence is sufficient, do not read more history.

1. Identify the original task, request, and delivery requirements.
2. Check fixed inputs, cutoff, agreements, exceptions, and changes in effect.
3. Distinguish an action that did not occur from a missing record of an action.
4. Verify completed assignments, fixed versions, usage, and open items.
5. Identify the decisions that changes in restrictions or evidence affect.
6. Do only the requested steps that meet their conditions in the original task.

For interrupted review or paper setup, check missing items in the original order. Keep the assigned identifier.
Assign the first number under the original request only if you can confirm that no number was assigned.
If identity is uncertain, resolve it before setup. A conversation summary needs no number. Use the round rules below for round setup.

Use drafts and checkpoints to locate work. A missing checkpoint does not prevent continuation. Use messages for coordination only.
Check formal evidence for limits, permissions, verdicts, publication, delivery, and specific doubts. Verify disputed steps first.

Other authorized work can continue independently. Keep earlier tasks separate. Never combine their personnel, verdicts, or allowances.
Do not fill gaps in old records with current values. Group questions that only the user can resolve.

Keep the original delivery. Apply the task rules for requested corrections or revisions.
If the requested result already exists, give the result or its location. Explain applicable limits from earlier verdicts or remaining capacity.
Do not repeat assignments, deliveries, charges, or publication.

## Check pairs, usage, and publication

For a round or separate paper task, use the applicable rows. Use `pair.md` for receipt criteria and `publication.md` for publication order.

| Evidence | Next action |
| --- | --- |
| Fixed submission without formal delivery | Check authorization and remaining capacity. Arrange only the missing delivery. |
| Uncertain receipt of the fixed version and request for a formal verdict | Check the receipt or equivalent platform evidence. If necessary, ask that pair's verifier. Withhold disputed capacity. Never send the submission again as a test. |
| Receipt with review still in progress | Finish the same fixed version, even at the submission limit. Count the original receipt once. |
| Formal verdict with a missing event or usage entry | Check the verdict and receipt. Supply only missing records. Never enter `INCOMPLETE` for an absent verdict. |
| Admission with uncertain publication status | Compare fixed admissions, the graph pointer, manifests, index, and events. Verify which results await publication and which were published or reused. |

The sections from "Current round and applicable record" to the end apply only to research rounds.

## Current round and applicable record

`PAUSE` is the only `run_status` value. Omit `run_status` during ordinary work and completion without interruption.
Keep established mathematical results when a pause occurs.

Use `CURRENT.yaml.current_round` to locate the current round.
If `latest_handoff` points to an earlier round, that handoff gives no decision for the current round.
Check the round identifier in the latest applicable record in `final/RESULT.yaml`.

- If `run_status: PAUSE` applies, the round remains paused, even if the record includes `PROVED`.
  Do not count the round as complete. Both recovery conditions below still apply.
- If the round identifier matches and no pause applies, `record_type: ROUND_END` establishes normal completion.
  A missing `result_status` alone is no reason to add a pause.
  Normal closure determines execution status only. A completion count also requires handoff verification.
  A delayed `latest_handoff` alone is no interruption. After verification of completeness, the controller with handoff maintenance permission corrects it.
- For mathematical results, also check `result_status`, `result_scope`, and fixed admission evidence. Status checks alone require no detailed result or handoff procedure.

For redo eligibility outside the current round, take only necessary fields from the original `final/RESULT.yaml`. Check record order, round number, closure declaration, and effective pauses. Without clear normal closure, do not start a redo. This read-only check excludes record updates, handoff repairs, and recovery.

Determine execution status, mathematical result, handoff completeness, and completion count separately. After normal closure with an incomplete handoff, first complete that handoff. Do not treat it as a pause or another round.

## Immediate stop and minimum records

Use these steps for an immediate stop request or a subagent model configuration error.
Also apply these steps if contributed material requirements in `controller.md` stop an active research round.

1. Stop new work in the entire round.
2. Check the scope of this stop notice. Send a stop request to active subagents in the round that have no notice yet.
3. Save the minimum available pause information in `final/RESULT.yaml`. For an applicable record of the same interruption, preserve the original time and evidence. Complete only verifiable omissions.

Record the round, `run_status: PAUSE`, trigger, actual record time, and handoff completeness.
Include known results, their evidence, the last reliable graph, pending work, exact versions, used submissions, missing files, and next action.
If a value is unknown, do not include its field. Record the missing information.
Do not wait for a checkpoint, unfinished work, a full handoff, a PDF, or cleanup.

For a subagent model configuration error, set `pause_reason: SUBAGENT_MODEL_CONFIG_ERROR`. Include the error in the pause record.
If Codex rejects a launch, the request itself uses no pair slot or formal submission.
After reporting the error, wait for the user to request continuation of this round before resuming it.

## Record a previous interruption

If the user reports an earlier interruption, add `PAUSE` to the identified round directly.
Use `pause_basis: USER_REPORTED_INTERRUPTION`.
If the user reports a usage limit, record `pause_reason: USAGE_LIMIT`.
Do not make a search necessary for this entry.
The user's interruption report permits a pause entry when previous files are inaccessible.

At new-round startup, limit the search to the user's ending messages and the accessible handoff records for the round.
Only if there is no structured ending declaration, check the context of the result and pause keywords.
For this check, the message must identify the round. It must announce one of the four mathematical results or a pause.
Ignore templates, rule definitions, hypothetical statements, local lemma verdicts, other rounds, and intermediate progress.

If an actual search finds no valid ending declaration, you can add a pause entry.
Only in this case, use `pause_basis: ENDING_KEYWORD_NOT_FOUND`. Record `search_scope`.
An access failure alone cannot establish that the search found no declaration.
If no records are accessible, do not claim a search without a match.

Record `pause_basis`, the known `pause_reason`, `recorded_at`, and the round or session that makes the entry.
Record access limits.
Before the administrative addition, keep earlier result information or a clear historical copy.

If there is no previous result file, create a minimum record. Identify it as an entry made after the interruption.
Do not invent an interruption time or infer a usage limit from a missing declaration.
Use an event for a simple recovery.
For recovery details beyond the event, use `audit/recovery/RECOVERY_NNN.md`.
Record evidence, unknowns, changes, and the next step.

After you add `PAUSE` with `pause_basis: ENDING_KEYWORD_NOT_FOUND`, apply this confirmation rule.
If the current prompt does not request that round's continuation, ask whether to resume it or start a new round.
This confirmation also applies when the current prompt requests a new round.
After you ask, wait for the user's choice before execution recovery or new-round startup.

## Conditions and steps to resume a round

Recover execution records only when both conditions hold.

- The latest applicable pause record or user report confirms interruption of the round to continue.
- The current task is to continue that same round.

After necessary confirmation, end same round recovery checks if the user selects a new round. Use normal setup for new pairs and budget. Do not reuse the old execution state.
If the intended round is unclear, ask the user before you read execution records.
During recovery, read only the interrupted round's execution records, with the exception below for a sequence.

For fixed inputs, graphs, and shared registers, read only necessary parts within original task limits and current permissions. This gives no access to other rounds' execution records.
For an interrupted proof check, resume the check round with its own pairs and remaining budget.
For a sequence, also check the agreement, handoffs, and cumulative usage as specified below.
Before continuation, use the round's fixed rules under `controller.md`. Apply explicit user changes.

Keep the effective round `subagent_models` and applicable single exceptions. For a confirmed interruption before initial configuration checks, complete them in setup order before first dispatch. For missing old records, explicit changes, or checks after configuration errors, follow the applicable source and effective point. If errors remain, keep the pause.

Start each new subagent in a separate fresh context. Preserve original logical roles, pairs, and usage. Give replacements only necessary permitted fixed records.

1. Verify round identity, setup progress, and budget from formal records. Locate the latest complete target and graph versions. Check the actual selected input graph separately. For partial setup, use the setup checklist. Distinguish actions still necessary from incomplete records. Complete omissions in order. Keep the assigned number, fixed inputs, and usage.
   - If initial publication was due and no published graph exists, finish initial publication in original setup order. After initial publication, complete only supported references, pointers, indexes, or events. Do not create the graph again or roll back the current pointer.
   - Restore a missing graph reference only from the version actually selected at the time. Do not substitute a later graph pointer or handoff graph. First investigate concurrent publication, unreadable required graphs, uncertain versions, or unclear dispatch status.
2. Recover literature admissions and completed verifier verdicts from those records.
3. Check unfinished pairs, fixed submissions, delivery history, review progress, usage, and associated events. Verify existing deliveries and verdicts separately. Complete only actual omissions. Check receipts or equivalent platform evidence first. If necessary, ask the pair's verifier. Withhold disputed capacity until confirmation. Do not test by repeat delivery.
4. If a `CHECKPOINT.yaml` exists, use it only to locate additional work in progress.
5. Separate admitted facts, pending drafts, and incomplete files.
6. Compare graph entry, manifests, index, publication events, and fixed admission records. Distinguish pending publication from incomplete registration after publication. Check completed actions first. Fill only omissions. Missing events or literature identifiers do not prove that publication is pending.
7. If the round has `ROUTES.md`, check for selected project human entries. Even if only handoff remains, check registrations for selected versions. Complete only verifiable omissions. Without an attempt, record only selection. For redos, isolate original and later attempts.
8. Before research resumes, record recovery evidence in `audit/`. Continue in the same round and pair directories. Before a pending first dispatch, verify the input graph reference, model settings, and applicable limits. Then complete the original dispatch.

A missing checkpoint says nothing about pending reviews, budget use, or round completion.
If a fixed submission exists but receipt is uncertain, check formal delivery before you allocate the disputed allowance.

Keep the original round identifier, pair identities, fixed roles, used pair slots, and submission counts.
Continued review of `v03` is review of `v03`.
A formal repair after that review uses `v04`.

Do not reset unknown counts, invent missing verdicts, or accept drafts during recovery.
New mathematical judgments return to the responsible role.
Recovery alone does not make another independent reviewer or new proofs of literature results necessary.

## Optional checkpoints

First check whether a successor can identify the next action from the formal records.

| Information | Source |
| --- | --- |
| Target, rules, exceptions, pairs, and limits | `ROUND.yaml`, its fixed references, and each `TASK.md` |
| Deliveries, counts, and pending reviews | Fixed submissions, receipt records, `audit/EVENTS.jsonl`, and formal reviews |
| Admissions and results that still need publication | Fixed admission records, verifier verdicts, graph manifests, and publication events |

Do not create `CHECKPOINT.yaml` at round start.
Use it only for missing recovery details, such as an open request, an unfinished computation, or the next draft step.
Give the pair, location, and next action as applicable.
Update only entries that change or that you resolve. Routine events require no checkpoint update.

Before a planned interruption, add any necessary recovery details absent from formal records.
On an immediate stop request, stop new work at once. Keep minimum pause information.
A handoff can be complete without a checkpoint.

Preserve previous pause records on recovery. Archive an earlier handoff immediately before replacement under the common procedure.
Do not add a new run-status value for recovery or completion without interruption.

## Interruptions in a sequence

If the active round pauses, stop the sequence. Record its `PAUSE` under the rules above.
This includes a user stop request, a platform usage limit that interrupts work, or a subagent model configuration error.
Count the paused round only after it ends normally and its handoff is complete.

Report the number of completed rounds, the interrupted round, and the cause.
If only the user can supply missing information or a decision that blocks further research, state what you need.
Wait for the user's answer in that case.

On recovery, use `ROUND.yaml` to find the original agreement. Read that entry and all later changes.
Apply the latest instruction in effect for each item, including the stopping point.
Check handoffs for all rounds in this request. Calculate cumulative usage and balances from formal records under `sequence.md`.

Use the fixed target versions and the order in the agreement, including changes in effect.
Check the limits for each problem and the sequence. Reconstruct actual use separately from the plan for later checks.
For uncertain delivery, verify it under `pair.md` before allocation of remaining capacity.
After interruption between topics, use `sequence.md` and the agreed conditions to select the next topic. Count each eligible round only once.

| Where work stopped | Action |
| --- | --- |
| During a round, including partial setup after number allocation | Check the two recovery conditions above. Continue with existing pairs and remaining capacity. After handoff, apply stop conditions under `sequence.md`. |
| Between rounds | Verify completed handoffs and pointers. For a delayed pointer alone, correct only that pointer. Start the next round only after confirmation of authorization and sequence transition conditions. |
| After the final handoff, with only the report due | Use the completed handoffs and the agreement in effect to give the final report. |

If the user requests only completion of this round, first record the new stop point under `sequence.md`. Then continue.
Stop after that round's handoff. If work stops again before the handoff, use the recorded stopping point on recovery.
