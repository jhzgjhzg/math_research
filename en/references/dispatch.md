# Subagent assignments

Version: 2.1.0

The controller prepares assignments and starts or replaces subagents. Each task specifies duties, staffing, budget, and order.
Start parameters, assignment messages, and permitted records define the work. A message cannot extend access.

## Model and reasoning effort

After the version check, select model settings for rounds, paper tasks, problem selection, and route reviews.
For a new task, before the first subagent starts, look for `SUBAGENT_MODELS.json` at the project root.
If present, read and check the entire file once. An absent file or role means no project settings for that role.

| Item | Requirement |
| --- | --- |
| File | A valid JSON object. The only permitted role keys are `researcher`, `worker`, and `verifier`. |
| Each role | An object with only the optional fields `model` and `reasoning_effort`. Each specified value must be a nonempty string. |
| Model and reasoning effort | Use an exact model identifier and a level of reasoning effort that the model supports. |

Select each field separately. An explicit user value within scope takes priority over the project value for that role.
If neither exists, use the Codex default. Check the final combination. A single-start exception applies only to that start.

After the first successful check for a round, paper task, or route review, record requested values in `subagent_models`. Use `ROUND.yaml` for a round and `PAPER.md` for a paper.
For a route review, use the review report. Include applicable exceptions there. No separate settings log or per-start performance or token counts are necessary.

Use `{}` for all defaults. For a single exception, record the role and assignment or subagent identifier separately.
For each task, pass the selected values as start parameters. For rounds and papers, also record actual values from the environment for each field.

Leave unreported values unknown. Do not substitute requested values.

| Start condition | Source of settings |
| --- | --- |
| Redo after a normal end | Select models as for a new task. Keep the original fixed project rules and historical inputs under `redo.md`. |
| Continuation or replacement in the same round, route review, or paper task | Keep the saved `subagent_models` and applicable exceptions. Project root changes do not automatically change these settings. |
| Older round, route review, or paper task without saved settings | Use the model requirements recorded for that task. Otherwise use Codex defaults. |
| Interrupted setup with evidence that the first model check did not occur | Check and save settings as for a first start. A missing field alone is insufficient evidence. An existing `{}` specifies defaults. |
| Round with a configuration error | If no valid settings exist, read the corrected settings under these rules. Check again before continuation. If the error remains, keep the pause. |
| Route review or separate paper task with a configuration error | Check again only when the user explicitly requests continuation. If no valid settings exist, check the corrected settings. Keep the task stopped if the error remains. A corrected file alone does not authorize continuation. |
| A researcher must start for an authorized identifier update to a stopped paper | Apply current explicit user values. For other fields, keep verified applicable settings from the original paper. Record requested and actual values by field. Leave unreported values unknown. Record only this assignment. Keep the paper status. |

Change saved settings only on explicit request. If the user selects a corrected file, read it again.
Keep the old value. Record the reason for the change, the new value, and the first applicable start. Do not automatically transfer a single exception to a replacement.

## Assignment material

First check the task, limits, and independence requirements. Send only permitted information.

Before startup, check assignment status by task, logical role, pair, or individual duty. If several rules identify the same start, start the subagent once. For active work in a correctly isolated context, supply only missing permissions or material. Check uncertain status first. An actual restart or replacement still requires a fresh context.

Cite permitted paths, versions, and locations in existing fixed records. No separate startup file or prescribed message format is necessary.

| Assignment | Information for the recipient |
| --- | --- |
| Role and task | Round or paper identifier, logical role, pair or individual duty, target, and scope. Use separate task numbers for selection and route review. |
| Rules | Project root, active `SKILL.md` path, matching release, required files, and conditional reading. |
| Project requirements | Fixed rules, applicable exceptions, user requirements in scope, and permitted writing preferences. |
| Inputs | Permitted graph, facts, supports, sources, fixed evidence, and passages. Distinguish objects to check, admitted premises, and open targets. |
| Outputs and limits | Deliverables, output paths, stop and exposure reports, required attribution and duties for contributed material, limits, and submission permissions. Give pair members the location of `TASK.md`. |

For mixed records, give only permitted parts and their fixed sources. Specify sections, line numbers, or fixed extracts for a draft and comparison in one file. Never give full records for the recipient to filter.
Require each recipient to check both entry files and the assignment in a fresh context. Resolve conflicts in role, release, or input scope before work.

## A fresh context for each subagent

For each start, explicitly use `fork_turns: "none"` or an equivalent setting that guarantees a fresh context.
Give each subagent its own context. This applies with default or specified models, sequential or parallel work, and all parent conversations.
Do not reuse old sessions from other tasks, roles, or pairs. Do not transfer entire parent or predecessor conversations or another role's work history.

| Case | Permitted inputs and isolation |
| --- | --- |
| Ordinary research and paper pairs | Give the worker and verifier separate fresh contexts. The verifier independently checks the fixed submission, exact dependencies, and permitted evidence. Exclude the worker's exploratory conversation. Do not give other pairs unaccepted proofs or fragments. The only exception is an explicitly authorized check of an earlier submission. |
| Rework or another review | By default, keep each subagent in its original session if the entry rules permit continued use. The worker reads the pair's formal review. For a revision, the verifier compares the previous and current fixed submissions in full. For continued review of the same version, the verifier determines how much of the review is complete. Each restart requires a fresh context. |
| Problem selection | Give the same requirements and permitted starting material for each assignment. Isolate proposals, notes, and assessments until all independent drafts are on file. Then release the comparison material under `selection.md`. |
| Route review | Withhold earlier routes, assessments, other opinions, and user doubts about earlier routes during independent work. Release specified material for comparison under `route-review.md`. A later independent researcher must also save a draft first. |
| Redo and targeted checks | Independent roles receive only permitted historical inputs and evidence independently obtained in this redo. Only the designated pair receives the earlier submission. Withhold it, check results, and revealing comments from roles still at work independently. |
| Continuation, restart, or replacement | Each new subagent reads permitted fixed records in a fresh context. Keep the task, logical role, pair, pending version, usage, and input limits. |

A fresh context does not change admission status. Permission to read an earlier submission does not authorize its claims as premises.
After restart, reuse a review verdict only for the fixed version, original checks, and applicable conditions.

If the environment cannot supply a fresh context, do not start with inherited history. Treat the required role as unavailable.

If the controller receives a report or identifies a concern, it applies the entry rules.
Distinguish ordinary questions from suspected exposure and cases that require a stop.
To determine whether exposure occurred, compare the actual inputs with the permissions the role had at the time.
Later permission or context compaction cannot undo unauthorized access. This holds even if the subagent never cites the material.

Trace how far the information spread. Identify the affected recipients, drafts, and reviews.
Determine which evidence remains usable. Continue unaffected work.

When isolation requires a replacement, first make sure that the original subagent stopped work.
Remove the source of exposure. If you cannot do this reliably, pause the affected step. Report the cause of the pause.
Do not repeatedly start fresh contexts to retry the same operation.

Reassign only the work that still requires independence. Give the appropriate role a fresh context.
Do not pass on affected derivations or review comments.
Keep the logical role, pair, pending version, receipt records, and actual usage.
Do not give a replacement an isolated submission.

## Parallel work and replacements

Independent work with available inputs can run in parallel. For limited capacity, follow dependency order.
Even in sequence, give each subagent a fresh context. Never use one subagent as worker and verifier in the same pair.
Only the controller assigns formal identifiers, updates shared control files, and publishes graphs. Do these operations in sequence.

For rework with the same method, keep the pair and verifier. If a required role cannot continue, tell the user which role and work this affects.
Supply only necessary permitted records. Keep original reviews, effective corrections, and pending items. Never replace a verifier to change a verdict.

Use session identifiers only as additional references. Keep logical roles and pair identifiers.

A replacement uses no new pair slot and resets no usage. For a change of core method, check available pairs under `round.md`.
If a role remains unavailable, the controller cannot do its work or transfer it to another role. Without a required review, delivery remains incomplete.

A start or replacement alone adds no pair or submission. Count actual work starts and formal deliveries. Confirm uncertain delivery. Complete review of the last permitted submission.

## Configuration errors and stops

Configuration errors include unreadable files, invalid JSON, unknown keys, invalid fields, and invalid combinations.
Apply the same rule if specified settings fail or reported actual values differ from requested values.
A confirmed conflict with native Codex settings is also a configuration error.
An unreported actual value alone does not establish a difference. Do not automatically change models or reasoning effort.

On a configuration error, stop new work on the task immediately. Notify active subagents once for the applicable scope below. Do not repeat notices for separate rules.
Keep completed work, fixed versions, and usage. Report the task, configuration source, and cause to the user.

Include known paths, roles, fields, and requested values. Record the consequences by task type.

| Task | Stop scope and records |
| --- | --- |
| Research round | Pause the entire round and stop its sequence. In `final/RESULT.yaml`, save minimum pause information, `run_status: PAUSE`, and `pause_reason: SUBAGENT_MODEL_CONFIG_ERROR`. Resume the original round only after an explicit request and a successful check. |
| Separate paper task | Stop the task. In `PAPER.md`, mark the pending delivery or revision as incomplete and give the cause. Keep earlier deliveries and mathematical admissions. Do not pause a research round. |
| Route review | Stop the review. Keep individual records and the summary. List omissions and causes. Do not pause a research round. |
| Problem selection | Stop selection. Keep records. List missing items and unfinished checks in the report. Leave round pauses unchanged. Keep the selection identifier for a request to finish. |
| Missing literature identifiers for a stopped paper | Stop this update. Report omissions and causes. Do not resume the paper or change its delivery status. |

A rejected start request alone uses no pair or submission. Count pairs that started work and submissions actually delivered.
For an immediate stop or a permission issue, record the actual cause. Use `SUBAGENT_MODEL_CONFIG_ERROR` only for configuration errors.
