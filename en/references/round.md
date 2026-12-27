# Research round setup

Version: 2.1.0

The controller initializes each authorized new round once. After interrupted setup, check and complete missing items only with permission to continue that round. Status checks, progress queries, recovery, and handoff repairs do not start new rounds.

## Start conditions and inputs

First check the requested target, limits, changes, user reports of interruption, and current authorization. Check the current round and latest handoff in `CURRENT.yaml` and the current graph separately.

If there is a current round, first determine its state. Complete necessary records and confirmations. Retrieve interrupted execution records only after confirmation of interruption and a task to continue that round. For continuation, exit new round setup. Use the original recovery conditions for unfinished setup steps.

For selection, sequences, or user requests to check previous results first, check targets and additional requirements before setup. Avoid empty rounds.

Before you allocate a number, check whether this work already has a round. Use current permissions, authorization, round identifiers, execution order, and verifiable records. For sequences, also check the agreed position, completed count, and stop conditions.

Before confirmation of interruption and permission to continue, do not read restricted execution records to detect duplicates. For partial setup with missing pointers or files, first establish identity and state. Apply interruption rules. On authorized continuation, complete only verifiable omissions. Do not initialize again. After closure, repair only authorized omissions in the handoff, events, or pointers.

If the round is unclear, verify it first. Missing directory items, repeated messages, and table reentry do not justify a new number. A separately authorized new round can have the same target.

| Work | Inputs, pairs, and budget |
| --- | --- |
| Ordinary new round | User request, applicable conventions and model settings, `CURRENT.yaml`, current graph, and latest applicable fixed handoff in execution order. By default, skip old pair directories, submissions, reviews, drafts, and checkpoints. |
| Independent redo | Use the historical target, handoff, input graph, conventions, and exceptions under `redo.md`. Current permissions still apply. Use a new round number, new pairs, and a new round budget. |
| Standalone check | Use ordinary new round inputs. Also give the check pair the specified old draft and permitted dependencies. Use a new pair and budget. Preserve the original round. |
| Same round continuation | Only after recovery conditions hold, retain the directory, fixed inputs, open work, logical pairs, and remaining budget. Complete missing setup items individually without new initialization. |

For specified selections, reviews, summaries, task comments, or project contributed materials, first check entries and permissions. Do not read unrelated history in an ordinary new round.
Limits on old execution records still permit necessary fixed evidence checks for a result in use. Read specified old drafts, original sources, and historical handoffs only within their permitted scope.

## Set up a new round

The controller follows this order once per authorized new round. Use it for ordinary rounds, standalone checks, and redos. For authorized continuation, use the steps as a checklist. Complete only unfinished steps under the original identity and effective rules.

1. Determine the target, scope, user requirements, applicable rules, and exceptions. Verify the selected prior handoff, status, and fixed references. The first round and a redo from its initial state have no prior handoff. In an existing project, list missing required handoff items. Do not initialize it as a first round.
2. For ordinary rounds and standalone checks, locate the current graph through `fact_graph/HEAD.yaml`. For a redo, use the selected historical input graph. Before setup, read all necessary permitted records in the selected graph. Do not replace the current graph pointer with a handoff or historical graph. Distinguish an initial absence from a missing required graph. Investigate missing graphs first.
3. Initialize first round records with `R001`. Thereafter add 1 to the largest project round number. Create `rounds/yyyy_mm_dd_roundNNN/`. Set `CURRENT.yaml.current_round` to the new round. Keep the previous `latest_handoff` until the new handoff is complete.
4. Save the exact problem, verbatim request, conventions, `project_rules_ref`, `input_handoff_ref`, exceptions, strategy, and new budget. For standalone checks, add scope and evidence. For redos, add `redo_of`, actual historical inputs, and adjustments.
5. If the project has no graph yet, create the initial graph in formal publication order. It can contain no results. Record the fixed reference to the published input graph in `ROUND.yaml`.
6. Before first startup, check round model settings. Assign literature work to the researcher. For previous assignments, verify execution status first. Do not start work twice because records are incomplete. Assign pairs only for actual routes and checks. Setup alone does not create pairs or dispatch additional work.

Keep old pairs, pending versions, and pair usage in the original round. Carry cumulative sequence usage forward. A new conversation gives no new budget. Skip `additional_papers/` during routine startup or recovery.

## Control records and problem versions

| Record | Required information |
| --- | --- |
| `README.md` | Project purpose, rule locations, date and path conventions, adopted policy location, reading order, supplementary-paper rule, deferred features. No separate progress ledger. |
| `CURRENT.yaml` | `project_id`, `current_round`, `current_fact_head`, `latest_handoff`. `current_fact_head` points to root `fact_graph/HEAD.yaml`. Fill paths only after targets exist. |
| `PROBLEM.md` | Original question, exact target, identifier and revision, objects, quantifiers, ranges, hypotheses, conclusion, definition references, additional requests, uncertainties, changes. |
| `ROUND.yaml` | Round identifier, creation time, preceding round in execution order, target revision and path. Fixed input and output graphs, budgets, started pairs, policy, and user instructions. Include `input_handoff_ref`, `project_rules_ref`, `subagent_models`, and task exceptions. |
| `ROUTES.md` | Route identifier, purpose, core method, sources, accepted inputs, distinguishing features, proof gaps, pair assignment, outcome, and stop reason. |
| `CHECKPOINT.yaml` | Optional. Record only recovery information absent from formal records, such as an open request or the next step in a draft. |

### Fix and revise the problem

Keep the initial question and its hypotheses in `PROBLEM.md`.
Each version must give the complete statement and hypotheses on its own.
If the target changes during the round, save a new version of the problem file, such as `PROBLEM_r02.md`.
This includes a change to the target from a new convention. Record the reason.

Keep the earlier file and all completed round records.
Point `ROUND.yaml` to the version in use. Identify a restricted or weaker claim separately.

Record explicit user assumptions with their scope. Other assertions need admission before use as established facts.
Give necessary proofs of equivalence to a pair.

For every new round, set `input_handoff_ref` to the exact handoff version you use.
Use `null` when no input handoff applies, including a redo from the first round's initial state.

Use a reference that still identifies the handoff after replacement, such as its round and unique ending record.
Match this reference to the handoff or its archived copy in `audit/handoffs/HNNN/`.
The round number or the current `final/` path alone cannot identify a handoff version.

Keep `README.md` and `CURRENT.yaml` at the project root. Create `pairs/`, `research_papers/`, `code/`, `audit/`, `src/`, `out/`, `final/`, and `temp/` within the round as necessary. At normal closure, create or keep `human.md` beside `final/`.

## Specified reviews, summaries, and contributed material

During ordinary startup, skip `route_reviews/` unless the user cites material there.
If the user refers only to a task's `human.md`, read only the specified comments under `controller.md`.
For research based on a review or one of its routes, read the permitted parts of the summary.
For example, route 2 of `REVIEW001` refers to `route_reviews/REVIEW001/REVIEW001.md`.

Read the completion note and applicable corrections to check scope, sources, and limits only.
Use identifiable, permitted routes even from an incomplete summary. A citation does not resume the review.
Read specified parts of a personal record only if the user names it and the review phase permits access.

If an item is absent, unidentifiable, or restricted, explain the gap and its effect. Ask for an available source only if necessary.
Hold the dependent research step. Do not complete the report, guess a number, or substitute a personal draft.

If the user requires the completed review first, deliver it before dependent research.
Check round status and authorization separately before research. Review completion does not authorize resumption of a round.

Select routes that fit the target, project restrictions, and permitted graph evidence for this round.
For each route used, record the review identifier, existing route number, verifiable source, and limits in this round's `ROUTES.md`.
Treat proposed routes as leads. An unadmitted claim cannot serve as an established premise.

Admit eligible literature extracts under `literature.md` through `LITERATURE`.
If an admitted extract settles the exact target, record how its statement and conditions match the target.
That result needs no separate proof pair.
Give new deductions to a fixed pair. Its verifier decides admission under `DERIVED`.

For a cited progress summary, check the cutoff, fixed evidence, and later changes within the scope in `progress.md`. Fix selection inputs under `targets.md`. For registered human entries, apply both records and interruption repairs under `materials.md`.

## Limits for one round

Use the priority in `controller.md` for adjustable research limits and result criteria.
Record the selected limits and result scope in `ROUND.yaml`. See `handoff.md` for default criteria.

| Field | Default for a new research round |
| --- | --- |
| `max_pairs` | 4 pairs. The round can use a limit of 3. A slot can remain available for later work. |
| `max_formal_submissions_per_pair` | 4 submissions per pair, including the first submission and up to 3 rework submissions. |
| `started_pair_ids` | Start with an empty list (`[]`). Count distinct pair identifiers in the round. Keep all started pairs on the list. |

Exploration, combined proofs, and separate lemma tasks each use pair slots. Count manuscript and originality pairs within the round. An existing pair with additional authorized work still uses one slot.
Completed and failed pairs use their slots even when work runs in sequence.
Same-pair repairs and same-round recovery keep the original slot.
Literature work, route planning, fact reads, and administrative recovery use no slots.

Count started pairs with `started_pair_ids`. Count formal submissions from delivery records under `pair.md`.
Preserve these counts across pauses and sessions of the same round.
If a count is unknown, determine it from formal records before using the remaining budget.
Get the user's explicit agreement before you exceed an adopted research limit.

Cumulative sequence limits and reserves also apply. Check applicable scope before each assignment, startup, and authorization. Follow `pair.md` for formal delivery and authorization order under shared submission limits.

## Select and assign routes

This procedure includes manuscript and originality checks within research rounds. Only separate paper tasks use the scope and limits in `paper.md`.

1. Compare candidate routes by their primary construction, reduction, and proof method.
2. Before work starts on duplicate plans, remove those plans.
3. Select work within available round slots and applicable cumulative limits under `sequence.md`.
4. Allocate identifiers only to necessary new pairs. Prepare one shared `TASK.md` per pair under the pair rules. Start submissions at `v01` for each pair.
5. Give the worker its task and permitted fact versions.
6. Bind a separate verifier to that worker.
7. When the pair first starts proof, review, manuscript, or originality work, the controller checks `started_pair_ids`. Add only missing identifiers. Do not add duplicates for the second member, replacement, rework, or continuation.

Shared background theorems do not make two routes identical.
Keep proposed bridges and expected lemmas as unproved targets.
If an active route changes its core method, count the new work as a new pair.
Repairs to the same method stay in the existing pair.

Record confirmed targets, literature conclusions, proposed routes, and connection obligations separately. Without new pair slots, authorized work can continue within other limits. Do not classify a new method as rework.
