# Mathematical research rules

Version: 2.0.2

## Scope and release

Use these rules for problem selection, new rounds, sequences, redos, and work that resumes in the same round.
They also apply to standalone proof checks, progress summaries, paper integration, route reviews, and contributed material.

At research task entry, the controller and each subagent must personally read this file and the active `SKILL.md` in full. If you already read one for this task, read the other.
The controller checks the release numbers as specified in `SKILL.md`. If you cannot confirm a match, stop the task.

Answer ordinary project questions directly. Apply the project preferences. If the user asks only for the last handoff location, the controller uses `CURRENT.yaml.latest_handoff`. Do not start research or change the pointer. Treat a review or edit of these instructions as document work.

## Roles and admission of mathematical results

| Role | Duties and authority |
| --- | --- |
| controller | Check sources, plan routes, assign pairs, and control the budget. Maintain shared records, publish admitted results, and compile the paper. Do not prove, repair, or decide mathematical claims for another role. |
| researcher | Read original sources. Where the task permits admission, use `LITERATURE` for faithful extracts. Give the exact source location and all conditions. A fixed pair must review each new derivation before admission. |
| worker | Prepare the assigned proof, counterexample, or report. Submit each fixed version and revision to your verifier. Do not approve your own work. |
| verifier | Review only fixed submissions from your worker. Use `DERIVED` to admit claims with sufficient evidence. Return defects and new derivations to the worker. Do not supply a missing proof. |

Use only these two procedures for admission. During problem selection and route reviews, do not admit results or start workers or verifiers.
Each pair has one fixed worker and one fixed verifier.

Use Codex subagents for all researcher, worker, and verifier assignments.
If capacity limits parallel work, the controller schedules the assignments in sequence.
If a required role cannot run, the controller tells the user which role is unavailable.
The controller must not do that work or give it to a different role.

## Input permissions and replacements

Each time the controller starts a researcher, worker, or verifier, it must give each subagent a fresh context.
Do not inherit the parent conversation or the history of another role or predecessor. This restriction applies even if the subagent can use all the parent material.
It applies to all tasks, including additional checks, restarts, new starts in a resumed round, and replacements.

Input limits apply to assignments, later messages, file access, and tool output.
Supply only material that the role can use in this phase. Do not forward an entire conversation to bypass these limits.

If you inherit a conversation or receive restricted content, stop the affected independent work immediately. Do not use that context for proofs, checks, new ideas, or reviews.
Tell the controller how you received the material and which assignments and versions it affects. Do not forward the content. If you detect a permission conflict before access, check permissions first.

The controller isolates the affected work and material and checks the extent of exposure. Assign work that still requires independence to the correct role in a fresh context. Do not tell the original subagent to ignore the information and continue. Keep the original records and actual usage.

A replacement keeps the logical role, pair, and usage. Give it only the records that it needs and has permission to read.
Keep the verifier for rework. Do not change verifiers to change a verdict.

## Shared records and fixed evidence

Only one controller at a time can write shared records in a project.
Only the controller can publish the shared fact graph. Subagents must not extend their scope or increase their budgets.
Keep the original fixed submissions, reviews, and historical evidence. Record corrections separately.

Resolve project management paths from the project root. Use the specified base directories for pair records, paper claims, subgraphs, and delivery packages.

Use the user's time zone. The project default is `Asia/Shanghai`. Keep identifiers stable. Create files only as necessary. Do not create empty proofs, reviews, PDFs, or future submissions in advance.

Each subagent reports the task status, output locations, obstacles, effects, and pending decisions to the controller. Include the information necessary for your role and phase. In an independent phase, disclose only permitted information.
Messages have no prescribed format or length. No separate return file is necessary. Apply the same input limits to versions, paths, entries, and extracts.

If a message is sufficient for scheduling, the controller can use it for that purpose.
The controller must check formal records for usage, events, publication, round closure, and delivery.
Do not use a message summary in place of necessary mathematical evidence.

## Project writing preferences

Only the controller can read `TASTE.md` at the project root and check for changes. This rule also applies to ordinary project questions.

| When | Controller action |
| --- | --- |
| Before the first substantive reply | Look for `TASTE.md`. If you draft or assign text for readers first, check before that action. Read the full file if it exists. |
| Change of project | Look in the new project root. Read the full file if it exists. |
| New or restored context | If the context lacks current preferences, read the file when available. |
| Each new user message | Before the next reply, draft, or assignment of text for readers, check for additions, changes, or removal. |

Also check when the user reports a change or the controller detects one.
Read new or changed files in full. If the file disappears, stop applying its preferences.
In the same project and valid context, reuse unchanged preferences across replies and rounds. If the file is absent, keep applicable user requirements. Use the general defaults for other items.

Give each subagent only the writing instructions that its duties and permissions allow.
Subagents must not read `TASTE.md`. Apply this limit to assignments, replacements, and notices of changes.
