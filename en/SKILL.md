---
name: math-research
description: Select research problems from the user's interests and requirements. Record the problems the user chooses. Start a mathematical research round or run a sequence of rounds. Start a new round for a standalone check of a proof or proof step. Redo a completed round or resume an interrupted round. Summarize progress and estimate the chances of success for existing routes. Review a research project or its rounds to find other ways to prove or disprove the original claim. Integrate results into a paper. Update the register of contributed material. Use the project AGENTS.md from the same release.
metadata:
  version: "1.5.0"
---

# Mathematical research procedure

## 1. Entry and project layout

Before each task, read this skill and the research project's root `AGENTS.md`.
This applies to problem selection, new rounds, sequences of rounds, and recovery in the same round.
It also applies to progress summaries, paper tasks, route reviews, and material updates.
Treat a review or edit of these instructions as document work.

### Compare the release numbers

The controller performs this check once per task start or request to resume, whichever file the user invokes first.
Complete the check before you assign work, recover execution records, or write any task record.

1. Read the version declaration in the actual project root `AGENTS.md`.
2. Read `metadata.version` in the actual `SKILL.md` for the active research skill.
3. Compare all three parts of the release numbers, including the patch number.

If either file is missing or unreadable, stop. Also stop if either version is unknown or the versions differ.
Give the user both file paths and both versions where known. State the missing information and the reason for stopping.

Ask the user to use the files from one release. After the user synchronizes the files, repeat the check.
Leave both files intact during this check. A change to a version label alone does not synchronize their contents.
Use the actual files as evidence. Memory, skill listings, and the latest online release cannot establish a match.

After a match, apply the other entry conditions for the requested task.
Use section 2 for an ordinary new round, a standalone proof check, or an explicit request for a redo.
For a sequence, use section 2 to set the limit and identify the first round to count before setup.
Use section 9 to resume an interrupted round.
Use section 14 for a request to update the register of contributed material.

Select the procedure by the task the user requests and the subject of that task.
If the user does not name a task, use the result the user wants.

| User request | Procedure |
| --- | --- |
| Research problems that meet specified requirements or extend project results | Select research problems under section 16. |
| A choice of one or more proposed problems | Record the user's choice under section 16. Start research only if the user requests it. |
| A review of the project, research rounds, or the overall research approach | Start a route review under section 13. If the user wants other ways to prove or disprove the original claim, use the same procedure. |
| Progress, important results, remaining obstacles, or the next check on an existing route | Give a progress summary under section 15. Use this default if the user asks only for a general analysis of results. |
| The most promising current route or its chance of success within three rounds | Give the assessment under section 15. Start research only if the user also requests it. |
| A standalone check of a proof or proof step | Start one new research round under section 2. Assign new pairs and a new research budget. |
| The decision from an earlier review of a proof | Read the recorded decision. Answer directly without a new round. |
| A review of a complete manuscript | Assign the manuscript to a fixed worker and verifier under section 7. |
| A check of an earlier forecast | Use the forecast procedure in section 15. |
| A result inventory or a paper topic based on existing results | Use section 10. Prepare a manuscript when the user requests one. |

Apply the requested round range and focus within the selected task.
For example, “Review the rounds from `R039` to the latest round” requests a route review.
A question about repeated work on specific examples sets the focus of that review.
For a standalone check, the original round number identifies the source of the proof.
If the current task includes the review or repair, keep that work in the task.

If the user asks about progress so far and wants other routes to try, complete both procedures.
Follow the requested order. If the user gives no order, give the progress summary before the route review.
If the user asks only for a route review, compare earlier routes within that review.

For a request to repeat a paper task or route review, start a new task under its usual rules.

If the user requests a material update followed by another task, complete the separate update first.
Then apply the entry checks for the requested task. An update alone ends with its change summary.

### When the user requests contributed material

The project register for ideas, proof drafts, and unpublished manuscripts is `human/STATUS.md`.
Use new input from `human/` only on an explicit user request.
This rule applies to problem selection, rounds, progress summaries, route reviews, and papers.
Section 10 also requires a source check for papers that use results from contributed material.

If the user requests `human/` or an item from it for one of these tasks, first look for `human/STATUS.md`.
For a new task, do this before you create task records, assign pairs, or start subagents.
If the register is missing, stop the entire task. Report the actual missing path and tell the user to request a separate material update.

If the task that stops has active subagents, also send them stop requests.
Keep completed work, fixed versions, and the budget already used.
For a research round, record `PAUSE` under section 9.
For a paper, route review, or problem selection, mark the delivery or report incomplete in the task record.

For a request to use all of `human/`, consider only entries with completed registration.
For a named item, title, or manuscript, read only the corresponding register section.
Read the fixed manuscript if you need its meaning, conditions, or proof details.
Without a specified version, use the latest fully registered version of that item.
Complete a separate update before you use a requested version with incomplete or missing registration.
During routine work on these tasks, skip the manuscripts in `human/`.

### Apply project rules

For an ordinary new round or a standalone proof check, get any necessary confirmation first.
Then check the project root for `PROJECT_RULES.md`.
Use the same steps for problem selection, progress summaries, paper tasks, route reviews, and material updates.

If the file exists, read it before task setup.
If the file is absent, use the user's instructions and the usual defaults.
If it exists but you cannot read it, report its path. Wait for readable rules before you start the task.
Only the two required files take part in the release check.

For a redo, use the original round's fixed rules and exceptions under section 2, including a recorded absence.

For choices that this procedure permits, apply explicit instructions for the current task first.
For other permitted choices, use applicable project rules, then the defaults.
Distinguish requirements from preferences. Report the specific clauses that conflict.
Ask the user only if an unresolved conflict affects the task.
Keep the release check, fixed review, mathematical admission, and submission counting rules in force.

For problem selection or a route review, give each researcher the applicable clauses and task exceptions.
For a new round or paper task, record the rules as follows.

1. If the selected rules file exists, save its exact text as `PROJECT_RULES_r01.md` in the task directory.
2. Set `project_rules_ref` to the path of that fixed copy relative to the project root.
   Use `null` only if you confirm that the inputs selected under the task rules contain no project rules file.
3. Record this reference and any task exceptions with their scope in `ROUND.yaml` or `PAPER.md`, as applicable.
4. Give the researcher, workers, and verifiers the applicable clauses, task exceptions, and fixed record reference.

Both members of a pair use the same rules and exceptions.
Keep a task exception in its task record. Change the root file only upon an explicit request for a lasting change.

For same-round recovery, first confirm both recovery conditions in section 9.
Use the round's fixed rules and exceptions, including a recorded `null`.
Report any addition, change, or removal of the root file since that record.
If an older round has no rules record, examine that round's recorded user requirements.
Ask the user if a condition essential to the task remains unknown.

If the user explicitly changes the rules for an active round or paper task, keep the previous references and exceptions.
Record what changed and which work it affects.
Name the first affected step or submission.

Save new text in the next fixed copy, such as `PROJECT_RULES_r02.md`. Update `project_rules_ref` in the task record.
If the user explicitly removes all project rules for the active task, set its new reference to `null`.
The responsible roles examine only affected targets, support, and submissions again. Keep all pair identities and used counts.

### Project preferences for replies and writing

Only the controller reads `TASTE.md` and checks it for changes.
Subagents use the instructions that the controller gives them. They must not read the file.
These limits also apply to inherited conversations, replacements, and changes to preferences.

Before the controller prepares the first substantive reply, it checks the project root for `TASTE.md`.
If work on text for readers starts earlier, the controller checks before it writes or assigns that text.
If the file exists, the controller reads it. Otherwise, the controller uses the user's instructions and the usual defaults.
When the project changes, the controller checks the new project root.
If a new or restored context lacks the current preferences, the controller reads the file if available.

After each new user message, the controller checks for changes before it replies, writes, or assigns text for readers.
The controller also checks if the user reports a change or the controller finds one during work.

- If the file is new or its contents change, the controller reads it.
- If the file is unchanged, the controller can reuse its preferences across replies and rounds in that project and context.
- If the file no longer exists, the controller stops using its preferences.

Use the current preferences for the next reply, draft, or writing assignment to which they apply.
The user can give preferences in ordinary language for all text or for one type of text.
The user's explicit instructions for this task take priority within their stated scope, even after a file preference ends.
Use the applicable file preferences for the intended reader, choice of content, order, detail, and steps that need explanation.

Use these preferences for ordinary replies, requests for clarification, progress updates, and pause reports.
They also apply to problem reports, progress summaries, final reports on sequences, proof ideas, and papers.
If the user asks where to find the last handoff, follow `latest_handoff` in `CURRENT.yaml`.
If the user prefers the path first, start with that directory or the path to its `START_HERE.md`.

For a progress summary, give the scope and evidence under section 15.
For the final report on a sequence, use section 8.
You can omit routine failed attempts from text for readers.
State the mathematical conditions, evidence, and gaps that affect the result.
Use the project rules and this procedure for mathematical definitions and restrictions on methods.
Follow the rules for admission, review, handoff records, and delivery.

#### Give preferences to writers and reviewers (controller)

When you assign writing, give the applicable preferences to the writer and the reviewer.
If a change affects text still in draft or under review, tell both roles.
For assignments and changes, give each role its instructions separately, within its permitted inputs.
If a preference cites an excluded route, omit the round number and the route details.
Give only the writing instruction, such as “Identify the obstacle and explain why the transformation works.”

If the file or a preference no longer exists, tell each affected role which earlier file preferences to stop using.
Do the same when a change in scope removes a preference from an assignment.
If your context lacks your earlier instructions, tell each active writer and reviewer which file preferences now apply.
You can restate all current file preferences for that assignment.
If you do, say that they replace the earlier file preferences for that work.
If no file preferences apply, tell both roles.

If the text is still a draft, the writer uses the new preferences as work continues.
For a fixed version under review, the verifier uses the writing requirements in effect at formal delivery.
The worker uses the new preferences at the next revision of that text.
The worker submits the revision as a new version within the pair's remaining allowance.
Count that formal delivery once under section 5. A change notice alone counts as zero submissions.

### Human notes for a round, route review, or paper

When a round, route review, or paper task ends normally, create `human.md` in its directory. Keep any existing file intact.
For a new file, write only these two headings. Delivery can proceed with both sections empty.

```markdown
## New ideas for future rounds

## Observations on this round
```

For a route review, use “Observations on this review” as the second heading.
For a paper, use “Observations on this paper”.
Use the first section for a possible proof route, counterexample strategy, construction, literature lead, or case to test.
The second gives the author's observations about a specific route, theorem, lemma, or proof step.
An observation can express doubt. Use statements here and leave questions for the conversation.

Only enter a note for the author on explicit request. Preserve the author's meaning.
Filling in this file does not start a task.

| Request | Notes to read |
| --- | --- |
| Ordinary new round without a reference to these notes | Skip task directories' `human.md` files. |
| New round that cites a task's `human.md` | Read the first section for candidate routes. |
| Redo of a completed research round | Read the second section of that round's file. |
| A specific note, section, or both sections | Read the requested material. |

If an old file is absent or the default section is empty, record that no such notes were available.
Proceed with the requested task. If a specific requested note is unavailable, report the omission and its effect on scope.
Do not supply a missing note yourself.

In rounds, route reviews, papers, and problem selection, record each requested note's path and section in the task record.
Include the exact text or a fixed reference, the checks, and the outcome.
Continue with the recorded note after an edit unless the user explicitly changes the task.
Use the usual admission procedure before using a human judgment as a mathematical premise.
If you select material from the project `human/` directory through a note, apply its version, permission, and use rules.
Reading a task's notes alone does not require `human/STATUS.md`.

### Project layout

In project management records, use paths relative to the project root.
For example, cite `out_papers/PAPER001/research_papers/SOURCES.yaml` in the project records.
In these instructions, paths within a task can omit the task directory.
The shared `fact_graph/` stays at the project root.

For paths in a claim list, subgraph, or delivery package, use the base directory that each field specifies.
In the example in section 10, the fixed manuscript and delivery package have the same root directory.
For an independent package, specify the base directory for each relative path under section 6.

Use the user's time zone for dates.
The project default is `Asia/Shanghai`.
Number rounds consecutively across the project.
When work continues on a different date, keep the creation date in the round name.

The tree shows permitted locations. Create files only at the necessary research stage.
`R003`, `R003P01`, `L001`, and the date are examples.

```text
project/
  AGENTS.md
  PROJECT_RULES.md                 # Optional
  SUBAGENT_MODELS.json             # Optional
  TASTE.md                         # Optional preferences for replies and writing
  README.md
  CURRENT.yaml
  fact_graph/
    HEAD.yaml
    index.jsonl
    facts/F0042/r1.json
    supports/S0017/r1.json
    graphs/G0008.json
  additional_papers/
  progress_summaries/              # Only when the user asks to save a summary here
    PROGRESS001.md
  human/                           # Optional contributed material
    notes.md                       # Contributor chooses the filename
    STATUS.md
    versions/H007/r1/notes.md      # Fixed source when a copy is necessary
  pre/
    PRE001/
      PRE001.md
      researchers/
        RESEARCHER01.md
        RESEARCHER02.md
        RESEARCHER03.md            # Only if the third researcher participates
      research_papers/
        SOURCES.yaml
        pdf/
    target.md                      # After the user selects a problem
  route_reviews/
    REVIEW001/
      REVIEW001.md
      human.md
      researchers/
        RESEARCHER01.md
        RESEARCHER02.md
        RESEARCHER03.md            # Only if the third researcher participates
  rounds/
    yyyy_mm_dd_roundNNN/
      PROBLEM.md
      PROBLEM_r02.md               # Only if the target changes
      ROUND.yaml
      PROJECT_RULES_r01.md          # Fixed copy if project rules exist
      ROUTES.md
      CHECKPOINT.yaml              # Only for extra recovery information
      human.md
      code/R003P01/
        work/
        runs/E001/                  # RUN.yaml, fixed code, inputs, outputs
      audit/
        EVENTS.jsonl
        recovery/RECOVERY_001.md    # For a detailed recovery record
      src/                         # main.tex, references.bib, CLAIMS.yaml
      out/                         # paper.pdf, BUILD.yaml
      research_papers/
        RESEARCH.md
        SOURCES.yaml
        pdf/L001__short-title.pdf
      pairs/R003P01__route-name/
        TASK.md
        drafts/
        submissions/v01/SUBMISSION.md
        submissions/v01/PROOF_IDEA.md
        reviews/v01/REVIEW.md
      final/
        START_HERE.md
        RESULT.yaml
        FRONTIER.md
      temp/
  out_papers/
    PAPER001/
      PAPER.md
      human.md
      PROJECT_RULES_r01.md          # Fixed copy if project rules exist
      INVENTORY.md
      research_papers/
        RESEARCH.md
        SOURCES.yaml
        pdf/
      audit/
        EVENTS.jsonl
      code/PAPER001P02/runs/E001/   # RUN.yaml, fixed code, inputs, outputs
      pairs/
      src/
        main.tex
        references.bib
        CLAIMS.yaml
      fact_subgraph/
        MANIFEST.yaml
      out/
        paper.pdf
        BUILD.yaml
```

Keep the eight round-directory functions and the shared project fact graph.
Empty directories are optional.
Do not create empty proofs, reviews, PDFs, or future submission versions.

Use stable identifiers for the objects in the table.

| Object | Example |
| --- | --- |
| Target and revision | `T001@r1` |
| Problem selection | `PRE001` |
| Logical pair | `R003P01` |
| Route | `ROUTE00301` |
| Formal submission | `R003P01/v02` |
| Fact and revision | `F0042@r1` |
| Support and revision | `S0017@r1` |
| Project graph | `G0008` |
| Paper task and pair | `PAPER001`, `PAPER001P01` |
| Route review | `REVIEW001` |
| Material update | `U001` |
| Contributed item and revision | `H007@r1` |
| Literature source | `L001` |
| Computation run | `R003P01/E001` |

Each pair belongs to one research round or one paper task.
New rounds and paper tasks use new pair identifiers.
During recovery within the same round, keep its pair identifiers.
Inherited facts keep their original identifiers, revisions, and source references.

At each launch or replacement, specify the role's task, applicable rules, permitted inputs, and output paths.
At each launch or replacement, specify the role's task, applicable rules, permitted inputs, and output paths.
For a pair, give the location of its `TASK.md`.
If your conversation contains excluded material, start the agent with `fork_turns: "none"` or its equivalent.
Give the agent only permitted inputs. This also applies when you have read another pair's pending proof.

Use fresh contexts for independent drafts in problem selection and route reviews.
The same rule applies to independent work in a redo.

A replacement keeps the logical role, pair, and used budget. Supply only the permitted records and material it needs.
Keep the assigned verifier through repairs. Never replace a verifier to obtain a different decision.

Only one controller at a time may write shared records in a project.
Assign task and object identifiers, update shared control files, and publish graph versions in sequence.
Subagents can search, develop proofs, and review submissions in parallel. Copy admission decisions exactly.

An agent session identifier is only an additional reference.
It does not replace the logical role or pair identifier.
For historical evidence, refer to fixed records with their identifiers, versions, and actual paths.
`CURRENT.yaml`, `HEAD.yaml`, and `final/` are changeable entry points.
They are not sufficient identifiers for fixed historical evidence.

### Messages and records

For assignments, checks, and transfers, identify the task and the location of the required version.
Where necessary, specify the entry, paragraph, or step. Quote only the text necessary for comparison.
If the recipient can read the file, do not send the full text again.
The recipient reads the source within the limits of the role. A full review covers the complete fixed version.

Apply the same access limits to references and extracts.
If a file contains restricted material, give the recipient only the permitted parts.
If the recipient cannot read the specified version, check the path and permissions.
Report any material that remains unavailable. A message summary cannot replace necessary evidence.

Each subagent reports its status, output locations, obstacles, effects, and decisions it needs from the controller.
Use section 3 for researcher reports and section 5 for worker and verifier reports.
There is no fixed message format, length, or separate return file.

#### What the controller reads

| Next action | Required information |
| --- | --- |
| Check progress, request more information, forward a source request, or arrange repairs within scope | If the message is sufficient for scheduling, read only the message. You usually do not need the full proof or `PROOF_IDEA.md`. |
| Check a fact, local decision, method change, dependency, restriction, or count | Find the formal record. Read the complete statement, conditions, and evidence for that item. |
| Compare routes | Read the methods and necessary draft passages. For a full comparison, read the complete sections on those routes. |
| Explain a proof | Read the specified proof and its review. For a new proof check, use sections 2 and 4. |
| Assess a possible proof or disproof, stop a sequence early, finish a standalone check, or investigate an existing result | Read the full applicable reviews. Check the fixed target, evidence, scope, main goal, and additional requirements. |
| Combine reports or confirm manuscript delivery | Read the full reports or decisions specified in sections 10, 13, and 16. Check the original evidence as necessary. |

Use messages alone only for scheduling. Check formal records for budgets, events, publication, round completion, and delivery.

If a message conflicts with a record, check the task, version, and applicable corrections.
If doubt remains, ask the responsible role for clarification. Do not use a disputed conclusion until you resolve the conflict.
The controller checks existing decisions and their scope. Only the authorized roles can make new mathematical decisions.

In the same context, you can reuse a check if you can still locate the fixed version.
First confirm that the contents and conditions of use still apply.
If a version, dependency, permission, or availability changes, read the affected material again.
Do the same if a specific doubt arises.
If you lose context or cannot confirm the scope of a check, read the necessary fixed records again.
Keep the input limits and cutoff dates for redos, recovery, and historical queries.

## 2. Start a new round — controller

For an ordinary new round, use only the user's requirements, `CURRENT.yaml`, the current fact graph, and the latest applicable handoff.
User requirements can include the permitted selection material for a chosen problem, as specified below.
Use the entry check in section 1. User requirements include this round's project rules and subagent settings.
For ordinary startup, skip previous pair directories, submissions, verifier reviews, drafts, and checkpoints.

For a standalone proof check, also use the specified earlier text and the evidence permitted under section 4.
After a redo, use section 8 to select the next ordinary round's target and frontier.
For a redo, select historical inputs as specified below before you assign work.

If the user cites a progress summary, use only content permitted for this round under section 15.
For a problem from section 16, identify the selected target before you create the round.

Use section 9 to record a previous pause or resume an interrupted round.
Recover execution records only when both conditions in section 9 hold.
Before new-round setup, complete any necessary confirmation from section 9.

1. Read the user's target, limits, changes, and interruption report.
2. If `CURRENT.yaml` exists, read it. Identify the current round, latest handoff, and current graph separately.
3. Check the round status under section 9. For recovery, use section 9 instead of the next steps.
4. For an ordinary new round, check and read the input handoff as specified below.
5. Read the complete records that the task requires from the selected graph.
6. Record the new round, exact target, fixed handoff reference, rules reference, exceptions, policy, and new budgets.
7. If no graph exists, publish the initial project graph under section 6.
8. Record the fixed reference to the published input graph.
9. Apply the subagent model settings in `AGENTS.md`.
10. Assign the literature task to the researcher.

If the project has no research records, initialize them at the start of the first round.
Use `R001` for that round. For each later round, add one to the highest project round number.
Set `CURRENT.yaml.current_round` to the new round. Update `latest_handoff` only after the handoff is complete.

An initial graph can contain no accepted results.
For an ordinary new round, read current facts through the root `fact_graph/HEAD.yaml`.
Do not replace a newer current graph with the graph in an older handoff.
A new conversation does not automatically create a new round budget.
Do not read `additional_papers/` during routine startup or recovery.

For each necessary pair, create a new identifier, role assignments, and a `TASK.md` record.
Start each pair's submission sequence at `v01`.
Do not transfer previous pairs, pending reviews, or used submission counts into the new round.

### Read the handoff for an ordinary new round

The first round has no input handoff. If a required handoff is missing, report the gap.
Do not treat a missing handoff as the start of a new project.

1. Check the latest applicable entry in `RESULT.yaml` for the selected handoff.
   Check the round number, record type, time, pause status, completeness, and missing items.
2. Check the files and fixed references under section 8. If only `latest_handoff` needs correction, update it after verification.
3. Read all of `START_HERE.md`, the fixed problem statement in use, and `FRONTIER.md`.
4. Check the relation to the main target, additional requirements, restrictions, open work, and next action.
   For a standalone proof check, keep the separate findings in section 8.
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

### Round records

| Record | Required information |
| --- | --- |
| `README.md` | Project purpose, rule locations, date and path conventions, adopted policy location, reading order, supplementary-paper rule, deferred features. No separate progress ledger. |
| `CURRENT.yaml` | `project_id`, `current_round`, `current_fact_head`, `latest_handoff`. `current_fact_head` points to root `fact_graph/HEAD.yaml`. Fill paths only after targets exist. |
| `PROBLEM.md` | Original question, exact target, identifier and revision, objects, quantifiers, ranges, hypotheses, conclusion, definition references, additional requests, uncertainties, changes. |
| `ROUND.yaml` | Round identifier, creation time, preceding round in execution order, target revision and path. Fixed input and output graphs, budgets, started pairs, policy, and user instructions. Include `input_handoff_ref`, `project_rules_ref`, `subagent_models`, and task exceptions. |
| `ROUTES.md` | Route identifier, purpose, core method, sources, accepted inputs, distinguishing features, proof gaps, pair assignment, outcome, and stop reason. |
| `CHECKPOINT.yaml` | Optional. Record only recovery information absent from formal records, such as an open request or the next step in a draft. |

### Assign target identifiers and revisions

Assign target identifiers and revision numbers across the project.
Before you assign a new identifier or revision, check the formal research records and `pre/target.md` if present.
For this check, read only the necessary identifiers, revision numbers, and fixed source references.
Keep the identifier for the same target. Give each new target a unique identifier.

Each revision identifies one mathematical statement. Keep its fixed source.
For a change to the hypotheses, scope, or conclusion, add one to the highest revision number for that target.
Record the revision from which the change starts. This can be an earlier revision.

For example, the list shows `T001@r1` and a round already uses `T001@r2`.
A different change to `T001@r1` gives `T001@r3`. Record `T001@r1` as its source.

### Keep the inputs for the round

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

### Start research on a selected problem

If the user also requests research when selecting a problem, first record the choice under section 16.
Use the specified revision or, by default, the last revision the user confirmed.
If the request identifies one problem, use it without further confirmation.
In a new project with one confirmed problem, a request to start research selects that problem.

For several selected problems, start with the user's first priority.
If the first problem is unclear, ask which one to start.
Work only on that problem unless the user authorizes research on others.
If the user requests continuation of existing work, use the recorded agreement and its applicable changes.
For a separate claim, skip the selection content unless the user cites it.

1. Apply the entry checks in section 1 and any necessary confirmation in section 9.
2. Identify the main target, the first round's target, the additional requirements, and the limits.
3. Check the admitted evidence that remains available and meets the restrictions in section 6.
4. If this evidence settles the claim and the user requests only that decision, report the basis and zero completed rounds.
5. For a new ordinary round, use the latest handoff in execution order and the current graph.
6. Apply the ordinary rules for project settings, permissions, budgets, and literature work.

For a first round without a handoff, use `input_handoff_ref` with the value `null`.
Neither `PRE001.md` nor `pre/target.md` supplies an input handoff or a fact graph.
When the problem changes, continue the project round numbers.

From `pre/`, read only the selected entry, corresponding report passages, applicable corrections, and necessary source records.
Read the specified original texts within their permissions.
For reused inputs, check current permissions and support restrictions under sections 6 and 14, including indirect dependencies.
Read an individual researcher's record only if the user requests it.
A reference to another problem does not authorize research on it.

| Round record | Inputs from problem selection |
| --- | --- |
| `PROBLEM.md` | Give the full statement, identifier, and revision for this round. If the target matches the confirmed version, you can copy its statement. For a subtarget, explain its relation to the main target and identify missing deductions. |
| `ROUND.yaml` | Record the user's exact request, the main target version, the report and problem numbers, user changes, and restrictions. Specify the permitted inputs. Keep the necessary extracts or fixed source locations for a redo. |
| `ROUTES.md` | Identify the routes and first checks you select, their sources, and the steps that still need proof. |
| `research_papers/` | Under section 3, record the source versions, exact locations, and basis for admission. |

If the round target is the main target, cite its fixed `PROBLEM.md` version in `ROUND.yaml`.
Otherwise, keep the main target text or a fixed reference in the agreement.
Later edits to `pre/target.md` do not change the fixed input.
The path to that file or a target number alone cannot identify the original input.

For example, `T001@r1` asks for a proof of $P(d)$ for every integer $d \ge 3$.
If the user says "Start with $d=3$", give that subtarget its own identifier, such as `T003@r1`.
A proof of $P(3)$ alone leaves the general claim open.
If the user limits the main target to $d=3$, record a revision, such as `T001@r2`.
Apply section 8 to that revision. Do not extend its result to the original scope.

### Start a round for a standalone proof check

A standalone request to check a specific proof or step authorizes one new round.
Even if other evidence settles the claim, do the check.
If you cannot identify the intended proof version, ask the user which version to check.
Complete any necessary confirmation under section 9 before you start the round.

1. Add one to the highest round number in the project.
2. Use the latest handoff and the current fact graph as for an ordinary new round.
3. Apply the current project rules, permissions for materials, and user instructions.
4. In `ROUND.yaml`, identify the proof or step as part of the user requirements. Omit `redo_of`.
5. In `PROBLEM.md`, record the mathematical claim, hypotheses, scope of the check, and location of the fixed evidence.
6. Assign new pairs as necessary under section 4. Use the budget of the new round.
7. Record the permitted inputs in each `TASK.md` as specified in section 4.

The default limits are four pairs and four formal submissions per pair, including the first submission.
Apply each limit that the user specifies within its stated scope.
In a sequence, also apply its round limit and cumulative limits.
Keep the original submissions, reviews, handoff, and budget usage unchanged.

For example, the latest round is `R041`. The user requests a check of the last step of Lemma 4 in `R037P03/v02`.
Start `R042` with `R041` as the preceding round. Pair `R042P01` starts at `v01`, even if `R037P03` used all four submissions.
For the report, use section 5. For the result and handoff, use section 8.

### Run a sequence of rounds

Start a sequence only on the user's explicit request or agreement.
A sequence normally has one main target. Its original claim is the statement of that target.
Use the request and problem statement to identify the exact revision and hypotheses.

Work on several problems only on an explicit request. Follow the user's order. Assign each round to one main target.
Subtargets use the rounds and allowances of their main target.
Apply each method, material, and budget restriction within its stated scope.

Use the agreed round limits for the sequence or for each problem. Each limit must be a positive integer.
If the agreement gives no such limit, ask the user for one before you start.
For example, two rounds per problem for two problems permit up to four rounds in total.
An unused round for one problem does not increase another problem's limit.
If both types of limit apply, keep within both.

When a sequence starts with an ordinary new round, check the evidence before you create that round.
Use only admitted evidence that remains available and meets the restrictions.
If the user requests only a decision and the evidence settles the claim, report the basis and zero rounds.
In a sequence of problems, apply this check to each problem under section 8.
If the user explicitly requests an independent redo, do the redo with its permitted inputs.
If the user specifies a proof method, check which method the admitted proof uses.

By default, count from the next new round.
If the request includes a resumed round, count that round after its handoff.
If the user requests new rounds after recovery, count from the first new round.

A redo uses a new round number, new pairs, and a new budget. Use the original round's fixed inputs.
After the redo, use section 8 for the next ordinary round.
If the first round to count is unclear, ask the user.
Ask this question together with any confirmation that section 9 requires.

In the first round you start or resume, record the user's exact request in `ROUND.yaml`.
Keep the fixed statement or a fixed reference for each main target and its revision.
Record the order, the first round to count, the stopping point, and the conditions for a change of problem.
Identify the additional requirements for each problem.

For each problem and the full sequence, record the applicable limits on rounds, pairs, and formal submissions.
For each cumulative limit, identify the work it covers. Use the usual round limits unless the agreement changes them.
For a resumed round, append this agreement to the existing requirements.

If the user changes the agreement, append the change to its original entry in `ROUND.yaml` before work continues.
Include any change to target versions, order, limits, rounds in scope, stopping conditions, or restrictions.
A change of priority in `pre/target.md` alone does not change this agreement.
Keep the original entry and all changes. For each change, record the round or step where it takes effect.
In each later or resumed round's `ROUND.yaml`, cite the exact entries for the agreement and its applicable changes.

Identify the main target version for that round. Apply the latest instruction in effect for each item during work and recovery.

For each round in scope, check the formal ending record and the actual handoff under section 8.
Count each round once, after normal completion and a complete handoff.

Complete the handoff under section 8 before you create the next round or assign its work.
Pairs can work in parallel within one round. Each new round has its own pairs and budget.
Carry the amount used under each cumulative limit forward to the next round.

### Reserve rounds, pairs, and submissions for later problems

Use this procedure when the user requires an attempt at every problem.
Identify the first check for each later problem.
Before the first round, check that the minimum work fits all applicable limits.
If it cannot fit, apply any priorities for this case that the user specified.
If a choice remains necessary, explain the conflict. Ask the user for all necessary choices together before you start.

1. Check which problems still need a round. Use the evidence and additional requirements in section 8.
2. If there is only a total round limit, reserve one round for each later problem that needs one.
3. Estimate the pairs and formal submissions necessary for each first check.
4. Reserve those allowances under the applicable limits. Follow any specific allocation or change conditions from the user.
5. Record the plan in `ROUND.yaml`. Keep planned amounts separate from actual use.

A check of the literature alone uses no pair or formal submission.
If a fixed pair must review the first check, reserve enough pairs and submissions for that work.
If the work changes, update the estimates and the plan before the next allocation.
If the limits no longer cover the minimum work, use the same rule for user choices.

Before you assign work, start a pair, or authorize delivery, check that the later checks can still proceed.
If the next action would use a necessary reserve, withhold that action.
In that case, complete the necessary reviews. Complete the handoff before the agreed change of problem under section 8.

For example, the first check on problem B needs one pair and one formal submission.
If only one submission remains, do not authorize another delivery for A.
The reservation uses no submission. Count the delivery for B only when its verifier receives it under section 5.

### Redo a completed research round

On an explicit request, assign the new round a number one greater than the highest project round number.
This applies to the latest completed round and to any earlier completed round.
For example, after `R010`, a redo of `R003` starts `R011`. Its preceding round in execution order is `R010`.
Keep all records of the original and later rounds intact.

If the round is interrupted and the user requests continuation, resume the same round under section 9.
For a redo, allocate new pairs and budgets under its requirements. Select models under the new-task rules in `AGENTS.md`.
Each pair starts at `v01`. Pending reviews and used counts stay with the original round.

1. Use the original `ROUND.yaml` to locate the fixed target, user requirements, project rules, exceptions, input graph, and input handoff.
2. Read the handoff version that the original round used. A redo of the first round uses its initial question and requirements.
3. Use the original fixed input graph by default, even if a paper task published a graph between rounds.
   For example, `R002` ended at `G0010`, but `R003` started at `G0011`. A redo of `R003` uses `G0011`.
   Use `G0010` only if the user explicitly selects that earlier state.
4. Apply the original fixed project rules and exceptions. Record the rules you use under section 1.
   Apply current material permissions and any other use restrictions that cover this task.
5. Read the original round's human notes under section 1. Treat any old conclusion in a note as a claim to check.
6. In the new `ROUND.yaml`, identify the original round in `redo_of`. Record the selected inputs and each explicit user adjustment.
   Identify any change to the historical inputs that current use restrictions require.

For a selected problem, use only the selection inputs permitted at the start of the original round.
Exclude later solutions, route assessments, and comparisons from independent work.
Do not give independent roles the entire original `ROUTES.md` to reconstruct selection inputs.
Do not infer a missing version from the current selection list.

If you cannot establish a necessary fixed input, including selection material, identify the missing record.
Ask the user to supply or confirm the historical inputs before you proceed.

Keep `CURRENT.yaml.current_fact_head` at the project graph entry. Leave `HEAD.yaml` at the current graph.
Set `CURRENT.yaml.current_round` to the new round. Update `latest_handoff` only after its handoff is complete.
If an external interruption stops the redo, use section 9 for that new round. Keep its used budget and input limits.

### Keep independent work within the selected inputs

Read only the necessary fields and exact fact and support versions in the historical manifest.
Follow dependencies within that same manifest. Check each selected fact and support for current availability and use restrictions.
Exclude withdrawn or invalid support. A later proof of the same fact cannot replace it in the starting material.

For a contributed item, supply its permitted fixed manuscript and current permissions.
Exclude attempt results that the original or later tasks added to `human/STATUS.md`.

At startup, skip the original round's own handoff, route outcomes, submissions, reviews, and paper.
Exclude facts, proofs, and deductions that the original round or subsequent rounds and paper tasks added.
Later handoffs, papers, progress summaries, and use records can disclose the same material. Keep it out of independent assignments.

Start each independent researcher, worker, and verifier with `fork_turns: "none"` or its equivalent.
Specify each role's reading limits in the task records. Supply only permitted historical inputs, applicable rules, and permitted human notes.
Researchers can search sources independently. Pairs can develop new proofs through the usual admission channels.
Record the actual source or deduction even if it gives the same result again.

If a note identifies an old proof step, assign a targeted check to a fixed pair in the redo.
Use section 4 for access to the earlier text and section 5 for the report.
Charge the pair and its formal submissions to the redo budget.

Keep the old text and comparison findings from pairs that still work independently.
This includes passages from human notes that disclose the excluded work.
Record the actual dependencies of each finding. Apply any change in support availability or permission to the affected work.
Compare each independent result only after its evidence and admission record are fixed.
Compare the round's overall results after the corresponding independent work is fixed.

### Record the use of contributed material

Treat items that the user names as part of the current request. Apply sections 1 and 14.

When you select an item, record its identifier, version, route, and intended use in this round's `ROUTES.md`.
After every change to that use record, immediately update the item's use history in `human/STATUS.md`.
Include the material version, round, route identifier, and evidence location.
Record an attempt only after it occurs. Then enter its result or obstacle in both files.

If an interruption separates the two writes, use this round's `ROUTES.md` to complete the existing register entry.
Count each attempt once. If a retry condition requires a search of earlier rounds, leave it for a material update.

### Use a route review that the user cites

During ordinary startup, skip `route_reviews/` unless the user cites material there.
If the user cites only a task's `human.md`, read only the requested notes under section 1.
If the user requests the review itself or one of its routes, read the summary.
For example, route 2 of `REVIEW001` refers to `route_reviews/REVIEW001/REVIEW001.md`.
Read the completion note and any corrections for the original route number.
Read an individual researcher record only if the user explicitly requests that record.

Select routes that fit the target, project restrictions, and permitted graph evidence for this round.
For each route you select, record the review identifier and route number in this round's `ROUTES.md`.
Treat proposed routes as leads. An unadmitted claim cannot serve as an established premise.

Use `LITERATURE` for eligible source extracts under section 3.
If an admitted extract settles the exact target, record how its statement and conditions match the target.
That result needs no separate proof pair.
Send new deductions to a fixed pair for `DERIVED` admission under section 5.

### Set the research budget

Apply the order in section 1 to permitted research limits and result policies.
Record the adopted limits and result scope in `ROUND.yaml`. Section 8 gives the default result policy.

| Field | Default for a new research round |
| --- | --- |
| `max_pairs` | 4 pairs. The round can use a limit of 3. A slot can remain available for later work. |
| `max_formal_submissions_per_pair` | 4 submissions per pair, including the first submission and up to 3 repairs. |
| `started_pair_ids` | Start with an empty list (`[]`). Add a pair when it starts proof or review work. |

Count exploration, combination proofs, and separate lemma tasks against the pair limit.
Completed and failed pairs use their slots even when work runs in sequence.
Same-pair repairs and same-round recovery keep the original slot.
Literature work, route planning, fact reads, and administrative recovery use no slots.

Use `started_pair_ids` to count started pairs. Use the delivery records under section 5 to count formal submissions.
Preserve these counts across pauses and sessions of the same round.
If a count is unknown, determine it from formal records before using the remaining budget.
Get the user's explicit agreement before you exceed an adopted research limit.

Before each assignment, pair start, or formal submission in a sequence, check the formal records in scope.
For each resource, calculate actual use and the amount left under the round, problem, and sequence limits.
Check the reserves for later required problems before authorization. Do not count reservations as use.
Include usage from the active or paused round. Count each charge once.

If pairs share a limit on formal submissions, arrange one delivery at a time.

1. Check the remaining allowances for the pair, round, problem, and sequence. Protect the reserves for later problems.
2. If all limits permit delivery, authorize one pair to send the specified version.
3. When the assigned verifier receives the fixed version and the request for a formal decision, record the submission.
4. Check the next request against the updated counts. You do not need to wait for the decision.

If delivery fails, the count stays the same.
If an interruption leaves delivery in doubt, check the formal records before you allocate the remaining allowance.
Workers can prepare drafts in parallel. Verifiers can review submissions in parallel.

For example, the pairs have used five of six submissions with no reserve. Two pairs have drafts ready.
Authorize only one delivery. The verifier reviews the sixth submission.
The other pair keeps its draft. Record the limit that prevented delivery in the handoff.

At the cumulative pair limit, start no more pairs. An active pair can finish authorized work within its other limits.
Authorized literature work can also continue within its own limits.

## 3. Literature research — researcher

For literature leads, use section 13 during a route review and section 16 during problem selection.
Use the procedure below for admission in research rounds or paper tasks.

1. Search for previous results, limits, counterexamples, corrections, and open directions.
2. Read the source text and the context necessary for each result.
3. Record source metadata in `research_papers/SOURCES.yaml`.
4. Extract the full definitions, hypotheses, quantifiers, ranges, and conclusions.
5. Record the exact source location and the notation changes for each fact.
6. Accept faithful literature facts through `LITERATURE`.
7. Record the research boundary, target gaps, and search limits in `RESEARCH.md`. Add the admitted fact identifiers after publication.
8. Give the controller the full admission records and route material. You can cite their locations in the message.

Report new fact IDs. For facts without IDs, cite the admission entries.
Summarize the conclusions and conditions that affect the target. Identify possible direct proofs or refutations.
For each proposed route, give the method and main obstacle.
Distinguish admitted facts, literature leads, and unproved proposals.

If sources conflict, a source is unavailable, or hypotheses differ, identify the affected decisions.
Before use or publication, the controller reads each applicable admission entry, theorem, and conditions in full.
The controller checks the necessary sources.
For a possible solution or conflict, the controller reads the full source passage and its correspondence to the target.

During a route review or problem selection, make no admissions.
Report the location and status of your independent draft and any unfinished work. You can give the number of proposals.
After comparison or further checks, report affected items, changes, new leads, disagreements, and missing evidence.
Keep the details in your own record. Follow sections 13 and 16 for access to other drafts.

Search snippets are leads, not sufficient evidence for a full theorem.
If the source is insufficient, keep the item as a lead.
Distinguish definitions, local hypotheses, admitted theorems, conjectures, and experimental observations.

For a proved claim, record its proof location or the proof source cited by the text.
Definitions alone need no proof location. Claims of existence, uniqueness, or equivalence attached to a definition need evidence.
The researcher can admit a faithful extract through `LITERATURE` without a new proof or a verifier review.

Each source record contains its identifier, title, authors, year, link or document identifier, version, retrieval time, and access limits.
If available, include the actual PDF path or a different location for source text.
Keep a different source record for each revision.
For the same version, reuse the source identifier and PDF, including material from problem selection.
Do not create placeholder PDFs.

When you reuse a source from selection, check the version and the original conditions against the current target.
A citation in a problem report alone cannot establish a claim.
Admit a faithful extract through `LITERATURE`. Send proposed equivalences, extensions, and new counterexamples to a pair for `DERIVED` review.

Notation changes must keep the mathematical meaning unchanged.
Keep quantifier order, parameter ranges, norms, topology, regularity, uniformity, and constant dependencies unchanged.
If a source uses another definition under the same name, retain the source definition and hypotheses.
Before using the theorem, check that the current objects meet its hypotheses.
If a hypothesis fails, give any proposed generalization to a pair as a new claim.
If a change requires proof of equivalence or another condition, give the original fact and proof obligation to a pair.

If an admitted literature result directly settles the exact target, record how its statement and hypotheses match that target.
The controller can then report the result without a proof pair.
Additional requests for a new proof or a stronger result stay separate tasks.
Report an unsuccessful search only in its actual search scope.
Do not claim global novelty from a search without a match alone.
For a paper's originality claims, use the complete checks in section 11.

List, scan, or read `additional_papers/` only for material the user requests. Do not monitor this optional directory.
In a round or paper task, record actual use in `RESEARCH.md` and `SOURCES.yaml`.
For problem selection, use the records in section 16.

Keep the original user paths and filenames.
The papers can stay at their original paths.
Subsequent use of accepted facts does not make another directory scan necessary.

## 4. Assign different routes — controller

This route procedure applies to research rounds. For paper work, use the scopes and limits in section 10.

1. Compare candidate routes by their primary construction, reduction, and proof method.
2. Before work starts on duplicate plans, remove those plans.
3. Select tasks that fit the unused round slots and any applicable cumulative limits in section 2.
4. Create a `TASK.md` for each pair that will start.
5. Give the worker its task and permitted fact versions.
6. Bind a separate verifier to that worker.
7. When proof or review work starts, record the pair in `started_pair_ids`.

Shared background theorems do not make two routes identical.
Keep proposed bridges and expected lemmas as unproved targets.
If an active route changes its core method, count the new work as a new pair.
Repairs to the same method stay in the existing pair.

Give both roles one `TASK.md` for their pair. Identify the round or paper task, pair, fixed roles, target, scope, and outputs.
Specify the input graph, permitted fact versions, constraints, and stop conditions.
Include the pair's submission limit, shared limits, authorization rules, and exceptions. Check actual use in formal records.

For research routes, add the route ID, core method, distinctive features, and proof gaps.
For other tasks, describe only the assigned work.

For common definitions and requirements, you can cite the permitted fixed version and exact passage.
Specify support versions, evidence, or source passages where necessary.
For a redo, specify the permitted support versions or fixed evidence for each premise.
If `ROUND.yaml` or `ROUTES.md` includes excluded material, supply only permitted clauses or extracts.
Keep earlier agreements. Record each material change, where it takes effect, and the work it affects.

Within their permitted inputs, pairs can share admitted facts, source requests, candidate claims, method outlines, and administrative progress.
Except for the checks below, keep unaccepted proof text within its pair and the controller's administrative scope.
A different pair can take a candidate claim as a target. It needs admission before use as a premise.

Assign connecting arguments to the original pair within its scope and budget or to another available pair.
In a sequence, check the budgets under section 2 before either assignment.
The paper pair assigned to this work revises the structure or wording of the manuscript.

### Access to an earlier proof for a check

The exception applies only to these pairs.

- A pair that the controller assigns to a standalone proof check at the user's request.
- A pair that the controller specifically assigns to a targeted check in a redo.

In `TASK.md`, specify the permitted submission version, passages, context, and dependencies for each check.
Within the permissions for the material, these pairs can read the specified parts of the fixed earlier draft.
This includes an unaccepted version. Limit access to the listed passages and the context and evidence necessary for the check.

The earlier text is the object of the check. Its claims keep their admission status.
Keep this text and the findings outside the inputs for independent work under section 2.

## 5. Submit and review — worker and verifier

### Worker procedure

1. Read your `TASK.md` and the permitted facts. For repairs, read your pair's formal review directly.
2. Complete your assigned research or paper work within its recorded scope and hypotheses.
3. Save useful drafts and specific failed steps in your own `drafts/` directory.
4. Request missing external facts from the researcher through the controller.
5. If a research route's core method must change, report the change to the controller.
6. Prepare the next formal submission in the remaining budget.
7. If pairs share a submission limit, get the controller's authorization for this version under section 2.
8. Save the submission in `submissions/vNN/`. Do not change this version.
9. Send the fixed version to your assigned verifier. Explicitly request a formal decision.

Use `v01` for the first submission. Increase the version for each formal repair within the task's actual limit.
Put the proof in `SUBMISSION.md` or in a clearly identified `proof.tex`.
Keep one authoritative proof body for each submission.
For non-proof work, submit the assigned report.
Include a separate `PROOF_IDEA.md` under section 12, fixed to the same submission version.

Record the formal delivery time, pair, worker, version, target revision, and numbered claims.
Include full statements, hypotheses, fact versions, the full argument, computations, changes, and unfinished work.
For a specific proof or method, identify the exact support version or fixed proof submission.
For repairs, record the response to each review defect and the effect of the change.
Do not edit a fixed submission during review.

#### Prepare a repair

1. Check the previous fixed version and your pair's review. Identify each defect and its effects.
2. Copy reusable files from that submission into `drafts/`. Keep the copy independent of the original.
3. Change only the necessary text, references, and explanations. If necessary, rewrite the argument.
4. Check affected definitions, hypotheses, steps, dependencies, computations, numbering, and cross-references.
5. Check `PROOF_IDEA.md` under section 12.
6. Update the version, delivery details, and change record.
7. Submit the complete revised argument or report with its attachments. Changed passages alone are insufficient.

Keep the original files intact. Apply the same limits on access between pairs to working copies.
The verifier must have the complete new version and the permitted fixed references necessary for review.

#### Report to the controller

Give your pair, target, progress, draft location, and submission version if available.
Distinguish a draft, a request for authorization, a request sent for review, and confirmed receipt.
Identify any necessary change of method, source request, coordination with another pair, or authorization.
If an obstacle prevents progress, identify the step and propose the next action.

Keep proofs, proof ideas, computations, and useful failed attempts in the files. Your claims still require admission.

#### Check a proof or use a premise

For a standalone or targeted check, cite the exact location of each specified step in the fixed proof.
Use the original definitions, hypotheses, and conventions to interpret the argument.
Identify the premises of each specified step. Explain whether the conclusion follows.
If the rules differ, distinguish what the proof establishes from what the current task permits.

An earlier decision or another proof of the claim cannot justify the specified step.
Exclude support that depends directly or indirectly on that step.
Distinguish the original argument from any repair that you propose.
Include these findings in the fixed report for your verifier. New deductions require `DERIVED` admission.

For existing premises, use permitted, available graph facts with applicable support.
Record basic logic and project conventions without a separate fact for each arithmetic step.
Model memory, route plans, and unaccepted drafts cannot supply established premises.

A worker can prove a local claim inside its argument. Other tasks need its admission before use.
A summary cannot supply the proof.
To establish `T` from `L ⇒ T`, supply admitted, available support for `L` that meets the task restrictions.

For support under review in section 6, apply the restriction throughout the actual dependency chain.
Within the affected scope, do not use that support alone to establish a premise for a new result.
You can use independent valid support. Record the exact version and the argument that uses it.
Alternatively, state the disputed claim as an explicit hypothesis. Submit the conditional conclusion for review.

Identify the conclusion, proof, or method that each restriction covers.
Check whether the restriction includes indirect dependencies. Check whether it permits an independent proof.
If a restriction covers a proof, method, or indirect dependency, identify the exact support version you use.
If one proof is forbidden, use another admitted proof only if it meets the restrictions.
If the conclusion itself is forbidden, no proof of it permits its use within that scope.

### Verifier procedure

Give a decision only on the fixed submission from your assigned worker.
For a paper report, examine the report and its evidence within the assigned scope.

1. For the first review, read the fixed submission and its exact dependencies. For revisions, use the comparison procedure below.
2. Examine the claim against the target and all hypotheses.
3. Examine fact availability, versions, and applicability under the fixed rules and task exceptions.
4. Examine each necessary deduction for gaps and circular support.
5. Examine quantifiers, constant dependencies, uniformity, and applicable boundary cases.
6. If the argument uses computation, examine computational coverage and precision.
7. For a counterexample, examine the original hypotheses and the failure of the original conclusion.
8. Examine `PROOF_IDEA.md` against section 12.
9. Write `reviews/vNN/REVIEW.md` for that exact submission.

For a proof check, review the fixed report from your worker against the permitted evidence.
State the scope of the check, the reasons for your decision, and any doubts that remain.
Record the decision on the report separately from any gap in the specified proof and the status of the check.
If the worker uses alternative support, check its version and the argument that uses it.
Apply section 6 to direct and indirect dependencies.

For restrictions on proofs, methods, or indirect dependencies, examine the selected support version and the dependency chain in scope.
For indirect dependencies in scope, check the selected support's fixed proof and its source when necessary.
If the fact graph has no record of a dependency, do not assume that the dependency is absent.
If you cannot verify a relevant dependency, do not treat this support as meeting the task restriction.

If the worker claims a permitted independent proof, examine the deductions that establish its independence.
Send a new deduction from review to the worker for formal submission.

The review records the verifier, pair, submission version, paths, scope, decision, and reasons.
Use the review decisions `ACCEPT`, `REWORK`, or `INCOMPLETE`.
These are review decisions, not mathematical results or paper completion states.
List exact accepted claims, conditions, dependencies, target coverage, rejected steps, locations, reasons, and remaining obligations.

With a full basis and a clear scope, accept an independent local result.
A request for repairs to the whole proof does not cancel that local acceptance.
Record mathematical admission, proof-idea checks, and required paper checks separately.
Keep explicit mathematical admission and established result status when a required explanation or originality check is incomplete.
If a required check is incomplete, the affected delivery remains incomplete.

Use necessary recalculation or diagnostic counterexamples for review.
Do not silently complete the worker's proof.

#### Review a revised submission

1. Compare the file lists and contents of both complete fixed submissions. You can use tools for this comparison.
   Include attachments, macros in use, references, the claim list, and separate branch files.
2. Check additions, deletions, and changes against the worker's account. Use the actual differences to determine the scope.
3. Read the necessary context, dependencies, affected arguments, and earlier reviews. Apply all valid corrections.
   If you cannot identify changes or their effects reliably, extend the review.
   If necessary, read the complete submissions and their evidence again.
4. Check each change and all steps it affects. State whether the worker corrected each defect.
   Identify new defects, their locations, and causes.
5. Reuse a check only if the work is unchanged and no change elsewhere affects it.
   Cite the version and exact passage in your pair's review that contains the original check. Specify the scope and reason for reuse.
   If the evidence changed or the check is missing, uncertain, or obsolete, repeat the check.
6. Give a decision on the complete current submission in the new `REVIEW.md`. Include the findings required above.
   For a complete paper, sections 7 and 10 apply to the entire manuscript and claim list.

For example, a revised bound can depend on dimension. Check an unchanged conclusion again if it requires a uniform bound.
Keep earlier local admissions within their original scope.

#### Report the decision

Notify the assigned worker. Report the pair, version, `REVIEW.md` location, and decision to the controller.
Identify accepted claims, target coverage, extra hypotheses, and restrictions, even for `REWORK` or `INCOMPLETE`.
Explain the main defects, causes, and necessary repairs. For doubts about existing results, specify the affected support, steps, and scope.

Report mathematical admission, the proof idea, and applicable paper checks separately.
For a proof check, distinguish the decision on the report, gaps in the original proof, and completion of the check.
Keep detailed deductions, dependencies, and repair instructions in the review.

The controller can schedule repairs within scope from this message.
For local admissions, the controller reads each full admission entry. Do not infer local decisions from the overall decision.

Complete the review of the last permitted submission before applying the limit.
At the limit, stop further submissions. Research pairs use their round policy. Paper pairs use section 10.
Keep accepted local results and the remaining obligations.

For correction of a completed review, keep the previous report. Add a clear correction.

### Count formal submissions

The same rules apply to research rounds and paper tasks within their respective limits.
Count one submission when the assigned verifier receives the fixed version and the request for a formal decision.
Count it once for all claims and defects, whatever the decision.
A file location, an authorization request, or an undelivered request uses no submission.

For a shared limit, the controller authorizes one pair and version at a time under section 2.
The controller checks the pair, version, receipt time, and evidence location in the formal records.
If receipt remains uncertain, check with the assigned verifier before allocation.
After confirmation, record the event and update the count.
The controller can authorize the next delivery within the remaining limits and reserves before the review ends.

When the review ends, the controller records the event with a reference to the decision.
For local admissions or doubts, use section 6.

If the pair cannot exchange messages directly, the controller relays the task, fixed version location, and necessary action.
Keep the explicit request for a formal decision. Forwarding a request alone does not establish receipt.
Refer method changes, external source requests, work between pairs, and stop conditions to the controller.
Pairs cannot change verifiers, increase budgets, or publish shared facts.

Copies, draft exchanges, edits, checks, source searches, formatting, and compilation alone do not increase counts.
The same receipt rule applies to reports.
After any change to submitted content, use a new version. Count the next formal delivery on receipt.
This includes arguments, references, explanations, language, and layout.
Continued review of the same version and compilation of unchanged fixed sources do not increase counts.

Keep all earlier submissions and reviews unchanged.
Do not reset counts through renaming, new sessions, or replacement agents.

List the current version's discovered defects in one review.
After acceptance, stop unless further changes are necessary. Do not use the budget without a purpose.

## 6. Publish and read the project fact graph — controller

Only the controller publishes the shared project graph.
Research rounds and paper tasks use the same root `fact_graph/` directory.
Use graph identifiers unique across the project, not round-based graph numbers.
Keep submission, fact, support, and graph versions distinct.

| Record | Required contents |
| --- | --- |
| `HEAD.yaml` | Current `graph_id` and `graph_path` to its manifest. |
| `facts/F0042/r1.json` | Stable identifier, revision, logical type, full statement, definitions, quantifiers, hypotheses, notation, parameter ranges, and scope. |
| `supports/S0017/r1.json` | Identifier, revision, exact target fact, admission channel and decision, exact dependencies, evidence paths, responsible role, and source task. |
| `graphs/G0008.json` | Graph identifier, publication time, parent graph, and reason. Complete cumulative fact and support references, their availability, and reasons. |
| `index.jsonl` | One search record per line. Source graph, fact identifier and revision, name, topic, key conditions, availability, and paths. |

Keep definition and dependency references exact, such as `F0042@r1`.
Each support has its own dependencies. Do not merge alternatives into one set of joint prerequisites.
Keep original evidence in its source task. Cite fixed source or submission and review versions.
A changeable draft or latest manuscript cannot serve as fixed evidence.

For a fact or proof from contributed material, keep its origin in the fixed source record or formal submission.
Include the item identifier, version, original author, and basis for its permitted uses.
The evidence references in the graph support record must lead back to that source.

When you use a theorem, cite its fact version.
If you use a particular proof, construction, or method, also cite its support version or fixed proof version.
This also applies when you claim that proof, construction, or method as a contribution.

A new proof of an existing fact needs new support admitted through `DERIVED`.
Other valid support for the fact does not establish that proof.
Task restrictions govern use of evidence. Preserve the fact's admission and its historical support records.

### Check a specific doubt about a proof

In a research round or paper task, record the support, step, or premise in question.
Give the evidence location. Identify the conclusions that the doubt can affect.
For example, a step needs a uniform bound, but the cited lemma gives only a pointwise bound.
A request for a check or failure to reproduce a result does not establish a defect.

Send a possible gap or a conflict between accepted sources under the same conditions for formal examination.
Ask the researcher to check the original text and corrections.
Assign any new mathematical argument to a fixed pair within the task scope and budget.
As controller, use the formal records. Do not make a mathematical decision.

If the doubt can change a conclusion, identify the support under review in the graph manifest.
Give the affected scope and the reason. Apply the restriction along actual direct and indirect dependencies.
Until the check resolves the doubt, do not use this support alone for any of these purposes within that scope.

- Establish a premise for a new result.
- Report that the evidence settles the target.
- End a sequence early on the basis of that result.
- Complete delivery of a paper.

For example, the only support for `A` is under review.
The verifier can admit `A ⇒ B` through `DERIVED` if the argument establishes that implication.
To establish `B`, supply available, permitted support for `A` or an independent proof of `B`.
Circular dependencies cannot establish a proof. Joint induction needs an admitted complete argument.

| Finding | Action |
| --- | --- |
| The check shows that the suspected defect is absent | Cite the decision. Remove only the restriction for this doubt. |
| The check confirms a defect or conflict | Stop use of the affected support. Follow reverse dependencies to check all affected results. Keep the original decision and historical graphs. |
| Independent valid support establishes the exact claim | Use that support if the task permits it. Complete any requested check of the specified proof. |
| A result loses all applicable valid support | Stop use of the result. A defective proof alone does not refute the claim. |

Each time availability changes, publish a new manifest with the reasons.
If the check uses its full allowance, record each open doubt and the next check in `final/FRONTIER.md` or `PAPER.md`.
While the doubt remains open, keep the restriction in the current graph for subsequent tasks.
Keep the graph read-only for problem selection, progress summaries, and route reviews.

### Compare admitted results before publication

Apply this procedure to each result or batch from any research round or paper task.
Comparison and publication can start while other work continues.

1. Fix each exact statement and its admission evidence.
   For `LITERATURE`, check the researcher's fixed source and complete admission entry under section 3.
   For `DERIVED`, check the worker's fixed submission and the assigned verifier's decision.
   Verify the accepted scope, support, dependencies, and necessary evidence.
   In a redo, complete this step before you read excluded results for comparison.
2. Read the manifest that `fact_graph/HEAD.yaml` identifies at publication. Use `index.jsonl` to find candidate matches.
   If the index is missing or old, rebuild it or read the manifest directly.
3. Compare the full statements, definitions, hypotheses, quantifiers, ranges, and conclusions. Compare entries within the batch as well.
4. Check the fixed proof or source, actual dependencies, and review records before you reuse support.
   A similar name, wording, or method can suggest a candidate. It cannot establish a match.

The controller can check identity, versions, and the admitted scope.
If equivalence, implication, proof relationships, or support applicability need a new argument, assign it to a fixed pair under `DERIVED`.
Use the remaining pair slots and submissions of the round or paper task that needs the comparison.

If the budget is insufficient or the relationship remains open, retain the precise admitted statements and evidence.
Record the open relationship. Keep the records separate until evidence permits a merge or reuse of support.
Do not increase the task budget automatically.

| Finding | Publication decision |
| --- | --- |
| Same statement and same usable fixed evidence | Reuse the fact and support versions. Keep the task's own source or submission and review records. |
| Same statement with different admitted support | Keep the fact version. Add support with its evidence and actual dependencies. A change of wording or submission number alone does not establish a new proof. |
| Correction to the same proof | Create a support revision for the corrected evidence or dependencies. |
| Correction to the same statement | Create a fact revision. Keep the old version. Each support must name the exact version it establishes. |
| Distinct statements with uses of their own | Register them separately. For example, a stronger result and a weaker result can both have entries. |
| Admitted statement absent from the current graph | Create one fact for all matching records in the batch. Register each distinct admitted support once with its source and dependencies. |

Record each task's own result and fixed evidence separately from its mapping to reused or new graph records.
A proof cites only evidence it actually used. A later match cannot supply an earlier premise.

On a repeated publication request, check the existing mapping. Register each fixed version once.
If all entries reuse existing records and no state changes, keep the current graph. Record the reproduction in the task.
In the publication or handoff record, identify the comparison graph and final output graph, even when they match.

### Publish changes and assign admitted results

1. Before publication, check whether the current graph has changed since the comparison.
   If it has changed, check the affected entries against the new manifest.
2. Save new or revised fact and support records.
3. Use the current graph at publication as the parent of the new manifest. Keep all other facts, supports, and dependencies.
4. Record availability states and reasons. Check all references and versions.
5. After all required records exist, update `HEAD.yaml`.
6. Generate the search index for that graph again.
7. Record the publication event in its source task.

After admission, comparison, and publication, another pair can use the result during the same task.
Specify the exact fact version and its permitted support or fixed evidence in the task record.
In a redo, give independent pairs only usable premises from the selected historical inputs.
You can also give them this round's results if independent work established them from permitted inputs through mathematical admission.
For example, a second pair can use the first pair's admitted proof of a lemma.
Exclude earlier proofs outside that pair's scope, even if both proofs share a fact identifier.

Record actual dependencies for findings from a comparison or a check of old text.
Use such findings to match records, update support states, and publish changes.
Keep findings that rely on excluded material out of independent work. Preserve the evidence each pair actually used.
A worker can still prove and use a local lemma within one complete submission.

`CURRENT.yaml.current_fact_head` points to the root `HEAD.yaml`.
Do not keep another current graph identifier in `CURRENT.yaml`.
`ROUND.yaml` and `PAPER.md` refer to fixed input and output graph versions.
For the first graph, save the records and manifest before setting the entry point.
An interruption record refers to the last complete published graph.

Keep published fact, support, and manifest files unchanged.
Changes to hypotheses or definitions also require a fact revision.

For availability changes or withdrawals, create a graph manifest with reasons.
Support for a new fact revision must name that revision as its target.
An applicability decision can refer to an old fixed proof without copying it.
Do not transfer proofs or replace dependencies automatically.

A manifest can contain several revisions of the same fact.
Include all exact dependency records and their states.
Retain withdrawn or invalid records with their identifiers, states, and reasons.

The full manifest and referenced records form the full graph without repeated copies of mathematical text.
Historical reconstruction uses the states in that graph.
New use of a historical fact also requires examination of its current availability.
Draft edits and rejected candidate claims do not require a graph publication.
You can publish several admission records together.

### Read only necessary records

Use the index for discovery, not as mathematical evidence.
If it is absent or old, generate it again or read the fixed manifest directly.
Queries can select identifiers, topics, availability, source tasks, or graph versions.
Keep one graph version per query. Return exact dependency, reverse-dependency, and history references.

1. Search the catalog for candidate facts.
2. Read selected full statements and admission bases.
3. Read necessary dependencies, support, and source evidence.

Do not replace definitions, hypotheses, quantifiers, or ranges with summaries.
For ordinary research, read records necessary for the current task.
For papers, check all catalog entries in scope in batches under section 10.
If an entry gives insufficient information, read the full record before you decide whether to use it.

Each batch must state its scope, remaining records, and continuation position.
Truncated results and leading search matches cannot establish a complete inventory.
Scripts can traverse all references without returning all text to the model.
No specific query tool or installation path is required.

### Migrate and export

Retain old snapshots and handoffs as fixed evidence.
Separate mathematical statements, support, and graph states before examining version conflicts.
Support or availability changes alone are not conflicts in a fact statement.

Preserve identifiers, revisions, dependencies, states, and sources. Map each old graph to a new manifest.
Store identical versions once. Record conflicting mathematical content explicitly.

Resolve identity conflicts that affect historical reads before changing the entry point.
Do not invent missing admissions or dependencies.
Examine current completeness and historical reconstruction before switching to the project graph.

An independent package includes its manifest, dependency records, and necessary local evidence.
For a full graph, include every fact and support record in the graph manifest.
A handoff reference alone cannot replace those records.

Keep project-relative paths and exact external source versions and access limits.
State whether the package covers a paper subgraph, one full graph, or the full history.
Full history includes all published graph versions and their referenced records.
The index is optional and can be generated again.
Exports do not create another editable source of authority.

#### Export the subgraph for a paper

Use the fixed output graph in `PAPER.md` as the source for the read-only paper subgraph.
Publish results admitted during the paper task before you assemble the subgraph.
Start at the targets in the reviewed claim list. Follow only the support and dependencies selected on each branch under section 10.

For each selected record, keep its ID, revision, source, availability in that graph, and evidence location.
Cite fixed statements, proofs, source details, and review decisions at their original locations in the permitted records.
Keep the actual premises of each branch and the conditions for each use.

Store each shared record once. Keep each branch's reference to it.
The `fact_subgraph/` directory can use paths such as `facts/F0042/r1.json`, `supports/S0017/r1.json`, and `evidence/`.

For an independent package, include the subgraph manifest, necessary fixed sources, and reviewed claim list.
If selected branches have separate files, include them. Include original fact and support records and necessary local evidence.
For a partial delivery, keep the permitted entries, their fixed sources, and all necessary dependencies.
Use section 10 for restrictions on access or use.
For external evidence, you can cite a fixed version that the recipient has permission to read.

Identify the source graph, for example `G0008`. Its full manifest also lists results outside the paper.
If you have permission to disclose the full source manifest, you may include or cite it.
If permission covers only selected entries, supply an extract with its scope, graph identifier, and recorded states.
Keep the original manifest in the project. Only the selected branches determine which records enter the package.

State the base directory for each relative path. Replace author-specific paths, changeable drafts, and `HEAD` with fixed references.
For contributed material, follow the terms for credit and use in section 14.
Disclose identifiers, contents, and gap details only as permitted for this recipient.
Use the fixed graph to reconstruct this delivery. For new use or delivery to another recipient, check current availability and permissions.

### Events

In each round or paper task, record important events in `audit/EVENTS.jsonl`.
Include formal deliveries, completed reviews, and graph publications.
Each event contains its identifier, time, responsible role, action, object identifiers, evidence paths, and necessary explanation.
Refer to the original review. Do not copy a second decision into the event record.

Do not save every edit, tool log, or conversation step.

### Optional checkpoint for a research round

First check whether a successor can identify the next action from the formal records.

| Information | Source |
| --- | --- |
| Target, rules, exceptions, pairs, and limits | `ROUND.yaml`, its fixed references, and each `TASK.md` |
| Deliveries, counts, and pending reviews | Fixed submissions, receipt records, `audit/EVENTS.jsonl`, and formal reviews |
| Admissions and results that still need publication | Fixed admission records, verifier decisions, graph manifests, and publication events |

Do not create `CHECKPOINT.yaml` at round start.
Use it only for missing recovery details, such as an open request, an unfinished computation, or the next draft step.
Give the pair, location, and next action as applicable.
Update only entries that change or that you resolve. Routine events require no checkpoint update.

Before a planned interruption, add any necessary recovery details absent from formal records.
For an immediate stop, follow section 9 without delay.
A handoff can be complete without a checkpoint.

## 7. Computations, papers, and unresolved issues

For a computation used as evidence, keep fixed code, inputs, and outputs in `code/PAIR_ID/runs/RUN_ID/`.
In `RUN.yaml`, record the run, pair, submission, purpose, command, environment, dependency versions, input method, output paths, and limitations.
When applicable, record random seeds.
Keep exploratory observations separate from proof claims.

The worker supplies the mathematical justification for exhaustive search, exact arithmetic, or rigorous numerical bounds.
The verifier reviews that justification.
Successful execution or PDF compilation alone cannot establish a mathematical claim.

For a requested paper, use `src/main.tex`, `references.bib`, and `CLAIMS.yaml`.
Map paper labels to exact fact versions and proof locations in `CLAIMS.yaml`.
For new proof or method claims, also identify the actual support or fixed proof version.
Keep open claims clearly identified as open.

### Review the complete manuscript

For delivery as a completed paper, assign the complete manuscript to a fixed worker and verifier.
This applies to papers from one round and papers from several rounds.
The controller can arrange existing text and compile the paper. Give new mathematical arguments to a pair for admission.
For integration across rounds, use the complete procedure in section 10.
Use the default `amsart` form and mathematical language rules in that section for papers.

1. Have the responsible worker submit the exact, fixed, complete manuscript to its verifier.
2. Have that verifier check the definitions, notation, hypotheses, cross-references, links between arguments, and contribution claims throughout the manuscript.
   Complete the other checks that apply to this paper. Record the decision for this exact manuscript.
3. After acceptance, build the final PDF from the reviewed fixed sources. Check that the PDF matches those sources.

When a `PAPER` task requires a complete paper, the main worker submits `src/CLAIMS.yaml` with all TeX sources.
Keep them in the same fixed submission.
For repairs, use section 5 to copy the previous fixed sources, claim list, and necessary attachments into a working draft.
Include all source files, the bibliography, and the macros, notation, and conventions that affect meaning.

For each part, record the hypotheses, selected facts and support, and the basis for the mapping.
You can cite fixed records for these details.
If they omit the application, explain it in the claim list or cite the exact steps in the fixed proof.
For branches in other files, include a fixed copy or version reference for their mathematical content.

In this review, the main verifier checks each mapping against the manuscript and the admitted evidence.
Check which conclusion, proof, or construction the evidence covers. Cite the fixed claim list in the review decision.
The complete manuscript requires review even when the user selects only some targets for export.

If an admitted result still needs a graph identifier, cite its fixed admission evidence in the submission.
After publication, the controller checks the assigned identifier against that same evidence.
For delivery, the controller uses the sources and claim list from the same approved submission.
If the delivery needs copies, copy those files directly.
Keep export choices separate from the reviewed mappings under section 10.

Within a research round, use a suitable existing pair or an available pair slot.
Charge the manuscript and formal repairs to that pair's remaining submissions in its own task.
An existing `PAPER` task uses its own pairs and budget. Keep round and paper budgets separate.
If the budget is insufficient or a required review remains open, record incomplete paper delivery. Keep admitted mathematical results.

A research round can retain a partial manuscript or PDF. Record the completed work, actual review scope, and outstanding checks.
Record paper delivery separately from the mathematical result. A partial manuscript alone does not start a `PAPER` task.

For a published PDF, save `out/paper.pdf` and `BUILD.yaml`.
Record the build time, fixed source location, graph version, command, and necessary tools.
Keep separate source records for separate published versions.

### Record unresolved issues

Record issues with stable identifiers in `FRONTIER.md` and references in `RESULT.yaml`.

| Issue type | Required record and action |
| --- | --- |
| `MISSING_SPECIFICATION` | Missing target information, its effect, searched sources, reason the researcher cannot supply it, affected tasks, and the necessary user input. |
| `LITERATURE_CONFLICT` | Exact conflicting claims and source locations, hypotheses, quantifiers, notation, versions, affected dependencies, checks completed, and questions open. |

If definitions or versions can differ, tell the researcher to examine the source context and corrections.
If accepted sources conflict with the same conditions, stop use of the disputed support and affected dependencies.
Keep unaffected facts available.
If a new mathematical judgment is necessary, assign it to a pair in budget.
If an accepted literature counterexample directly refutes the target, record `DISPROVED` instead of an unresolved conflict.

Keep issue types separate from mathematical results. Record inconsistent hypotheses.
A proof gap alone does not show a missing specification.
Stop only the affected work. Keep unresolved target information explicit.

## 8. Complete a round — controller

### Determine the mathematical result from admission records

In `final/RESULT.yaml`, `result_status` applies only to the round's fixed target within its `result_scope`.
For an ordinary round, assess cumulative progress for the exact target version by default.
List this round's new results separately. Count a project deduction as a new statement only after admission and comparison under section 6.
For claims of originality in a paper, use section 11.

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

For a standalone proof check, specify the scope of the check in `result_scope`.
Set `result_status` from the round's fixed claim and the evidence permitted in this round.
The verifier records these findings separately in `REVIEW.md`. Report each finding separately in the handoff.

- Whether the verifier accepted the report.
- Whether the specified proof has a gap.
- Whether the pair completed the check.

In `final/START_HERE.md`, also give the current evidence for the claim and the effect on the main project target.
For example, the verifier can accept a report that identifies a gap. `ACCEPT` applies to the report.
The gap alone does not establish `DISPROVED`.
If a permitted independent proof establishes the target, `result_status` can be `PROVED`.

For a redo, apply the same four criteria within the scope of independent work.
Use only permitted historical evidence and evidence independently admitted from permitted inputs in this round.
In `RESULT.yaml`, record the following information.

- In `result_scope`, identify the original round, actual historical inputs, and applicable restrictions.
- In `basis_fact_ids` and the evidence locations, identify the facts and exact support or fixed evidence used within this scope.
- In `scope_note` and the handoff, distinguish the independent result from findings of targeted checks or comparisons.
  Give the current status of the original decision separately.
- In `new_results_this_round`, use the publication decisions from section 6. Record a reproduction separately and a new proof as new support.

For example, a redo can end as `UNRESOLVED` even if the original round ended as `PROVED`.
Failure to reproduce the result leaves the original decision in force unless formal examination changes its basis.
Report findings from checks of excluded evidence with their actual scope and dependencies. They cannot establish independent reproduction.

For a selected problem or a problem in a sequence, use its main target as the original claim.
Before a round ends, check the fixed version of that claim and its hypotheses.
Use only admitted evidence that remains available and meets the restrictions. Check each additional requirement separately.

A subtarget can be `PROVED` or `DISPROVED`.
This settles the original claim only if admitted evidence shows how the result proves or refutes that claim.
If other evidence settles the original claim, keep the result for any subtarget that remains open.
In `final/START_HERE.md`, record the round result, the original claim's result, and the status of each additional requirement separately.

If the connection needs a new deduction, check all applicable budgets and reserves under section 2.
Assign it to a fixed pair only if those limits and reserves permit the work.
Record any open step in `final/FRONTIER.md`.

### Prepare the handoff

For a standalone proof check, complete the round when the pair finishes the check.
A proof of the claim alone does not complete that check.
For other rounds, complete the round when you settle the target or finish the assigned tasks.
Before you end work on that problem, check for outstanding requirements.
Also complete any round at the agreed boundary or when the budget cannot cover any remaining task.

Before you close a problem at its limit, identify the goals and additional requirements that remain open.
Record completed and outstanding work in the handoff.

Pair or formal submission budget exhaustion is not an interruption.
If an external platform usage limit interrupts execution, use section 9.
Unresolved specifications or conflicts can also end the affected work with a clear explanation.
For completion without interruption, use only necessary pair slots and actual outputs. A paper or PDF is optional.

1. Record the actual reason for completion.
2. Collect formal outcomes and unfinished tasks.
3. Check any remaining admitted results against the project graph under section 6.
4. Publish any changes from that comparison.
5. Check the target version and output graph against `ROUND.yaml`. Use the complete current graph, even after a redo.
6. Prepare the three handoff files below.
7. Check the results, scope, versions, decisions, counts, open work, and evidence paths against the original records.
8. Check both fixed references and their records from the project root as specified below.
9. Publish the actual ending declaration in `final/RESULT.yaml`. Include the outcome of the completeness check.
10. Update `CURRENT.yaml.latest_handoff` only after normal completion with a matching round number, no active pause, and a complete handoff.
11. Create or keep the round's `human.md` beside `final/` under section 1.
12. Keep the actual paper and computation outputs with their source records.
13. Before cleanup, move necessary evidence from `temp/` to stable locations.
14. Delete only temporary material that is safe to remove.

| Handoff file | Contents |
| --- | --- |
| `START_HERE.md` | Target, exact result from `RESULT.yaml`, key facts, this round's changes, route outcomes, limits, next actions, and reading paths. |
| `RESULT.yaml` | Ending declaration, fixed problem and graph references, result evidence, scope, remaining obligations, issues, and handoff completeness. |
| `FRONTIER.md` | Open proof obligations, route outcomes, accepted partial results and conditions, failed steps, source requests, issues, and candidate targets. |

Use the following fields for known information in `RESULT.yaml`.

- `record_type: ROUND_END`, `round_id`, `recorded_at`, `target_id`, `target_revision`, and `problem_ref`.
- `result_status`, `result_scope`, `basis_fact_ids`, and evidence locations.
- `new_results_this_round`, `scope_note`, and `remaining_obligations`.
- `source_graph_id`, `source_graph_ref`, `issues`, `handoff_complete`, and `missing_files`.
- Pause and recovery fields from section 9 when applicable.

Use a clear literature correspondence or verifier decision as the result basis.
Keep changes in `START_HERE.md` and evidence paths in the existing records.

#### Check the files and references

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
For independent packages, include the necessary records and evidence under section 6.

Check the round status under section 9 first. Apply these checks to normal endings only.

| Ending record | Check |
| --- | --- |
| Either `problem_ref` or `source_graph_ref` occurs | Require both values, the three handoff files, and both sets of fixed records. |
| Neither field occurs in an earlier five-file handoff | Check the same three files and the copies of `PROBLEM.md` and `FACTS.ref.yaml` in that handoff. Check the target version and the graph ID, manifest, and records there. |
| Unclear format, missing item, broken reference, or conflict | Identify the defect. Do not mark the handoff complete, count the round, or start the next round on this basis. |

Keep earlier handoffs intact. Never combine files from different handoff versions.
Correct omissions under the same round number. Count each eligible round once.
If you resume an older round, keep its fixed inputs. Use both references in its new handoff.

The handoff must support a new round without previous execution records or the full conversation history.
Keep unresolved ideas as candidate targets. Only admitted facts can serve as existing premises.

After a redo, the next ordinary round follows the target and frontier in the latest handoff by default.
Use the full current graph and ordinary rules for project requirements, models, budgets, and result scope.
If the user selects an earlier target, read only that target and its necessary frontier from the earlier records.
Use the current graph unless the user explicitly limits the inputs.

At ordinary startup, `problem_ref` permits access only to the specified problem file outside `final/`.
Skip adjacent versions and earlier execution records.
For the new format, use `source_graph_ref` to check the handoff graph. Select the input graph under section 2.
These checks grant no additional research access.

Read other evidence from earlier rounds outside `final/` only for specific source checks or proof checks under section 4.
For problem selection inputs, apply the access limits in section 2.
Before future use of a historical fact, examine its current availability through `CURRENT.yaml`.

Keep failed proofs, rejected submissions, reviews, graph versions, and drafts necessary for recovery.
Preserve code necessary for review or computation.
Do not delete user papers as temporary material.
Start another round only if the user's instruction or an existing agreement permits it.

### Continue the sequence or give the final report

Complete the required reviews before the handoff.
If the checks still apply under section 1, you do not have to read all proofs again.

The handoff includes publication under section 6 and a normal `ROUND_END` in `final/RESULT.yaml`.
Use section 9 to check the round number and the latest applicable record.
Verify `handoff_complete` against the files and references for that format.
List any gaps or conflicts. Resolve them before you start the next round.

Count each round in scope once after normal completion and a complete handoff.
Update `latest_handoff` in `CURRENT.yaml` before the next round.
If the user requested only a proof check, stop after its handoff.

Stop the sequence at its applicable round limit or agreed stopping point.
For the current main target, apply the `PROVED` and `DISPROVED` criteria above. Use only permitted evidence.
Check each additional requirement separately, including a requested proof check.
For a single problem, stop after the handoff if the evidence meets all requirements.

A normally completed independent redo fulfills a request for one attempt, even if its result is `UNRESOLVED`.
If the user requires an independent proof or specifies a proof method, check the admitted proof itself.
Mark that requirement complete only if the proof meets the stated restrictions.

### Select the next problem or task

After each handoff, check the remaining allowances and the agreed conditions for each change of problem.
Check how many later problems still need rounds. Apply the plan in section 2.
If only the reserved rounds remain, change problems under the agreed conditions.

| Condition | Action |
| --- | --- |
| The evidence settles the current main target and meets all additional requirements | Proceed to the next authorized problem, if any. |
| The current problem reaches its limit with a mathematical goal or an additional requirement still open | Record completed and outstanding work in the handoff. Change problems only if the agreement permits it. |
| Further work would use a necessary reserve | After the required reviews and handoff, change problems as agreed. |
| The user requires a result or method for A before B | If the prerequisite remains open, do not start B. If work must stop, report the reason and identify B as unstarted. |

For example, A has a proof, but the user requested a constructive proof.
If A reaches its limit without that proof, record both the evidence and the outstanding request.
If the agreement requires an attempt at each problem, proceed to B within the remaining limits.
If the user requires the constructive proof before B, stop before B.

Before the first round for the next problem, check the current graph again.
Use only admitted evidence that remains available and meets the restrictions.
If that evidence meets all requirements, give the basis and report zero rounds for that problem.
Do not create an empty round. Apply the same check to the next authorized problem.
If the connection needs a new deduction, assign it to a pair within the authorized budget.

A round can end normally with no new facts, an obstacle on one route, or no budget left.
For a problem with work still authorized, select a specific next task from the latest handoff and the current graph.

Before you open another round, check that the latest agreement permits it and that a round remains.
Check the round, problem, and sequence budgets and the reserves under section 2.
If the task fits, start the round without a new request.
If you continue the same route, specify the open step or the new condition to check.

If a cumulative limit prevents the task, check for other authorized work within the remaining allowances and reserves.
If such a task exists, continue with it. Otherwise, end the sequence.

### Report the results of the sequence

During normal execution, give one report in the conversation at the end of the sequence.
Give the latest applicable round limit or stopping point and the number of completed rounds.
For each main target, give the version, completed round count, mathematical result, and status of each additional requirement.

Identify unfinished work. Distinguish an unstarted problem from one that existing evidence settled without a round.
Do not record `UNRESOLVED` for an unstarted problem.
Give the reason for stopping. For each cumulative limit, report usage against the limit and any work it blocked.

Use `new_results_this_round` in each round's `final/RESULT.yaml` and the corresponding `final/FRONTIER.md`.
Give one line per completed round in execution order.
Give the round's target and its result. State the new result and its conditions, or identify the specific obstacle.
Identify any result that the round reproduced.
If a resumed round is outside the count, list it separately from the actual number of new rounds.

If the user asks to save the report, use the file rules in section 15.

## 9. Pause and recover — controller

This section applies only to research rounds. Paper integration has no execution-recovery procedure.
For a progress request about an interrupted round, use section 15.
For a request to resume research, first complete the entry check in section 1.

`PAUSE` is the only `run_status` value. Omit `run_status` during ordinary work and completion without interruption.
Keep established mathematical results when a pause occurs.

### Identify the current round and its status

Use `CURRENT.yaml.current_round` to locate the current round.
If `latest_handoff` points to an earlier round, that handoff gives no decision for the current round.
Check the round identifier in the latest applicable record in `final/RESULT.yaml`.

- If `run_status: PAUSE` applies, the round remains paused, even if the record includes `PROVED`.
  Do not count the round as complete. Both recovery conditions below still apply.
- If the round identifier matches and no pause applies, `record_type: ROUND_END` establishes normal completion.
  A missing `result_status` alone is no reason to add a pause.
  Check handoff completeness separately under section 8 before you count the round.
  If only `latest_handoff` is out of date, correct it from the verified ending record.
- Use `result_status`, `result_scope`, and the fixed admission evidence to report the mathematical result under section 8.

### Immediate stop

Use these steps for an immediate stop request or a subagent model configuration error.
Also use them if a request to use contributed material stops an active round under section 1.

1. Stop new work in the entire round.
2. Send stop requests to active subagents.
3. Save the available minimum pause information in `final/RESULT.yaml`.

Record the round, `run_status: PAUSE`, trigger, actual record time, and handoff completeness.
Include known results, their evidence, the last reliable graph, pending work, exact versions, used submissions, missing files, and next action.
If a value is unknown, do not include its field. Record the missing information.
Do not wait for a checkpoint, unfinished work, a full handoff, a PDF, or cleanup.

For a subagent model configuration error, set `pause_reason: SUBAGENT_MODEL_CONFIG_ERROR`. Include the error in the pause record.
If Codex rejects a launch, the request itself uses no pair slot or formal submission.
After reporting the error, wait for the user to request continuation of this round before resuming it.

### Add an earlier pause entry

If the user reports an earlier interruption, add `PAUSE` to the identified round directly.
Use `pause_basis: USER_REPORTED_INTERRUPTION`.
If the user reports a usage limit, record `pause_reason: USAGE_LIMIT`.
Do not make a search necessary for this entry.
The user's interruption report permits a pause entry when previous files are inaccessible.

At new-round startup, limit the search to the user's ending messages and the accessible handoff records for the round.
Only if there is no structured ending declaration, check the context of the result and pause keywords.
For this check, the message must identify the round. It must announce one of the four mathematical results or a pause.
Ignore templates, rule definitions, hypothetical statements, local lemma decisions, other rounds, and intermediate progress.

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
For recovery details beyond an event, use `audit/recovery/RECOVERY_NNN.md`. Record evidence, unknowns, changes, and next actions.

After you add `PAUSE` with `pause_basis: ENDING_KEYWORD_NOT_FOUND`, apply this confirmation rule.
If the current prompt does not request that round's continuation, ask whether to resume it or start a new round.
This confirmation also applies when the current prompt requests a new round.
After you ask, wait for the user's choice before execution recovery or new-round startup.

### Resume the interrupted round

Recover execution records only when both conditions hold.

- The latest applicable pause record or the user's report identifies the previous round as interrupted.
- The current task is to continue that same round.

After any necessary confirmation, use section 2 for a requested new round with new pairs and budgets.
If the intended round is unclear, ask the user before you read execution records.
During recovery, read only the interrupted round's execution records, with the exception below for a sequence.
For an interrupted proof check, resume the check round with its own pairs and remaining budget.
For a sequence, also check the agreement, handoffs, and cumulative usage as specified below.
Apply the fixed rules and any explicit changes under section 1 before resuming the work.

Use the round's saved `subagent_models` for new launches. Keep each single-launch exception within its recorded scope.
If a configuration error prevented the first valid settings record, read the corrected settings under `AGENTS.md`.
For an older round without a settings record, use its recorded model instructions or the Codex defaults.

Change a saved setting only at the user's explicit request. If the user selects a corrected file, read it again.
Record the old and new values and the first affected launch.
After a configuration error, check the settings before work resumes. If the error persists, keep the round paused.

1. Find the last complete target and graph versions in the formal records.
2. Recover literature admissions and completed verifier decisions from those records.
3. Check unfinished pairs, fixed submissions, delivery history, review progress, and counts.
4. If a `CHECKPOINT.yaml` exists, use it only to locate additional work in progress.
5. Separate admitted facts, pending drafts, and incomplete files.
6. Use section 6 for admitted results that still need publication.
7. Record the basis for recovery in `audit/` before research continues.
8. Continue in the existing round and pair directories.

A missing checkpoint says nothing about pending reviews, budget use, or round completion.
If a fixed submission exists but receipt is uncertain, check formal delivery before you allocate the disputed allowance.

Keep the original round identifier, pair identities, fixed roles, used pair slots, and submission counts.
Continued review of `v03` is review of `v03`.
A formal repair after that review uses `v04`.

If a new handoff replaces an earlier handoff, keep the earlier one in `audit/handoffs/HNNN/`.
When a replacement occurs, create that history directory.
Keep previous pause records and all referenced problem and graph versions.
After archival, resolve both fixed paths from the project root.
Check that `input_handoff_ref` still identifies the exact handoff in use.
Do not add a new run-status value for recovery or completion without interruption.

Do not reset unknown counts, invent missing decisions, or accept drafts during recovery.
New mathematical judgments return to the responsible role.
Recovery alone does not make another independent reviewer or new proofs of literature results necessary.

### Resume a sequence of rounds

If the active round pauses, stop the sequence. Record its `PAUSE` under the rules above.
This includes a user stop request, a platform usage limit that interrupts work, or a subagent model configuration error.
Count the paused round only after it ends normally and its handoff is complete.

Report the number of completed rounds, the interrupted round, and the cause.
If only the user can supply missing information or a decision that blocks further research, state what you need.
Wait for the user's answer in that case.

On recovery, use `ROUND.yaml` to find the original agreement. Read that entry and all later changes.
Apply the latest instruction in effect for each item, including the stopping point.
Check the handoffs for that request. Use the formal records in section 2 to recover cumulative usage and remaining allowances.

Use the fixed target versions and the order in the agreement, including changes in effect.
Check the limits for each problem and the sequence. Reconstruct actual use separately from the plan for later checks.
If delivery was uncertain, verify it under section 2 before you allocate any remaining allowance.
Between problems, apply the agreed conditions in section 8 to identify the next problem. Count each eligible round only once.

| Where work stopped | Action |
| --- | --- |
| During a round | Check both recovery conditions above. Resume the same round with its pairs and remaining budget. After the handoff, apply the stopping conditions in section 8. |
| Between rounds | Check the completed handoff against its ending record. If `latest_handoff` still needs an update, use the formal records to complete it. Start another round only if the next task meets the conditions in section 8. |
| After the final handoff, with only the report due | Use the completed handoffs and the agreement in effect to give the final report. |

If the user asks to finish only the current round, record that stopping point under section 2 before you resume.
Stop after that round's handoff. If work stops again before the handoff, use the recorded stopping point on recovery.

## 10. Integrate a paper — controller and fixed pairs

Use this section to select a paper topic from existing results. For new research problems, use section 16.
For a paper inventory, topic selection, or manuscript, start with the entry check in section 1.
If the user requests only an inventory or paper topics, deliver the requested results and stop.
The main submission, complete manuscript review, and subgraph delivery apply when the task requires a complete paper.
Examine all results in scope before selecting a coherent paper topic and its contents.

The original problem can remain open. Substantial partial results can support a separate paper.
Do not put every result in the paper. Record the disposition of omitted results.

Create `out_papers/PAPER001/` at the project root, beside `rounds/` and `additional_papers/`.
Use a new paper task identifier, pairs, and budget. Do not increase the round number.
Do not change `CURRENT.yaml.current_round` or the research `latest_handoff`.
Before the first subagent starts, apply the model settings in `AGENTS.md`.
For a new integration that cites notes from an earlier task, use the requested notes under section 1.

Fix the input graph and scope. Unless the user limits the scope, include all results available at task start.
Use the current project rules for each new paper task, including a new request after an interruption.

| Stage | What to read and record |
| --- | --- |
| Inventory | Check every catalog entry in scope. Read its ID, version, name, topic, main conditions, admission status, and restrictions. Check coverage and omissions against round handoffs and paper records. |
| Topic selection | Read the complete candidate statements, definitions, and hypotheses. Check connections, scope, and main obstacles. Record the reasons for inclusion and exclusion in `INVENTORY.md`. |
| Mathematical integration | Read each selected statement, fixed proof or original source, actual support, and necessary dependencies. Check the conditions and permission for each use. |

Use section 6 to track each batch. Identify restricted results and proofs.
If a catalog entry does not establish the value, conditions, or restrictions, read the full record immediately.
Do not exclude a result on its title, search rank, or a partial list alone.

If selected evidence comes from contributed material, follow its source references even if the user did not name `human/`.
Read the specific register entry and fixed manuscript as necessary to confirm the author and current permission for public use.
Record the item version, mathematical basis, author, and permitted public use in `INVENTORY.md`.

Select unpublished proofs within the recorded permission. Follow the recorded requirements for credit.
Apply the restrictions in section 14 to each support.
If a restriction takes effect during the paper task, revise the affected selection and keep its earlier source records.

Read graph records, round handoffs, papers, and cited proofs as evidence, not as execution recovery.
Do not add a previous research pause because paper integration starts.
Unaccepted results can enter the inventory, but cannot serve as accepted premises.
Get admission for omitted mathematical results before use as established facts.

| Record | Contents |
| --- | --- |
| `PAPER.md` | User request, scope, topic, fixed input and output graphs. Original target version and mathematical result. Record `project_rules_ref`, `subagent_models`, task exceptions, delivery progress, budget summary, and open items. |
| `INVENTORY.md` | Result identifiers, sources, admission states, topic groups, inclusion decisions, and reasons. Contribution claims and references to originality decisions. |
| `pairs/` | Tasks, drafts, fixed submissions with `PROOF_IDEA.md`, and fixed reviews. |
| `src/` | `main.tex`, `references.bib`, and the reviewed `CLAIMS.yaml`. The claim list maps each target to its source location, proof branches, and exact evidence. |
| `fact_subgraph/MANIFEST.yaml` | Entry point for the read-only subgraph. Cite fixed sources, the reviewed `src/CLAIMS.yaml`, and permitted source graph records. Identify selected targets and branches, evidence locations, coverage, access limits, and gaps. |
| `out/` | `paper.pdf` and `BUILD.yaml`, with fixed sources, graph version, command, build time, and tools. |

Use at most 8 pairs in total for a paper task. For a complete paper, use 6 pairs by default.
Schedule pairs according to their work dependencies. They can run at different times.
Each limit in the table includes the first formal submission.

| Work | Pairs | Submissions per pair |
| --- | --- | --- |
| Result inventory and topic selection | 1 | 3 |
| Mathematical integration of separate result groups | 2 | 4 |
| Originality check | 1 | 5 |
| Main manuscript | 1 | 6 |
| Presentation and delivery report | 1 | 3 |

Additional pairs must have independent work, normally mathematical integration or a missing argument.
Use the submission limit for that work type. Keep one pair responsible for originality.
Do not transfer failed work to a new pair to reset its count.
Summarize counts in `PAPER.md` from formal records, not from an independent ledger.

The inventory pair identifies connections and proposes topics and result choices.
Mathematical pairs supply accepted arguments between results.
The originality pair works within this paper task, with the same task identifier, directory, and budget.
The researcher supplies literature. No separate user request for originality work is necessary.

The presentation worker submits a report and proposed changes to its own verifier.
The report must include checks of mathematical language, proof ideas, citations, and consistency between source files and the PDF.

The main worker incorporates accepted results and reviewed presentation changes into its manuscript.
The main verifier decides on that worker's exact complete manuscript.
The presentation decision does not replace the main manuscript decision.
The controller can arrange records and compile sources. It cannot supply mathematical connections or manuscript decisions.

| Pair | Records for the controller |
| --- | --- |
| Inventory and topic selection | Read the full inventory. Check coverage, topics, and reasons for selection or exclusion. |
| Mathematical integration | For the selected results, read the admission evidence, mathematical connections, gaps, and limits. |
| Originality | Read each full decision and check its version under section 11. |
| Main manuscript | Read the full decision and all delivery restrictions. Check the fixed manuscript, claim list, and package under sections 7 and 10. |
| Presentation and delivery | Read the proposals, review scope, evidence, and obstacles that affect revisions or delivery. |

Use candidate statements and method outlines for simultaneous initial originality work.
Do not share any part of unaccepted proof text with another pair.
The only exception permits access to specified earlier text for a proof check under section 4.
Final method-originality checks must refer to exact proofs that passed mathematical review.
The presentation pair reads admitted mathematics and its evidence. Send new deductions to their own pair first.

1. Complete the result inventory and coverage record.
2. Organize results by topic, dependencies, and scope.
3. Select a topic supported by existing results.
4. List the proposed contributions.
5. Run mathematical integration and initial originality checks together.
6. Select results using the topic and check outcomes.
7. Record omitted results and their disposition.
8. Incorporate admitted mathematical work.
9. Complete language changes, references, and preliminary compilation.
10. Submit the fixed complete manuscript and its claim list to the main verifier under section 7.
11. Build the delivery PDF from the approved sources under section 7.
12. Check the file versions, references, and agreement between the PDF and source files.
13. Check the subgraph from the recipient's delivery directory or archive.
14. Deliver the reviewed paper, its supporting records, and its subgraph.
    In `PAPER.md`, cite the subgraph manifest and the corresponding complete manuscript review.

Start originality work after topic and contribution selection, not after the whole manuscript is complete.
Use the outcomes to revise content and contribution claims.
Keep the paper independent of research logs.
Examine conflicting definitions, missing conditions, circular arguments, and contribution claims in the whole manuscript.
Acceptance of individual results does not establish acceptance of the whole manuscript.

After changes to reviewed content, request a new formal decision within the remaining budget.
Compilation of unchanged fixed sources does not use another submission.

A change to a part's mapping, hypothesis scope, selected support, or coverage by a cited theorem requires review.
This rule also applies when the TeX stays the same.
The main worker submits the revised claim list with the complete fixed manuscript to its assigned verifier.
The verifier checks the affected branches and their actual dependencies. Count the formal submission under section 5.

The controller can repair a path, supply an omitted file, or add an identifier for the same fixed evidence.
For these repairs, check the reference again without a new submission.

Complete the task from one user request, with internal repairs as necessary.
Do not end at a topic proposal or draft when the request is for a paper.
Do not create a paper `PAUSE`, continuation entry point, or execution-recovery procedure.
If a core argument needs extended research, change the topic or selected results.

On a subagent model configuration error, stop the entire paper task. Send stop requests to its active subagents.
Record incomplete delivery and the cause in `PAPER.md`. Report the error as specified in `AGENTS.md`.

Near a submission limit, reduce the scope to a coherent paper with sufficient evidence.
Review changed content within the remaining budget. Scope reduction does not remove review requirements.

Review the last permitted submission. If it fails, stop further submissions from that pair.
Other pairs can continue work that does not depend on the failed item.
If you omit a nonessential failed result, the changed manuscript still needs review within budget.

If a core defect or required check remains open, record delivery as incomplete with the specific reason.
Retain admitted mathematics, existing files, used counts, and review outcomes.
Do not increase submission limits automatically.

After an external interruption, record incompleteness when possible. Do not resume the paper task.
For a new user request to start integration again, create a new task, pairs, and budget.
Previous files can serve as input material, not restored execution state.

Use section 6 to compare and publish admitted results during the paper task.
Identify the paper task as the source of its new or revised support. Preserve the source of any support you reuse.
No research round is necessary for these results.

Keep the original target's mathematical result separate from paper delivery completion.
Use section 7 for complete manuscript review. When the task ends normally, create or preserve its `human.md` under section 1.

### Map the claims in the final manuscript

Use the final TeX to identify the targets for `src/CLAIMS.yaml`. The default scope is the whole manuscript.
For a partial export, state the scope and significant exclusions at the start of the list.
Include dependencies from other sections when the selected proof uses them.

List theorems, propositions, lemmas, and corollaries in manuscript order.
Include an unnumbered assertion if it states an independent claim, supplies a key proof step, or constitutes a contribution.
Keep open claims marked as open.

Give each target or part a unique reference within this manuscript version.
Use a TeX label and part number, or an identifier with a fixed paragraph or equation location.
Keep the exact statement or a reference to its fixed text.

Identify its objects, parameters, quantifiers, definitions, and hypotheses. Give the scope of each convention and each local hypothesis.
Preserve what the conclusion requires, including existence, uniqueness, naturality, or a specified construction.
Shared definitions, conventions, and long proofs can each have one fixed location.
If a symbol changes meaning, cite the definition at that use.

For example, R050 uses a finite strongly connected directed graph $K$.
Its directed girth $h$ is finite and satisfies $h\ge 2$.
Set $r=\lvert V(K)\rvert-h$. Part (i) assumes $h>2r$.
For every shortest directed cycle $C$, at least $h-r$ vertices of $C$ lie on every directed cycle of $K$.

Part (ii) assumes that the feedback vertex number satisfies $\tau(K)\ge 2$. Its conclusion is $\lvert V(K)\rvert\ge\lceil 3h/2\rceil$.
If its proof assumes $h>2r$ for a contradiction, record where the proof introduces and discharges that assumption.
The hypotheses of part (ii) are the common hypotheses and $\tau(K)\ge 2$.

Link each target to its proof branches. Distinguish manuscript targets from facts used only as premises.
Several targets can use one fact. One target can use several facts.
You can use the target and dependency references for reverse lookups.

Explain how a specialization, combined parts, a corollary, or an equivalent statement follows from the cited facts.
Cite the applicable parts, parameter substitutions, or deductions.
If the statements differ, keep both exact texts.
If a target has no matching fact, keep its location, statement, available evidence, and open questions.
For example, an objectwise isomorphism and a claim of naturality need separate coverage if the evidence establishes only the isomorphism.

### Follow the support on each proof branch

Start each supported branch at its exact fact and support versions.
Follow the premises of that support recursively. Locate its target, its fixed proof or source, and the premises it actually uses.
Keep alternative proofs on separate branches. Include their dependencies only where the selected proofs use them.
If the paper claims two proofs or a particular construction as contributions, track the evidence for each contribution.

If the paper cites a fact without specifying its proof, keep the exact fact version.
For that use, you can select valid, permitted support for the export. Mark it `selected_by: export`.
Use `selected_by: paper` only when the fixed manuscript, proof, or review identifies that support.
An export choice cannot replace support that the paper specifies.

An alternative proof can establish the statement.
If the specified method or construction lacks confirmed support, record that obligation as open.

| Premise or step | What to keep on this branch |
| --- | --- |
| Project fact | Exact fact revision and the selected valid support. Continue along that support's dependencies. |
| Theorem from the literature | Source version, theorem number or equivalent location, conclusion used, and conditions. For a citation-only use, you may stop tracing the original proof at the cited theorem's statement. Follow the paper's proof of its conditions, parameter substitutions, and deductions from that theorem. |
| Definition, convention, or explicit hypothesis | Exact content or a fixed location, mathematical role, and scope. |
| Local deduction | A location in the fixed proof. Use a separate node when a step needs separate review, citation, tracing, or use in several targets. Keep routine calculations in the proof. |
| Missing evidence or unchecked applicability | Conclusion needed, location of use, and missing evidence. Link the gap to each affected target, branch, or use. |

If a result claimed as new is already in the literature, check the original statement, hypotheses, and parts it covers.
Correct the attribution and contribution claim in the manuscript.
For a theorem that the branch only cites, put `use_role: citation_only` on that entry in `uses`.
If a part directly restates the theorem, mark the branch `root`, for example `{fact: F0060@r1, support: S0060@r1, use_role: citation_only}`.
The support must identify the fixed source. The main pair checks the marked use and its coverage with the claim list.

The marker applies only at that use. Trace any new proof or claimed construction on its own branch.
If the source proves only a weaker result, mark only the use of that result.
Keep the stronger claim and the paper's additional steps in scope.
A citation is complete when the cited statement and the paper's application both have evidence.

If the manuscript shortens an admitted proof, cite the short passage and the fixed detailed proof as needed.
If the manuscript uses a different argument, identify the change and each step that still needs evidence.
Use `LITERATURE` under section 3 for faithful source extracts. Send new deductions to a fixed pair for `DERIVED` admission under section 5.

For an empty internal dependency list, state whether the check found no internal dependencies or the dependencies still need examination.
The first case can include an external theorem or a direct proof in the text.
Check for cycles. For joint induction, cite the complete admitted argument. For circular references alone, record the gap and its affected targets.

### Read a part from the subgraph

Use target, part, and branch IDs in `fact_subgraph/MANIFEST.yaml` to select entries from the reviewed `src/CLAIMS.yaml`.
Read the text locations, definitions, assumptions, mappings, and proof branches from the claim list.
For separate branch files, follow the fixed references in the claim list.
You do not need to copy these details into the manifest.
Link each addition for this delivery to the affected target, branch, and use.

In both YAML files, you can write short lists and simple mappings on one line.
Use separate lines for long statements, complex conditions, and nested mappings.
Keep full IDs, versions, scopes, and use markers. Leave fixed files intact.

In these extracts, paths start at the root of the fixed delivery package.
Each `statement` in `src/CLAIMS.yaml` gives the source path, TeX label, and part. Read the statement and conditions there.
Each `root` identifies the target fact and support. The entries in `uses` identify the premises.
In `b2`, `u1` identifies a use of the lemma without a specified proof.

```yaml
targets:
  - {id: comparison.i, statement: [src/results.tex, 'thm:comparison', i], branches: [b1]}
  - {id: comparison.ii, statement: [src/results.tex, 'thm:comparison', ii], branches: [b2]}
branches:
  b1:
    root: {fact: F0011@r1, support: S0011@r1}
    uses:
      - {fact: F0042@r1, support: S0017@r1, selected_by: paper}
      - {fact: F0060@r1, support: S0060@r1, selected_by: paper, use_role: citation_only}
  b2:
    root: {fact: F0012@r1, support: S0012@r1}
    uses:
      - {id: u1, fact: F0042@r1}
```

This extract from `fact_subgraph/MANIFEST.yaml` gives the support for `u1` and its access limit.
The recipient can see both support IDs for the shared lemma.

```yaml
claim_list: src/CLAIMS.yaml
selected: {comparison.i: [b1], comparison.ii: [b2]}
export_supports:
  - {branch: b2, use: u1, support: S0018@r1, selected_by: export, gap: g1}
gaps:
  g1: {kind: evidence_access, detail: 'The paper may use the proof. The recipient cannot read its text.'}
```

For `comparison.ii`, follow `b2` and `u1` to the export selection `S0018@r1` and its access gap `g1`.
For `comparison.i`, follow `b1` to the manuscript selection `S0017@r1`. Both branches use one copy of `F0042@r1`.
On `b1`, the citation marker identifies the external theorem `F0060@r1`.
Read `S0060@r1` for the source, theorem location, and conditions. Read `S0011@r1` for the steps that establish those conditions here.

### Check the subgraph before delivery

Build `fact_subgraph/MANIFEST.yaml` from the reviewed sources and claim list. Use the fixed output graph in `PAPER.md` under section 6.
Keep the correspondence between the sources, claim list, evidence, and review decision for each delivery.
Use a fixed revision or snapshot. Add a content digest if necessary to check identity.

The main pair decides mathematical meaning and proof coverage. The controller checks the package against that decision.
If the package includes an export tool, check that it reads the delivered format and resolves references between files.

| Check | What the controller must confirm |
| --- | --- |
| Versions | The manifest and `out/BUILD.yaml` identify the fixed sources used to build the final PDF. From the delivery location, open these sources, the reviewed list, and the permitted graph manifest or extract. Open each reference marked readable. |
| Coverage | Each target in scope has a manuscript location and its branches or known gaps. A program must be able to export any one target by its identifier. Include its exact statement, conventions, selected support, dependencies, and gaps. Trace each internal fact back to at least one target. |
| Meaning | The package preserves the reviewed definitions, quantifiers, hypothesis scopes, and conclusions for each part. Each change of mathematical form refers to the reviewed mapping and its justification. |
| Evidence | Trace each selected support to its branch, dependencies, and fixed evidence or permitted access notice. For each use, locate the applicable part, substitutions, condition checks, and deductions. Check each citation marker against the cited theorem and its application. Check the coverage of each specified proof or construction. |
| Results | In the manifest, list targets with complete project evidence. Identify targets that use external results and those with gaps. These categories can overlap. For a gap affecting the main theorem, identify the part and dependency path. |

If a readable file is missing or a path is wrong, supply the same fixed evidence or repair its path.
Open the reference again from the delivery location before you report the evidence as accessible.

If the paper may use a reviewed proof, check whether the recipient may read it.
If access is restricted, mark that gap on the affected branch.
You may deliver the other complete branches within the applicable permissions.
If the paper cannot use the proof or a restricted premise publicly, revise the manuscript or use independent, permitted support.
Submit the affected mathematical content to the main pair again.

If the evidence covers only part of a claim that the manuscript calls proved, record the missing argument.
You can deliver branches with their actual coverage. For a complete paper, supply the proof, narrow the claim, or mark it open.
The main pair reviews the change within its remaining budget. Without the required decision, record incomplete paper delivery in `PAPER.md`.

Record the paper delivery status in `PAPER.md` with the decision on the complete manuscript.
The manifest reports coverage and gaps for this recipient. The downstream Lean project records its own verification results.
It manages declaration names, mathlib matches, modules, work assignments, auxiliary lemmas, and build repairs.

### Paper form and language

Use `amsart` as the default document class.
Include title, authors, abstract, introduction, background, contributions, definitions, notation, main results, proofs, and references.
Add examples, discussion, and appendices when they serve the paper.
Use standard section, equation, theorem, proof, and citation commands with the class defaults.

Use an available template or generate equivalent sources. No fixed template installation path is required.
Do not invent author details, a target journal, or acceptance information.
Journal-specific formatting is outside this procedure.

For papers, preserve full mathematical meaning and standard field terminology first.
Use clear words, stable terms, and short sentence structures.
For results from other fields, explain how their notation and terms correspond to those in the paper.
Do not force paper language into the ASD-STE100 dictionary or sentence limits.
Preserve quantifier order, parameter ranges, constant dependencies, regularity, topology, and uniformity.
Keep existence, uniqueness, necessity, and sufficiency distinct.

If a language change affects mathematics, review the affected statements and arguments again.
Pure language or layout changes do not require repeated checks of unaffected proofs.
Formal delivery after content changes still follows the submission-count rules.

## 11. Originality checks within paper integration

For problem selection, use the search methods below to check possible overlap under section 16.
A paper still needs the originality checks in this section.

Examine claimed contributions, not the history of every standard proof step.
Keep correctness, originality, and significance separate.
Independent derivation in this project does not establish global originality.
Use full checks for main results, improvements, and new methods.
Use focused checks for new lemmas or examples with claimed independent value.

For standard tools, examine attribution and applicability.
Claims such as "first", "earliest", or "only known method" need a separate priority check.
Mathematical uniqueness uses ordinary proof and admission, not a literature priority check.

For main contributions, include the following source types in the search.

- Mathematical indexes, such as zbMATH Open or accessible MathSciNet.
- Preprints and updates, such as arXiv, author pages, revisions, and corrections.
- Targeted web searches and directly relevant citation paths, including books and notes.

Search alternative terms, equivalent statements, more general covering results, and existing proof methods.
Include earlier and recent work. Follow only leads that can change the contribution decision.
Do not continue citation searches without a stopping condition.

Not every platform is required. Use other sources when access fails and record the effect of access limits.
If a critical source cannot be examined, keep only the affected originality claim open.

Read original key sources and compare exact statements and proof locations.
Search snippets and text-similarity checks cannot replace mathematical comparison.

An objection must identify a source, a possible equivalence or derivation, or a specific consequential search gap.
A concrete lead can trigger a focused check before a full overlap proof exists.
To confirm overlap, give exact source locations and mathematical coverage evidence.

The originality worker supplies necessary new arguments. Its fixed verifier reviews them.
The verifier can suggest a lead, but cannot admit its own unreviewed deduction.
New equivalence results or reductions need `DERIVED` admission before use.

An implication `A ⇒ B` establishes a mathematical relation, not the absence of all contribution.
Examine what the new argument, method, or connection adds.
Simple renaming or routine substitution normally gives a restatement or corollary.
For a known result with a different proof, examine the claimed proof or method contribution.
Examine actual changes to hypotheses, ranges, bounds, and conclusions.
Failure to prove overlap does not itself prove originality.

Complete the following checks for each contribution.

1. State the exact claim and proposed originality type.
2. Cover applicable source types and principal statement variants.
3. Read and compare key sources that could cover the result.
4. Resolve concrete overlap doubts and record the basis.

Resolution can confirm overlap and change the contribution claim.
After the initial search, search again for specific gaps.
When these checks are complete and no new leads remain, stop general searches.
Time, search counts, and exhausted budgets cannot replace completion of the checks.

| Finding | Action |
| --- | --- |
| Earlier work covers the result | Cite it and revise the contribution claim. |
| All checks are complete. No source examined covers the claimed contribution. All concrete doubts have an answer. | Permit a normal originality claim for the examined contribution. |
| A consequential doubt remains | Identify the missing evidence. Keep that originality claim open. |

A search with no match alone does not establish originality.
After complete checks, unknown literature in the abstract must not prevent a decision or cause endless searches.
Do not require proof that no existing theory can imply the result.
You can describe an examined contribution as a new theorem, proof, or method within the accepted scope.
Do not require "new only in this project" or "to our knowledge" before every contribution.
Use a qualifier when the particular priority claim needs it.

Record contribution and proof versions, search dates, scope, queries, source locations, comparisons, access limits, doubts, and decisions.
Keep these records in the same paper task's pair submissions and reviews.
Let `INVENTORY.md` refer to those decisions without creating another decision record.
The controller reads each complete contribution decision and checks the version it covers.
For overlap or specific doubts, check the search records and original texts.

For a new specific source or a material contribution change, reopen only the affected check.
Pure grammar and layout changes do not reopen originality checks.
If earlier work is later found, correct attribution and retain any separately supported new contribution.
Unresolved originality does not cancel mathematical admission, but can prevent completion of a paper's required core contribution.

## 12. Proof ideas for human readers

Each research or paper pair must include `PROOF_IDEA.md` with every formal submission.
The worker writes the explanation. Its fixed verifier examines it.
Use the same `submissions/vNN/` directory as the submitted argument or report.
Keep the file fixed with that version. For changes sent for another decision, use a new version and count.

For repairs, check the explanation against the new argument. If it still applies, copy it into the new submission.
If the method, clues, conditions, gaps, or version references change, update the affected passages.

Usually use 1 to 3 paragraphs, with a simple example or special case if useful.
Explain which concrete clues suggest this route and why the method fits the problem.
Describe the obstacle the method is meant to overcome.
Explain the least obvious construction or transformation.

Identify documented sources of ideas and what the proof retains or changes.
If a source cannot be confirmed, say so.

You can reconstruct an explanation for teaching. Do not present it as the actual discovery history.
Statements about attempts or sources of inspiration need records.
Do not invent sudden insights or failed attempts.
Distinguish earlier clues from explanations made after a proof was found.

If no natural prior motivation is known, explain why the construction works.
An intuitive reason is not a prerequisite for exploration.

For an unfinished route, state its purpose, progress, and remaining obstacle.
For inventory or comparison work, explain the method without inventing a proof.
Keep intuition, analogy, and proved steps distinct.
Refer to proof locations without copying the full proof. This explanation is not a separate admission basis.

In `REVIEW.md`, examine the problem clues, agreement with the proof, necessary conditions, open gaps, and source evidence.
Examine the distinction between explanation, documented discovery, and later reconstruction.
Record this check separately from the mathematical decision.
Request repairs for missing, unclear, or false explanations.

Keep explicit mathematical admission when only this explanation needs repair.
Required explanation work still controls delivery completion and uses the task's remaining submission budget.
If the budget is exhausted, retain the admitted result and record the unfinished explanation without adding submissions automatically.
Readability cannot replace a full proof.
The verifier need not establish that humans would choose this route or that every other route fails.

## 13. Review possible research routes — controller and researchers

If the user asks to review the project, research rounds, or the overall research approach, start a separate route review.
If the user wants other ways to prove or disprove the original claim, also use this procedure.
Use the entry check and the current project rules in section 1.
Propose routes only. Leave proofs, counterexample verification, and mathematical admission to formal research.
A route review uses no research round number, pair slot, or formal submission.

For a new research problem, use section 16. It uses the independent draft procedure below with different starting material.

### Set up the review — controller

Use the next review number in the project, even if two reviews follow the same round.
Write the review files in their own directory, such as `route_reviews/REVIEW001/`.
You can read `CURRENT.yaml`, earlier route records, `final/` handoffs, and the project fact graph to organize the review.
Treat all these inputs as read-only.

Start the summary in a file with the review identifier as its name, such as `REVIEW001.md`.
Record the review date, original claim and version, applicable restrictions, and the version of any fact graph you use.
Before the first researcher starts, read and validate the project root `SUBAGENT_MODELS.json` if present.
Use the field priorities and launch rules in `AGENTS.md` for the `researcher` role.

In the summary, identify each participant record as received, unfinished, or missing. State whether the summary is complete.
If work stops or a participant cannot finish, keep the available material. Record what is missing and why, where known.
Complete the summary only after you receive the finished records from all participants.

### Assign the researchers — controller

Assign two researchers by default. Use at most three.
Start the first two in fresh contexts with `fork_turns: "none"`. Neither researcher inherits your conversation.
Give both the same starting material. Specify what they may read for the first draft.

- Include the original claim and its version, the definitions, and the user's requirements for independent work.
  Include the applicable project restrictions and exceptions.
- Include the necessary admitted facts with their versions.
- Exclude earlier routes, assessments of those routes, and other participants' views from the material you supply.
  This includes routes and assessments in a preceding progress summary.
  Share the user's concerns about earlier routes only during comparison.

Each researcher uses only this material to propose routes and save an independent draft in its own record.
Wait until both save their drafts before sharing the designated historical material and participant records for comparison.
Share the user's selected contributed routes and notes from earlier tasks only during comparison.
Use section 1 to record the notes you use.
In the review summary, record the item, version, and comparison. If the review only discussed the route, say so.

If you identify a separate search question or another approach, you can assign a third researcher.
The third researcher can start with the others or after the first drafts.
This researcher can search the literature, propose routes, or do both.
A search can cover recent papers, results under other terms, or known counterexamples.

For an independent opinion, use the same fresh context setting, starting material, and reading limits.
That researcher must also save its own draft before it sees comparison material.
For a proposal about a known obstacle, give the researcher the specific obstacle.

### Write your record — researcher

Write your own file in `researchers/`, as shown in section 1. Create the third record only if the third researcher participates.
Start with your assignment and the material you received. Identify the claim and restrictions for independent work.
For work on a known obstacle, state the question the controller gave you.

- Give each proposed route a title that identifies its method. State what you hope to prove or where to look for a counterexample.
- Describe the construction, reduction, or special case you would try. Give a concrete mathematical observation or source that suggests it.
- State the necessary conditions. Give versions for admitted facts and identify steps that still need proof.
  Name the main obstacle and the first check that could show whether the route is worth further work.
- For a literature search, state the question. Give the authors, title, and a specific location such as a theorem number, page, or link.
  Explain which result or method could apply and how its conditions compare with the claim's conditions.
  A researcher assigned only a search can report just these findings after the opening.

Keep new source results as literature leads and new deductions as proposals for verification.
If you find no useful new lead, record the directions you examined and the obstacle you found.
Keep your independent draft intact. After comparison, append only the necessary items by route to your record.

| Finding | What to add |
| --- | --- |
| No change | Do not repeat the original assessment. If new evidence helps with the check, cite the entry and summarize the evidence. |
| Overlap | Give the earlier round and route number, the overlap, and any material difference. |
| Changed assessment or disagreement | Identify the affected assessment, new evidence, consequences, and open doubts. |
| New route | Describe the complete route as specified above. Cite common material already on file. |

Do not copy another researcher's report. Identify any new deductions that still need verification.

### Complete the summary — controller

Before you combine proposals, read each participant's complete record, including the independent draft, additional searches, and comparison notes.
If you already read an unchanged draft under section 1, read only the additions.

Write a summary that readers can use without the individual records. Keep the completion note and list the rounds compared.
Briefly describe earlier methods and their main obstacles.
Compare proposals with the relevant rounds' `ROUTES.md`, `final/FRONTIER.md`, and admitted facts.
Use the core method and key obstacle to identify overlap.

During comparison, treat the user's concerns about earlier routes as questions to check.
Use fixed records from the specified rounds to answer them.
For example, the user may ask whether earlier work focused too much on specific examples.
Report what those examples established, which general proof obligations they settled, and which gaps remain.

Give each candidate route a stable number within the summary and a short title. For each route, include the following information.

- State what the route could prove or disprove. Give the proposed method and the reason to try it.
- Identify the related earlier route and the key difference. You can combine proposals with the same method and obstacle.
  Link to the relevant section in each contributor's record.
- Give the relevant fact versions or source locations in the summary. Distinguish admitted facts, literature leads, and unverified proposals.
- Identify the open step and the first useful check. If researchers disagree, give the reasons for each view.
  When available, describe a check that could distinguish those views.

If a comparison needs a new deduction or an unadmitted claim, leave the judgment open for verification.
This includes any claim of equivalence, implication, or impossibility that still needs admission.
Do not prove or decide a new claim to combine routes or settle a disagreement.
If all proposals repeat earlier routes, report the overlap and the remaining obstacle.

After delivery, append corrections to the summary. Give the date, reason, and affected route numbers for each correction.
Preserve the original text and route numbers. For use in a new round, follow section 2.
When the review ends normally, create or preserve its `human.md` under section 1.

## 14. Update the register of contributed material — controller

Start a separate material update when the user asks you to organize new or revised material in `human/`.
The user can also request an update to add a missing attempt or to close or reopen an item.

Use the entry checks in section 1. Do the work without subagents. Give each update its own identifier, such as `U001`.
A material update uses no research round number, pair slot, or formal submission.
Use the fact graph, `CURRENT.yaml`, and existing task directories as read-only sources.

### Register each source version

1. For the first update, examine the manuscripts the user specifies.
   For later updates, compare the material with the previous update. Identify additions, revisions, and explicit withdrawals within scope.
2. Assign a stable identifier such as `H007` to each idea or result that a task can cite separately.
   Keep the identifier across revisions, such as `H007@r2`.
3. Cite a traceable fixed original if one exists. Otherwise, save a copy under `human/versions/` for that version.
4. For each item, find the records that cite it.
   For a repeat check, use the last task and position examined, as recorded in that item's use history.
   Check later entries in that task first. Then check entries in later tasks.
   Read only route, review, paper, or problem selection records that cite the item.
   Read their fixed evidence when necessary to verify an outcome.
5. Create `human/STATUS.md` on the first update. Give each item a section under its identifier.
   Update only entries that have changed.
6. Record the update identifier, date, tasks examined, and registration status of each version.
   Report changes and outstanding checks to the user.

Mark each version complete only when its fixed manuscript and its register entry are both complete.
If the update stops, completed versions remain available. An incomplete revision cannot become the default version.
Keep earlier versions, past attempts, reasons for closure, and use records already entered by research rounds.
On a repeated update, record each version and each attempt only once.

### Contents of an item entry

- **Proposal and source.** Summarize the problem, method, conditions, and main gap.
  Give the version, registration status, original path, and fixed source location, including the page or section.
  Name the original author and, if different, the contributor.
- **Use history.** Give the last task and location examined. Distinguish no recorded attempt, discussion only, and an actual attempt.
  For an attempt, record the method and outcome or obstacle. Cite the task record.
  Cite the fixed fact or review version for an existing decision. Verify the entries from research rounds.
- **Future work.** Mark the item open, open under a stated retry condition, or closed.
  Give the reason for a priority retry. For closure, record the user's instruction, its scope, and any reason the user gave.
- **Permitted use.** Record permission for project research and for public papers separately.
  State the credit and citation requirements. Give the basis for the permissions and requirements.
  If permission for public use of unpublished material is unknown, use it only within the project.

Route reviews, paper tasks, and problem selection record use in their own task records.
Add that use to the register during a material update.

### Apply changes and restrictions

If an item has a retry condition, make sure it holds before another attempt.
Finding a way to meet that condition can be a new research target.

Close or reopen an item only on the user's explicit instruction in a material update.
For a request to retry a closed item, report the scope and reason for closure.
An attempt within that scope requires explicit reopening, even if the user names another version.
Register a substantially different variant outside that scope separately. State the difference.
For a project-wide restriction that also covers independently proposed methods, use `PROJECT_RULES.md`.

An active task keeps its selected version when the author revises the manuscript. A change to permitted use can affect that task.
For a withdrawal, closure, or change of permission, record the user's scope and when the change takes effect.
Apply it to all tasks in that scope, including active tasks.
For a withdrawal, identify the items or versions, uses, and affected tasks.
Record the withdrawal under future work or permitted use, as the user intended.

Apply each restriction to the stated result, proof, method, and indirect dependencies within its scope.
Assess each independent support against its own source and restrictions.
Record the obstacle a failed attempt encountered. A claim that the entire route is impossible needs mathematical evidence.
For an admitted counterexample or impossibility proof, give the exact claim and conditions it rules out.
If the user asks for a proof under the same conditions, cite the counterexample or impossibility proof.

### Separate the proposal from its mathematical evidence

Registration records what the author proposed. The controller can report existing decisions. Leave new proofs and counterexample checks to formal research.
Use an idea as a possible route. An explicit user assumption supports only a conditional conclusion.

For an eligible literature source, the researcher admits a faithful extract through `LITERATURE`.
For an original proof or counterexample that needs verification, the worker prepares a fixed submission.
The assigned verifier examines it under `DERIVED`. Record who wrote the original and who verified the work.

Use admitted results under the fact graph rules. Permission for public use still applies.
A change in use or closure leaves mathematical decisions intact. Send doubts about correctness through the existing review and graph procedures.

## 15. Summarize research progress — controller

Give a progress summary only for requests about results, progress, obstacles, or the next check on an existing route.
If the user asks to check an earlier forecast, use the forecast procedure below.
Reply in the conversation without subagents.

Follow section 1 for the release check, project rules, and material permissions.
For this reply, use the applicable project preferences as specified in section 1.
Use research records as read-only sources. A summary uses no round number, pair slot, or formal submission.
Do not start or resume a round, record a pause, or publish results for a progress summary.

If the user asks only about proposed or selected problems, answer from the selection records in section 16.
For progress, identify the main target from the fixed records for the requested period.
An edit to the selection list does not change earlier mathematical results.

### Select the target and the evidence

Use the claim and version the user names. Otherwise, select the target from the scope of the question.
State the scope, target version, last round covered, and fixed graph version at the start of the reply.

| Scope | Target and evidence |
| --- | --- |
| Project progress now | Use the main project target and version most recently specified by the user. Check the fixed problem text and recorded user requirements. Use the original conjecture if it is still the main target. |
| Project progress at the end of `R008` | Use the main target at that cutoff. Assess cumulative results from the fixed handoff and its graph under section 8. Follow `source_graph_ref` in `RESULT.yaml` or the earlier handoff's `FACTS.ref.yaml`. |
| Work of `R008` | Use the fixed target version in its `ROUND.yaml`. For a completed round, report the ending status within the scope in `RESULT.yaml`. Use the round's admission records to identify its own contribution. |

If the project has several main targets, report each separately. If the main target is unclear, identify what the user needs to clarify.
For a project summary, identify any obligation for the main target that the subtarget settles at the cutoff.
If the connection still needs proof, state the gap. A round may have proved its lemma while the main conjecture remains open.

For an active or paused round, use its existing fixed records.
Distinguish admitted results already published, admitted results awaiting publication, and work awaiting review.

For current progress, read the three pointers in `CURRENT.yaml` separately.

1. Follow `current_round` to the round's `ROUND.yaml` for its fixed target and existing records.
2. Follow `latest_handoff` to the latest handoff. If it comes from a different round, report its status separately from current work.
3. Follow `current_fact_head` to the current published graph. It can include results from paper tasks between rounds.
   Find relevant changes through the graph index, `RESULT.yaml`, and `FRONTIER.md`.
   Check exact facts, applicable support, fixed records of work in progress, and actual attempts in `ROUTES.md` as necessary.

For a historical summary, assess progress from the fixed records available at the cutoff. Exclude later gains from that assessment.
Normally, report known later corrections, withdrawals, or invalid support separately, using recorded states and formal corrections.
State the earlier recorded judgment and what current valid support establishes.
If the only proof loses its support, report the loss. Refutation requires separate evidence.

If the user requests only information available then, use only that evidence. Attribute the judgment to the record at the time.

For independent work in a redo, use the round's `result_scope` and the support it actually used.
If the redo is `UNRESOLVED` while the project has a valid proof, report each result in its own scope.
Use earlier reviews and human material only within the user's request and the existing reading limits.
When comparing summaries, state both cutoffs and any change in target, restrictions, or estimation method.

### Explain progress toward the proof

In one sentence, state the exact target, the progress so far, and the main remaining obstacle.
If applicable evidence settles the target, give the conclusion and its basis.
Assess an additional request for a proof with method restrictions on its own terms.

Select the results that most affect the target or the next route choice. Usually two or three suffice.
For each, state the earlier gap, the admitted result at the cutoff, its conditions, and its fixed evidence.
Count a statement once across different proofs. Include a failed attempt when it explains an obstacle or changes the route choice.

You can also report one admitted result of independent interest. Explain its conditions and use, with a fixed proof or source.
Count it toward the main target only to the extent that fixed evidence shows which obligation it settles.

Before saying that only a lemma remains, compare the proof obligations before and after the reduction.

1. Check the direction under the original hypotheses. With admitted `L ⇒ T`, a proof of L suffices for T.
   With only `T ⇒ L`, L is necessary. The deduction from L to T still needs proof.
   Claim equivalence only with evidence for both directions. State extra hypotheses and any restriction on parameters.
2. Identify which objects, parameters, or boundary cases the earlier proof had to cover.
   State what existing proofs cover and which representative cases now suffice.
   Identify new conditions, uniform estimates, or constructions that still need proof.
3. Name the hardest remaining step. Explain whether the new form makes an existing method applicable to that step.
   For example, a reduction to two endpoints can remove all interior parameter checks.
   Each endpoint may still need a bound uniform in dimension. Writing that the same family has finite supremum leaves this obligation open.

Distinguish case coverage from your estimate of overall proof completion.
For coverage, name the unit and denominator. Three proved cases out of four exhaustive cases give 75% case coverage.
State which proof obligations remain in the fourth case.

For overall completion, identify a recorded route to the exact target. Distinguish supported steps, missing deductions, and the hardest gap.
If the remaining difficulty can be assessed, give a rough range. Label it as your judgment.
Explain the evidence for the upper estimate and the obstacle behind the lower estimate.
Identify the route behind this range and whether alternatives avoid the same obstacle.

If the route to the target or the remaining difficulty is unclear, say that you cannot yet estimate overall completion.
Report the results, the gap, and the first useful check.
Round counts, lemma counts, and route probabilities cannot measure overall completion.

For example, suppose a reduction leaves one boundary term. A bound already holds for nearby parameters.
You might estimate overall completion at 50%–70%. The upper estimate assumes that the bound extends to the boundary.
The lower estimate allows for the need to find a new construction.

### Estimate the chance of success for each route

1. Define success. A request to prove a claim needs an admitted proof. A request to settle it also permits an admitted refutation.
   For routes to a lemma, use that lemma as the common target. Relate any intermediate target to the original claim.
2. Use the user's round limits, pair allowances, and restrictions for the estimate.
   For the estimate alone, assume two rounds per route at current project limits unless the user specifies otherwise.
   Include necessary subtasks in each route's budget. Compare routes with the same starting evidence, success conditions, and budget.
   List estimates under different conditions separately. Before ranking those routes, estimate each one under common conditions.
3. For each route, identify its strongest support, likely point of failure, and a check that could change your judgment.
   Use admitted lemmas, proved special cases, or obstacles from recorded attempts.
   When evidence permits, give a rough probability range as your judgment.
   If you cannot estimate the probability yet, identify the missing evidence and report that the chance is unknown.
4. Recommend a route and its first check. Explain what outcome would change your choice.
   A quick test can rule out a family of constructions even on a route with little chance of success.

For example, compare two ways to prove the same boundary lemma within two rounds.

| Route | Estimated chance | Evidence and first check |
| --- | --- | --- |
| Extend a known bound | 30%–50% | The bound holds away from the boundary. Test whether its constant increases without bound as the parameter approaches the boundary. |
| Use an auxiliary construction | Unknown | The boundary value is still unknown in the simplest case. Check the proposed construction in that case. |

Routes can succeed together or depend on the same lemma. Their probabilities need not add up to 100%.
Use admission records for mathematical conclusions. Keep new deductions open until admission. Estimates cannot establish a mathematical claim.

Present the important results, overall progress, and route estimates in that order. End with the next useful check.

### Check an earlier forecast

Follow these steps only when the user asks to review an earlier forecast.
Use the earlier reply or saved summary to identify the route, target version, success conditions, and assumed budget.
If the forecast or its conditions are unavailable, state what is missing. You can still report progress from fixed records.
Do not reconstruct a past probability, target, or budget from your present judgment.

Check route, task, and pair records for the resources the route and its necessary subtasks actually received.
Identify the assigned pairs, formal submission allowances, tests, and results. If the records are incomplete, state what you can confirm.
Elapsed project rounds alone cannot establish that the route received the assumed resources.

For example, suppose route A had an estimated 30%–50% chance of proving L in two rounds.
If both rounds went to B, report A as untested. If A received only part of its budget, state that allocation.
Use fixed records to report early success or a target still open when the budget ran out.
Budget exhaustion alone cannot establish impossibility. One outcome cannot establish the reliability of probability ranges.

Evidence from another route can change the forecast for A even if A was untested.
For example, cite B's verified result if it shows that a bound required by A fails at the boundary.
Explain what evidence changes your probability range. For a change in target, restrictions, or budget, give a separate forecast.

### Save or cite a progress summary

Save a Markdown file only when the user explicitly requests it. Use the project root for relative paths.

| Save request | Destination |
| --- | --- |
| No location specified | Use `progress_summaries/` in the project root. The first file is `progress_summaries/PROGRESS001.md`. |
| Specified directory | Use the next automatic filename in that directory. |
| Specified file | Use the requested path. Replace an existing file only on an explicit request to update or replace it. If the intent is unclear, ask before replacement. |

For automatic names, start at `PROGRESS001.md` or add one to the highest existing `PROGRESS` number in the destination directory.
Create directories only when saving. If the requested path conflicts with a handoff, graph record, or fixed evidence, choose another file.
Report the path actually used.

On a request to save an earlier reply, preserve that reply's cutoff, evidence, and estimates.
If the original reply is missing or incomplete, report what is missing. Do not substitute a new estimate for the original.

A later task can cite the summary to locate the fixed admission evidence. Give each role only content its task permits.
Keep earlier routes and assessments out of independent route review drafts.
For independent work in a redo, exclude any results or comparisons outside that round's permitted inputs.

## 16. Select research problems — controller and researchers

Use this procedure to find research problems that meet the user's requirements.
The user can specify a field, interests, or restrictions without a conjecture.
In an existing project, the user can ask for new problems based on specified results.
For other approaches to a fixed claim, use section 13. For a paper topic, use section 10.

Problem selection uses no research round number, pair slot, or formal submission.
Keep the targets of existing rounds, handoffs, graphs, and pause records unchanged.
In a new project, start with `pre/`. Initialize the research records only when research starts.
Do not start workers or verifiers. Make no `LITERATURE` or `DERIVED` admissions during selection.

### Set up the task — controller

1. Apply the entry checks and current project rules in section 1.
2. Distinguish requirements from preferences and choices left to the researchers.
3. If an ambiguity affects the scope of the search, ask the user about it. Otherwise, start with the available requirements.
4. For a new selection task, use the next project number, for example `PRE001` or `PRE002`.
5. Create the report in its own directory, for example `pre/PRE001/PRE001.md`.
6. Record the request, restrictions, search cutoff date, assignments, and completion status.
7. Before the first launch, check `SUBAGENT_MODELS.json` under `AGENTS.md`. Apply the `researcher` settings.

If necessary, read the current graph, handoffs, and specified results.
Cite the graph and fact versions and the restrictions on their support.
For requested papers in `additional_papers/`, human notes, and items from `human/`, apply sections 1, 3, and 14.
Record each version and its use in the report.
If the team only discussed an idea, say so. Do not count the discussion as a research attempt.

### Assign independent drafts — controller

Use two researchers by default and no more than three.
Start each independent researcher with `fork_turns: "none"` or its equivalent, as in section 13.
Give them the same requirements, project restrictions, and permitted starting material.
Until all independent drafts are on file, keep each researcher's notes, search material, proposals, and assessments from the others.

| Researcher | Assignment |
| --- | --- |
| First | Examine new and revised publications. Identify open questions in the sources and cases outside their results. |
| Second | Check the limits of known theorems, possible extensions, methods from other fields, and known counterexamples. |
| Third, if necessary | Check a specific doubt or propose problems from another perspective. For independent proposals, use the same limits on access. |

### Investigate possible problems — researcher

Write your draft in your own file, for example `researchers/RESEARCHER01.md` in the selection directory.
Keep your own source records during this step. Use the source fields in section 3.

1. Start with the period the user specifies. Record the actual search period, cutoff date, scope, and search terms.
2. Follow citations to earlier work. Check later papers, preprint revisions, and corrections.
3. If the user restricts source dates, stay within those dates. Explain the effect of the restriction.
4. For each finding or gap, cite the theorem, question, page, or passage in the original text.
5. List sources you could not read. Use search summaries only as leads.
6. If you find no suitable problem, describe the directions you checked and the main obstacles.

### Check the proposals

After all independent researchers save their drafts, the controller combines the source records in `research_papers/SOURCES.yaml`.
Reuse the identifier and original text for the same source version. Cite its fixed location.
Record each revision and retrieval date separately. Keep only original texts you obtained and have permission to keep.

The controller then gives the researchers the permitted comparison material.
The first two researchers check each other's proposals.
If the third researcher proposes a problem, the controller assigns another researcher to check it.

As a researcher, first look for evidence that could change the recommendation.
Use the search methods in section 11. A paper still needs its own originality checks.

1. Search for other names, notation, and possible equivalent statements.
2. Check more general theorems, known counterexamples, and later answers.
3. Compare the objects, quantifiers, hypotheses, and conclusions with the candidate problem.
4. Explain what an extension could establish. Identify a first special case and the main obstacle.
5. Append the evidence, changes to your assessment, and remaining disagreements to your record. Keep the draft intact.

If overlap, equivalence, or a counterexample needs a new deduction, identify the step for formal research.
Neither the controller nor a researcher can decide a new mathematical claim for a pair.

### Recommend problems — controller

Read each participant's complete draft, additional searches, and comparison notes before you combine the findings.
Check disagreements, differences between candidates, and evidence that can change the recommendation.

Give each candidate a stable number within the report. Keep the number after changes of order or corrections.
Group different methods for the same problem. If equivalence is uncertain, keep separate entries and explain the possible connection.
Compare candidates under the same conditions. Explain the tradeoffs without a combined score.

For each problem, identify its origin.
Distinguish a published open question, a question about the limits of a result, and a researcher's conjecture or extension.
If a source calls a problem open, give the source date and the scope of later checks.
A search without a match cannot establish that a problem is still open.

| Report item | What to include for each candidate |
| --- | --- |
| Statement | Objects, definitions, quantifiers, hypotheses, scope, and conclusion to prove or refute. List missing conditions separately. |
| Background | Key advances, exact sources, cases already covered, and the remaining gap. |
| Value and possible overlap | What a solution would improve, previous work checked, possible overlap, and search limits. |
| Feasibility | Available tools, a possible construction or reduction, and the likely obstacle within the permitted methods and budget. |
| First check | The test most likely to change the recommendation. Identify special cases, bounds, or counterexamples of independent value. |

If a source answers a candidate question, cite the question and the answer.
Remove any claim that the problem remains open. Adjust the recommendation to the user's goal.
If the user wants a new proof, retain that goal. Identify the known proof and the requested method.

Cite each researcher's record. Explain disagreements and the evidence for each view.

Recommend three to five problems by default. If fewer qualify, recommend fewer or none.
If none qualify, report the search scope and explain the exclusions.

In the conversation, list your recommendations in order of preference. Link each problem to its numbered entry.
Explain the first choice and what evidence could change the order.

### Complete or correct the report — controller

Mark the report complete only after you check all assigned records and the results of the cross-checks.
For follow-up questions or further checks, keep the selection number.
After delivery, append each correction with its date, basis, and affected candidate numbers.
A new selection task leaves earlier reports and the selection list intact.

If work stops, keep the available records. List missing records and incomplete checks in the report.
For a model configuration error, follow `AGENTS.md`. Do not record a research `PAUSE` for an interruption of problem selection.
If the user requests completion, repeat the entry checks. Complete the missing work under the same selection number.

### Record the user's choice — controller

Create `pre/target.md` only when the user explicitly selects a problem in the conversation.
Use the same list for later selections and changes.
"Check the literature for problem 4 again" requests a further check. "I choose problem 4" confirms a selection.
If several reports have that number, use the conversation to identify the entry.
Ask only if the report or problem number remains unclear.

The user can adjust the scope, add hypotheses, or combine proposals before confirmation.
Use the project identifiers and revisions in section 2. Check both the selection list and formal research records.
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

For a change in mathematical content, keep the earlier text. Add a revision under section 2.
For changes only to priority, citations, or suggested routes, record the change without a new target revision.
If the user withdraws a problem, keep the entry and its historical references.
Apply the latest instructions to future selections and rounds.

Explain how report corrections affect selected problems. Keep their meaning unchanged unless the user confirms a change.

For example, the user selects problems 2 and 4 from `PRE001` and gives problem 4 priority.
In a new project, you can record problem 4 as `T001@r1` and problem 2 as `T002@r1`.
This leaves both problems in the list without a research round.
If the user also requests research, continue directly under section 2. Otherwise, stop after the update.
