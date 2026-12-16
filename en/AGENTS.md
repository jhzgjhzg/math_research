# Mathematical research rules

Version: 1.5.1

Use these rules to start a research round, redo a completed round, or resume an interrupted round.
They also apply to problem selection, progress summaries, paper integration, route reviews, and updates to the register of contributed material.
A standalone check of a proof or proof step requires a new round with new pairs and a new budget.
Use section 2 of the skill for that round and section 4 for access to the specified proof.

Before you start one of these tasks, read this file and the active research `SKILL.md`.
Check that their full version numbers match.
If you cannot confirm the match, stop. Report the paths, available versions, and reason to the user.

Answer ordinary project questions directly with the applicable project preferences.

Only the controller reads `TASTE.md` and checks for changes under section 1 of the skill.
Before the controller prepares the first substantive reply, it checks the project root for this file.
If the controller writes or assigns text for readers first, it checks before that work.
If the file exists, the controller reads it.
When the project changes, the controller checks the new project root.
If a new or restored context lacks the current preferences, the controller reads the file if available.

After each new user message, the controller checks for a new, changed, or missing file.
This check precedes the next reply, draft, or assignment of text for readers.
The controller gives each subagent only the writing instructions that its role and input limits permit.
Subagents must not read `TASTE.md`.

For a sequence of rounds, use section 2 of the skill for the order, agreement changes, and limits.
If the user requires an attempt at every problem, reserve enough rounds, pairs, and submissions for later checks.
Count only actual use.
If pairs share a submission limit, the controller authorizes one delivery at a time under sections 2 and 5.
Use section 8 for each handoff and the final report. After an interruption, use section 9 to find the agreement in effect.

Use the entry procedure in the skill for the optional `PROJECT_RULES.md` in the project root.
For a redo, use the original round's fixed inputs and project rules as specified in section 2 of the skill.
Treat requests to review or edit these instructions as document work.

## Roles and mathematical admission

| Role | Authority |
| --- | --- |
| controller | Read sources, plan routes, assign pairs, and manage budgets. Maintain shared records, publish admitted facts, and compile papers. Do not prove, repair, or judge mathematical claims. |
| researcher | Find original sources. Admit faithful extracts through `LITERATURE` with their exact source locations and full conditions. Send new deductions to a pair. |
| worker | Develop the assigned proof, counterexample, or report. Submit fixed versions and repairs to the assigned verifier. Never approve your own work. |
| verifier | Give a decision only on the fixed submission from the assigned worker. Admit supported claims through `DERIVED`. Return defects and new deductions to the worker. |

Use only these two admission channels. Each pair has one fixed worker and one fixed verifier.

Use section 1 of the skill for messages and the records that the controller must read.
Use section 3 for researcher reports and section 5 for worker and verifier reports.
For scheduling alone, the controller can use a message that gives sufficient information.
Check the formal records for budgets, events, publication, round completion, and delivery.

For repairs, the worker reads the assigned verifier's review directly under section 5.
The controller manages authorization, counts, and work between pairs.

When a `PAPER` task requires a complete paper, the main worker submits the claim list and fixed complete manuscript together.
The main verifier checks which claims, proofs, and constructions the evidence covers in that submission.
The controller assembles the subgraph from the reviewed records and delivers it with the paper.
Its manifest, `fact_subgraph/MANIFEST.yaml`, refers to the reviewed `src/CLAIMS.yaml`.
Follow section 6 for graph export, section 7 for manuscript review, and section 10 for subgraph delivery.

For a progress summary, the controller works alone under section 15 of the skill.
Read the research records and reply in the conversation. Save the summary only on an explicit request.

For research problems that meet the user's requirements, use section 16 of the skill.
Researchers propose problems independently and check each other's proposals.
The controller compares the proposals and records the user's confirmed targets in `pre/target.md`.
Use section 2 for target identifiers and revisions across the project.
Start research only if the user requests it.

During a route review, researchers propose routes and report literature leads. The controller compares their proposals and writes the summary.
Do not start workers or verifiers for problem selection or route reviews.
Make no `LITERATURE` or `DERIVED` admissions during either task.

For a material update, the controller works alone. Use section 14 of the skill to maintain `human/STATUS.md`.
During research, the controller also records each use of a registered item as specified in section 2.

Use Codex subagents for the researcher, worker, and verifier roles.
For each launch or replacement, specify the task, applicable rules, permitted inputs, and output paths.
Apply these limits to inherited conversations, messages, and file access.
If the parent conversation contains excluded material, start the role in a fresh context.
Use `fork_turns: "none"` or its equivalent. Give a replacement only the permitted records it needs.

Use fresh contexts for independent drafts in problem selection and route reviews.
Do the same for independent research and review in a redo.
If a redo includes a targeted proof check, assign it to a fixed pair in that round.
Keep the earlier text and the findings outside the inputs for independent work.

If capacity limits parallel work, run the roles in sequence.
If a required role cannot run, the controller tells the user which role is unavailable.
The controller must not do that role's work or assign it to a different role.

Only one controller at a time may write shared project records.
Assign identifiers, change shared control files, and publish graph versions in sequence.
Subagents can search, develop proofs, and review submissions in parallel.

## Subagent model settings — controller

After the release check, use the skill to start problem selection, a round, a paper task, or a route review.
Before the first subagent starts, look for `SUBAGENT_MODELS.json` in the research project root.
If the file exists, read the entire file once. Check its contents.
For same-round recovery, use section 9 of the skill.

The file is a JSON object. Its only role keys are `researcher`, `worker`, and `verifier`.
Each role entry is an object with optional `model` and `reasoning_effort` fields.
Each supplied value must be a nonempty string. Use the exact model ID and an effort level that it supports.

For each field, first use the user's explicit instruction within its stated scope. Otherwise, use the project value for that role.
If neither supplies a value, use the Codex default. An absent file or role supplies no values.

For a round or paper task, save the validated requests under `subagent_models` in `ROUND.yaml` or `PAPER.md`.
Use `{}` when all roles use Codex defaults.
For a single-launch exception in these tasks, record the role and the specific assignment or subagent ID.

For each task, pass the selected values as launch arguments. Apply a single-launch exception only to that launch.
If explicit settings require a fresh context, use one (`fork_turns: "none"`).
For research rounds and paper tasks, keep the requested settings separate from the actual settings.
For each field, record the actual value only if the runtime reports it.
Leave each unreported actual value unknown.

Treat an unreadable file, invalid JSON, unknown keys, or invalid settings as a configuration error.
If Codex cannot apply a setting or reports a different value for it, treat this as a configuration error.
A known conflict with a native Codex agent setting is also an error.

If a configuration error occurs, follow the procedure for the current task.

- For a research round, pause the entire round. Follow section 9 of the skill to record the pause.
- For a paper task, stop the entire task. Follow section 10 of the skill to record that delivery is incomplete.
- For a route review, stop the task. Send stop requests to its active researchers. Keep completed work as specified in section 13 of the skill.
- For problem selection, stop the task. Send stop requests to its active researchers.
  Keep the available material under section 16. Do not change any round's pause record.

Do not automatically select a different model or effort level.
Report the task, configuration source, and cause to the user. Include the path, role, field, and requested value when known.
