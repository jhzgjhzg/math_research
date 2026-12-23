# Task selection and project control

Version: 2.0.2

After the entry check, the controller selects the task.
Identify the required result, subject, and permitted inputs. Then assign roles, read records, and check delivery conditions.
Each task file specifies roles, staffing, pairs, and limits. Apply both the start conditions and the task order.

## Identify the request

Use the task, object, round range, and priorities in the request. If the user gives no task name, use the requested result.
For analysis of existing results alone, give a progress summary by default. For a verdict, problem, or package, use the applicable query below. Use the request table first. Before each action, also check the action table.

| Request | Controller action |
| --- | --- |
| Find problems from interests, limits, or results | Read `selection.md`. Assign independent proposals and cross-checks to researchers. |
| Query, check, confirm, or change a problem | For candidates, use the report and corrections in `selection.md`. For selected problems, use the list and revisions in `targets.md`. A query starts no task. For additional checks, keep the identifier under `selection.md`. For confirmation or changes, use `targets.md`. For confirmation alone, stop after the update to `pre/target.md`. |
| Start research without a new claim or identifiable active target | First read "Start research on selected problems" in `targets.md`. Check the current selections and order in `pre/target.md`. If a new project has one confirmed problem, use it. Ask only if the target or first problem remains unclear. |
| Start an ordinary round on a specified claim | Read "Start conditions and inputs" in `round.md`. If the user supplies a separate claim without a selection reference, skip selection material. |
| Run a sequence or study several problems in order | Read `sequence.md` first. Check authorization, round limit, first round to count, and reserves. Start or resume at the agreed point. |
| Redo a specified round | Use "Current round and applicable record" in `recovery.md` to check the current and original rounds separately. If the original round ended normally, use `redo.md` for historical inputs and restrictions. For a specified proof, add the targeted checks in `proof-check.md`. Start only one redo round. |
| Stop immediately | Stop new work on the specified task first. Notify active roles that have no notice yet. For a round, use "Immediate stop and minimum records" in `recovery.md`. Stop the entire sequence if applicable. For a paper, use "Limits, interruptions, and completion" in `paper.md`. For selection, use "Completion, corrections, and selection" in `selection.md`. For a route review, use the interruption rules under "Task setup" in `route-review.md`. Stop other work within the specified scope. |
| Record an interruption or resume an interrupted round | Use the applicable steps in `recovery.md`. Confirm the original round and recovery conditions first. Then select any additional rules for the original task type. |
| Report a review verdict or explain a proof | Check the verdict and effective corrections. For an explanation, also read the specified proof and review evidence. No new round is necessary. |
| Check a specified proof or step separately | Use the standalone check in `proof-check.md`. Confirm the fixed version. Check the specified step even if another proof exists. |
| Summarize or analyze results, estimate prospects, or check a forecast | Use `progress.md` without subagents. Save only on explicit request. This includes queries about a paused round. |
| Review the project, rounds, or overall route, or find other routes to the original claim | Read `route-review.md`. Assign independent proposals and comparison with earlier routes. For a review alone, make that comparison within the review. |
| Inventory results, select a paper topic, or integrate a paper | Read `paper.md`. For an inventory or topic alone, stop after delivery. For a complete paper, continue through manuscript review and subgraph delivery. |
| Review a complete manuscript | Identify the task that owns the manuscript. Read `manuscript.md` and `pair.md`. Give the complete version to a fixed worker and verifier. |
| Check only an existing paper subgraph or package | Use "Checks at the delivery location" in `paper-export.md`. Read additional rules only for the specified checks. Do not create a paper task or change the package. |
| Check literature identifiers in an earlier paper or add confirmed mappings with permission | Use "Publication order and interruptions" in `publication.md`. For missing identifiers, use the applicable rules under "Literature research" in `literature.md`. Apply "Limits, interruptions, and completion" in `paper.md`. For a query alone, report only discrepancies. |
| Register, revise, close, or organize contributed material | Use `materials.md` without subagents. For register work alone, stop after you report the changes. |

For example, a review from `R039` through the latest round covers the stated interval and doubts. For a standalone check, the earlier round number locates the proof only.
A standalone check authorizes one new round. Reviews and rework already assigned to the current task stay in that task.
A designated pair does a targeted check within the redo budget. Use a separate task only on a separate request.

First distinguish a new round, a continuation, and work within an existing task. Select the rules for that case. A sequence sets limits. Specialized rules specify inputs and restrictions. Only the setup procedure in `round.md` can create a round.

If the version is unclear, confirm it first. Give access only to the authorized pair and only for the specified scope.

## Tasks in sequence

Follow the user's order and the prerequisites for each task. Check the start conditions of each new task.
Completion alone gives no authority for the next task. Keep any explicit permission for subsequent tasks.

| Combined request | Order and stopping point |
| --- | --- |
| Summarize progress and find new routes, with no order specified | Give the summary first. Then do a route review. Keep earlier routes and their assessments in the summary out of independent work. |
| Select problem 4 and start two rounds | Record the confirmed target first. Check the agreement for the sequence. Study only authorized problems. |
| Update contributed material before an attempt at a proof | Complete the register task first. Before research, check the entries, versions, and permissions. |
| Check a proof and repair defects | Use the permissions and remaining budget of the round or task that does the check. Report the original defects and the review of the repair separately. |
| Report progress before an interruption | Read only permitted research records. Do not add a pause, resume work, start a round, or publish results. |

Before you create a round, check round status. Use `recovery.md` first for any necessary interruption record or confirmation.
If you add `ENDING_KEYWORD_NOT_FOUND` and the user did not request continuation, ask whether to resume or start a new round.
Wait for the choice even after a request for a new round. An access failure alone does not establish that an end declaration is absent.

Recovery of execution records requires both confirmation of interruption and a request to continue the same round. Confirmation comes from the latest applicable pause or the user's report.
If the round or count origin is unclear, ask all necessary questions together. A new conversation gives no additional budget.

For a sequence, check each problem limit and the total limits. If each problem requires an attempt, reserve rounds, pairs, and submissions for subsequent problems.
Within the agreed range, count a round only after a normal end and complete handoff. Complete the current round’s handoff before setting up the next round or assigning work for it. A pause stops the sequence.

For interruptions between rounds or before the final report, check completed handoffs and the effective agreement under `recovery.md`. Do not start a round twice.

A new request for paper integration or route review starts a new task. Do not resume a paper task.
For a request to complete interrupted problem selection, check start conditions again. Keep the selection identifier.

## Project rules and input limits

| Task | Applicable rules |
| --- | --- |
| Ordinary round, standalone check, new paper, problem selection, route review, summary, or register update | After necessary confirmation and before setup, look for `PROJECT_RULES.md` at the project root. Read it in full if present. If absent, use the request and general defaults. If unreadable, report its path. Start only after you get readable rules. |
| Redo | Use the original fixed rules and exceptions under `redo.md`, including an explicit `null`. Apply current permissions and restrictions for this task. |
| Resume the same round | After confirmation, use the fixed rules, exceptions, and effective changes, including an explicit `null`. Report changes in the root file to the user. For old rounds without rule records, check earlier requests. Confirm any remaining critical uncertainty with the user. |

For configurable items, apply explicit current instructions first, then project rules, then defaults.
Distinguish requirements from preferences. For an unresolved conflict that affects execution, identify the clauses and ask the user.
Project rules cannot cancel version checks, fresh contexts, fixed reviews, mathematical admission, or submission counts.

For a new round or paper that uses a rule file, save the original as `PROJECT_RULES_r01.md` in the task.
In `ROUND.yaml` or `PAPER.md`, use `project_rules_ref` for its path from the project root. State exceptions and scope.
Use `null` only if you confirm that the selected input has no rule file. Give each role the permitted clauses, exceptions, and fixed references.

Both pair members use the same rules and exceptions. Give each researcher the applicable clauses and exceptions during selection and route review.

For an explicit change to the current round or paper, keep the old reference, exceptions, and change history.
Save the next fixed copy, for example `PROJECT_RULES_r02.md`. Update the reference. If the user explicitly cancels all project rules, use `null`.

State the first affected step or submission. Check affected targets, supports, and submissions again. Keep pair identifiers and usage.

Record a one-time exception only in its task. Change the root file only on an explicit request for a permanent change.
Changes at the project root do not automatically replace fixed rules.

Ordinary rounds normally use only the request, applicable rules, model settings, `CURRENT.yaml`, current graph, and latest applicable handoff. If the first problem depends on confirmed selections, check the necessary list entries.
For specified selection material, reviews, summaries, or older proofs, identify permitted versions and passages first.
Keep the separate input limits for redos and continuations. Check access, use as a premise, and disclosure separately.

## Writing preferences and notes

Follow `AGENTS.md` for the checks of `TASTE.md`. Explicit user instructions for this task take priority within their scope.
Users can give general preferences in ordinary language. For each type of text, they can specify readers, content, order, detail, and steps to explain.

Apply changes from the next applicable reply, draft, or assignment. Include clarifications, progress, pause notices, selection, summaries, proof ideas, and papers. You can omit routine failed attempts.
If the user prefers the path first, start a handoff answer with the directory or path to `START_HERE.md`.

Give applicable instructions to each writer and reviewer. If a preference mentions a restricted route, omit the round number and argument details. Pass only the writing requirement.

When preferences change, disappear, or cease to apply, tell affected roles which requirements start or stop. If the previous notice is uncertain, repeat current requirements and state what they replace.
Say when no preferences apply. Keep mathematical conditions, required evidence, and gaps that affect conclusions. Use applicable project and research rules for definitions and method limits.

Use new preferences for the next draft. Review fixed versions against the presentation requirements at formal delivery.
The worker applies changes at the next revision. Submit the complete new version within the remaining budget. A notice costs no submission. Count formal delivery under `pair.md`.

At normal completion of a round, route review, or paper task, create `human.md` in the task directory. Keep any existing file intact.
In a new file, use only two level-two headings. Both sections can stay empty. Do not delay delivery for notes.

| Section | Chinese heading | English heading |
| --- | --- | --- |
| First, for subsequent rounds | 供后续轮次参考的新思路 | New ideas for future rounds |
| Second, research round | 对本轮研究的思考 | Observations on this round |
| Second, route review | 对本次审阅的思考 | Observations on this review |
| Second, paper task | 对本篇论文的思考 | Observations on this paper |

Use the first section for routes, constructions, literature leads, or special cases to test. The second contains observations and doubts about routes, theorems, lemmas, or proof steps.
Keep simple questions in the conversation. Enter a note on the user's behalf only on explicit request. Preserve its meaning. A note starts no task.

| Input | Access and use |
| --- | --- |
| Task file `human.md` | By default, skip this file at ordinary round startup. If a new round cites it, read the first section for candidate routes. For a redo, read the second section of the original round. For named items or sections, use that scope. Task notes alone require no check of `human/STATUS.md`. |
| Project directory `human/` | Use it as new input only on explicit request. First check registration, version, and permission under `materials.md`. For a paper, trace attribution and disclosure rights for results from contributed material even without a specific request. |
| `additional_papers/` | Read only specified material under `sources.md`. Skip this directory at routine startup and recovery. |

A missing old file or empty default section means no applicable note. For an unavailable specified note, report the omission and effect. Do not invent it.
Record the path, section, original text or fixed reference, checks, and result in the task that uses the note. Keep that version unless the user explicitly changes it.

A personal judgment still requires admission before use as a premise. Material from `human/` cited in a note retains its registration and permission requirements.

For a request to use `human/`, check `human/STATUS.md` before task setup, pair assignment, or subagent startup.
For a named entry, title, or original, check only its register section. Read the fixed original to check meaning, conditions, or proof details. Without a specified version, use the latest fully registered version.
If registration of the specified version is incomplete, complete it in a separate task first. For a directory request, consider only fully registered entries.

If the register is absent, stop the entire task. Report the actual missing path and the need for a separate update. Tell active subagents in the task to stop.
Keep completed work, fixed versions, and usage. Pause an active round under `recovery.md`.
For an existing paper, review, or selection task, mark the delivery or report as incomplete.

## Records and evidence for each action

Give the version, actual location, and necessary items or steps. Quote only permitted passages necessary for comparison.
If the recipient can access the text, avoid a second copy. For access failures, check paths and permissions. Report material that remains unavailable.

Historical evidence must identify fixed records. The paths `CURRENT.yaml`, `HEAD.yaml`, or `final/` alone cannot establish a historical version.

The controller receives common and role-specific reports. It coordinates method changes, literature requests, work between pairs, and stop conditions.

| Next controller action | Required information |
| --- | --- |
| Check progress, relay literature requests, or arrange more checks or rework in scope | For scheduling alone, use the message if sufficient. The worker reads the pair's formal review directly. Check formal records for usage, permission, or events. |
| Check usage, delivery, method changes, or dependency limits | Find formal records and effective corrections. Read the full statement, conditions, and evidence under examination. For shared limits, authorize one pair and version at a time. Confirm uncertain delivery before allocation. |
| Compare routes or explain a proof | Read method descriptions and necessary draft passages. For a full comparison, read the applicable sections of each route in full. For an explanation, check the specified proof and review evidence. |
| Receive a partial admission report, use a result, or publish it | Read each admission in full. Check exact statements, conditions, actual supports, dependencies, and sources. Do not infer local admission from the overall verdict. For possible solutions or conflicts, read the applicable original passages and the evidence for correspondence with the target. |
| Assess a solution, end early, complete a specified check, or investigate doubts about earlier results | Read the full review. Check the fixed target, evidence, effects, main target, and additional requirements. Refer new mathematical decisions to the authorized role. |
| Combine problem selection or route review results | Read all independent drafts, additional checks, and comparisons in full. Check omissions, disagreements, and applicable corrections. |
| Organize integration and delivery in an authorized paper task | Read the full inventory before paper topic selection. Check evidence and gaps for selected results during integration. Read each originality verdict in full. Before complete delivery, read the entire manuscript verdict and delivery limits. Check presentation comments, fixed source files, and the package. |

If direct contact fails, the controller relays assignments, fixed version locations, and necessary actions. Keep the explicit request for a formal verdict.
A forwarded request alone cannot establish delivery. Check the verifier's receipt or equivalent platform evidence. Update usage. If balances and reserves permit, authorize the next submission without waiting for the previous verdict.

For each round or paper task, the controller records formal delivery, review completion, and graph publication in its `audit/EVENTS.jsonl`.
Give the event identifier, time, responsible role, action, object identifier, evidence path, and necessary explanation.
Cite the original review. Do not copy the verdict into the event. Individual draft edits, tool calls, and conversations need no event.

Compare original evidence, events, and usage. Identify a delivery or review by task, pair, fixed version, and action. Identify a publication by the actual graph version. Keep each formal correction traceable.

After duplicate notices, relays, replacements, or interruptions, add only missing items. If usage includes delivery but its event is absent, add only the event. If the event exists but the balance is stale, correct only usage. Check review completion separately from delivery.

If the action, time, or version is uncertain, check first. Do not guess, resubmit, count twice, or republish the same graph. For read-only queries, report differences only.

For one stop request or configuration error, combine the applicable scopes. Stop new work first. Notify each affected active subagent. Do not repeat notices after confirmation. Check unresolved stops.

Check causes, notifications, and subsequent records separately. Keep one applicable pause record per interruption in a round. Stop the entire sequence. Record other tasks as incomplete under their own rules. Do not create a round pause for them. Treat a new interruption separately.

If messages and records differ, check task, version, and corrections. Ask the responsible role about remaining doubts. Suspend use of the disputed judgment until resolution.
Reuse your own check only in the same valid context. Confirm a traceable fixed version, unchanged conditions, and unchanged content.
Read affected material again after changes to versions, dependencies, permissions, or availability, or after specific new doubts.

If the previous scope is uncertain, consult the fixed records. Apply input limits and cutoffs for redos, continuations, and historical queries.

## Additional rules by action

| Next action | Applicable rules |
| --- | --- |
| Configure, start, or replace subagents, check model changes, or handle configuration errors | Use the applicable parts of `dispatch.md`. For permitted identifier updates to a stopped paper, first check existing settings and replacement conditions if a researcher must start. For configuration errors, combine stop, notice, and record requirements. Skip startup for a summary, confirmation of a problem, or register work alone. |
| Confirm, assign, or revise targets or fix or change the round problem | Before assignment of any identifier or revision, use "Target identifiers and revisions" in `targets.md`. Include applicable rules for selected targets and transfer to research. For any round problem, use "Control records and problem versions" in `round.md`. This includes changes due to rules. For candidate checks alone, stay in `selection.md`. |
| Determine status, prepare a round, or resume | If there is a current round, first use "Current round and applicable record" in `recovery.md`. Include any necessary interruption records and confirmation. For a proposed round, use "Start conditions and inputs" in `round.md`. After authorization, include "Set up a new round", control records, and limits. For an actual input handoff, use the handoff row. For continuation, use "Conditions and steps to resume a round" in `recovery.md` for recovery. Check applicable control records, inputs, pairs, and limits in `round.md`. |
| Authorized continuation with possible incomplete setup | Use "Set up a new round" in `round.md` as a checklist. Complete only missing parts of the original round. For an initial graph, use "Publication order and interruptions" in `publication.md`. For initial settings or assignments, use `dispatch.md`. |
| Check the agreement, limits, problem changes, or final report for a sequence | Use `sequence.md`. For interruptions, add the applicable steps in `recovery.md` for that point in the sequence. |
| Prepare or resume a redo, check an earlier proof, or process a check report | Before a redo, also check the original round under "Current round and applicable record" in `recovery.md`. For redos, use the historical inputs, isolation, comparison, and publication limits in `redo.md`. For specified checks, use the type, permissions, and reports in `proof-check.md`. Targeted checks require both sets of rules within one round. Keep original limits for continuation or replacement. |
| Use selections, route reviews, or progress summaries | For selection reports and corrections, use `selection.md`. For selected inputs, use `targets.md`. For review citations in research, use "Specified reviews, summaries, and contributed material" in `round.md`. For summary citations, use "Save or cite a summary" in `progress.md`. A citation does not restart a task. |
| Assign or change pair work, authorize submission, check delivery or usage, or arrange another review | Use the applicable steps in `pair.md`. For research, add routes and limits from `round.md`. For sequences, add cumulative limits and reserves from `sequence.md`. For separate paper tasks, use assignments and limits from `paper.md`. |
| Cite a project original in `human/`, check permissions or usage records for contributed material, or find a contributed item in a route during authorized recovery | Use registration, permissions, and "Usage records and missing entries" in `materials.md` as applicable. For task notes in `human.md` alone, use the notes rules in this file. |
| Search, reuse specified papers, check originals, or combine selection sources | Use the applicable parts of `sources.md`. For consolidation alone, use the selection requirements in "Record and reuse source versions" and "Source records by task". Do not repeat the search. |
| Check literature admission, identifiers, target correspondence, source conflicts, or missing target information in a round or paper | Use `literature.md`. For authorized maintenance of earlier paper identifiers, add interruption rules from `publication.md` and completion limits from `paper.md`. For open issues in a round, also use the issue requirements in `handoff.md`. |
| Read or use facts, check supports and dependencies, or investigate doubts | Use `evidence.md` first. For a specified proof check, include `proof-check.md`. Keep the original scope and cutoff for read-only tasks. |
| Graph setup, duplicate checks, publication, availability changes, or sharing with other pairs. Interrupted graph publication, missing graph publication events, index rebuild, migration, or full graph and history export. | Use `evidence.md` first, then the applicable steps in `publication.md`. For sharing, check input limits in `pair.md`. Write only with authority to manage the graph. Subgraph delivery does not trigger a full export. |
| Stop a round, record or confirm an interruption, or resume | Use the applicable steps in `recovery.md`. For an immediate stop, stop first. Do not wait for a complete handoff. For other tasks, use the request table. |
| Read or write handoffs, assess results, check counts, or correct pointers | For a normal handoff, first check status in `recovery.md`. In `handoff.md`, use "Handoff inputs and subsequent use" for inputs and "Format and completeness checks" for checks and counts. Include fixed references as necessary. For results, apply the mathematical and special criteria. For closure, use the normal sequence and handoff rules. Before replacement, always include "Archive the previous handoff before replacement". |
| Organize a paper, check contributions, prepare, revise, review, or compile a manuscript | For a separate paper task, use `paper.md`. For manuscript, presentation, revisions, or compilation, use `manuscript.md` for the assignment. For contribution or priority claims, use `originality.md`. For searches or source methods, include `sources.md`. In a round, use its pairs and budget. |
| Deliver a subgraph or check an existing package | Use `paper-export.md`. For checks alone, use "Checks at the delivery location". Include the source graph, branches, dependencies, archive, and permissions as necessary. Report discrepancies only. Do not add files, submit for review, or export again. |
| Estimate route prospects without applicable round limits | Use only missing defaults and counting units from "Limits for one round" in `round.md`. Do not assign work, start a round, or charge usage. |
| Save a sequence report or check forecasts | Use the archive or forecast rules in `progress.md`. Do not start research. |

Select only rules for the current phase. Combine overlapping ranges from both tables and the assignment list under `SKILL.md`.
Read-only queries can check status, handoffs, and evidence. Do not add a pause, resume, update pointers, publish facts, or start other tasks.
Pair assignment alone does not require the controller to read `worker.md` or `verifier.md`. For usage, admission, or completion, still check formal records.

## Project layout, dates, and fixed references

Use project paths and time zone. Examples can omit the task directory. Number rounds consecutively across the project. Keep the creation date when work continues on another day.

Omit empty directories if unnecessary. Keep original identifiers, revisions, and sources for inherited facts. A local file number cannot replace a project target revision.

| Project location | Records |
| --- | --- |
| Root | `AGENTS.md` and optional `PROJECT_RULES.md`, `SUBAGENT_MODELS.json`, and `TASTE.md`. At research setup, create `README.md`, `CURRENT.yaml`, and the shared `fact_graph/`. |
| `human/` and `additional_papers/` | Registered originals and specified supplementary papers. Directory presence does not authorize use. |
| `pre/PRE001/`, `pre/target.md`, `route_reviews/REVIEW001/` | Selection tasks, confirmed targets, and route reviews. Keep reports, individual records, and sources with their tasks. |
| `rounds/yyyy_mm_dd_roundNNN/` | Keep control and targets, routes and pairs, literature, computations, audit and recovery, paper sources and outputs, handoffs, and temporary work. Create files as each phase requires. |
| `out_papers/PAPER001/` and `progress_summaries/` | Separate paper tasks and summaries the user asks to save. Keep versions separate. Do not overwrite fixed research evidence. |

Keep the functions of the eight round directory groups. The examples below illustrate paths and identifiers. Cite the actual fixed version.

| Object | Example identifiers and locations |
| --- | --- |
| Route, pair, and submission | `ROUTE00301`, `R003P01`, `R003P01/v02`. Within the round, use `pairs/R003P01__route-name/`. Create `TASK.md`, `drafts/`, `submissions/v01/`, and `reviews/v01/` as necessary. |
| Computation and recovery | `R003P01/E001` uses `code/R003P01/runs/E001/`. The work directory is `code/R003P01/work/`. Use `audit/recovery/RECOVERY_001.md` for detailed recovery records. |
| Sources, originals, and papers | A full source can use `research_papers/pdf/L001__short-title.pdf`. A fixed copy of `H007@r1` can use `human/versions/H007/r1/notes.md`. `PAPER001P01` belongs to `PAPER001`. Its source list is `out_papers/PAPER001/research_papers/SOURCES.yaml` from the project root. |
