# Mathematical research rules

Version: 2.1.1

## Scope and release

Use these rules for problem selection, new rounds, sequences, redos, and work that resumes in the same round.
They also apply to standalone proof checks, progress summaries, paper integration, route reviews, and contributed material.

At research task entry, the controller and each subagent must personally read this file and the active `SKILL.md` in full. If you already read one for this task, read the other.
The controller checks the release numbers as specified in `SKILL.md`. If you cannot confirm a match, stop the task.

Answer ordinary project questions directly. Apply the project preferences. If the user asks only for the last handoff location, the controller uses `CURRENT.yaml.latest_handoff`. Do not start research or change the pointer. Treat a review or edit of these instructions as document work.

## Permission to resume

For research rounds, check the round records. Confirm the interruption and the request to continue that round.
The same conditions apply to manuscript work in a round.

Resume a route review, progress summary, or separate paper task only on explicit instructions in the current prompt.
The request must identify the original task. Do not use completion or interruption status to decide whether to resume it.
The controller prepares progress summaries without subagents.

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
This includes restarts, replacements, and new starts for additional checks or for work you resume.
Do not inherit the parent conversation or the session history of another role or predecessor.
This restriction applies even if you have permission to read the entire parent conversation.

By default, keep the original session if all these conditions apply.

- The task, role, assignment, and pair (if any) are the same.
- The original subagent did not terminate.
- The session remains usable and meets the applicable requirements.

A subagent can wait for material or confirmation, report interim results, or remain idle without a new start.
Additional checks, rework, review of revisions, and continued review of the same version do not automatically require a new start.

Input limits apply to assignments, later messages, files, and tool output.
Send only material that the recipient has permission to read in this phase.
Do not use conversations or summaries to bypass isolation.

Broader search results, extra fields, or different conditions within one passage do not by themselves establish unauthorized access.
If the original permissions cover the material and isolation remains intact, continue in the same session.
Before you use the material as a premise, make sure that the admission covers the claim.
Make sure that the claim applies under the current conditions.
If you misapply a premise, do not continue to use it for that purpose. Examine the affected steps.

If read permission is unclear, clarify it before you read the disputed material.
Pause only the steps that depend on that material. Continue other permitted work.

Exposure occurs when your context receives information that your role has no permission to read at that time.
If specific signs indicate possible exposure, immediately pause the affected independent work. Report the possible exposure to the controller.
If possible, keep the session open. Do not start a replacement solely to resolve the doubt.
This local pause alone does not stop the entire task or round.

Before the affected independent work continues, the controller must confirm that isolation remains intact.
The controller must also establish at least one of these facts.

- The information in question did not enter the context.
- At the time of receipt, the role had permission to read all the material it received.

After confirmation, the original subagent continues in the same session if that session remains usable.

If you inherit a prohibited conversation or confirm exposure, stop independent work immediately. Report it to the controller.
Do the same if the controller examines specific signs of exposure and still cannot rule it out.
Do not use that context again for proofs, checks, new ideas, or reviews.

For prohibited conversation inheritance or suspected or confirmed exposure, tell the controller the possible or actual source of the information.
Identify the affected assignments and versions. Do not forward restricted content.
When work must stop, the controller isolates the affected material and work according to how far the information spread.
Keep the original records and actual usage. Do not tell the original subagent to ignore what it read and continue.

Do not read isolated drafts or comments during an independent proof or review.
If isolation prevents a required check, pause the blocked step. Report the missing material.

Keep the original verifier for rework unless these rules require a replacement.
Do not replace a verifier to change a verdict.
A replacement keeps the logical role and pair. All previous usage still counts.
Give the replacement only the records it needs and has permission to read.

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
