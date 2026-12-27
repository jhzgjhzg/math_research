# Paper integration

Version: 2.1.0

The controller checks task scope and entry conditions for each stage. Each pair takes only common restrictions, actual duties, and current delivery requirements. A researcher with source follow-up alone follows the literature procedure with authorized assignment materials.

## Paper task setup

For a paper topic from existing results, use this procedure. For new research problems, use problem selection.
Before inventory, paper topic selection, or manuscript work, complete entry checks.
If the user requests only an inventory or paper topics, deliver the requested results and stop.
The main submission, complete manuscript review, and subgraph delivery apply when the task requires a complete paper.
Examine all results in scope before selecting a coherent paper topic and its contents.

The original problem can remain open. Substantial partial results can support a separate paper.
Do not put every result in the paper. Record the disposition of omitted results.

First identify the task that owns the results and manuscript. Manuscript, presentation, and originality reviews in a round stay in that round.
Check the round markers and authorization under `recovery.md` before resumption.

For a new task, create a directory such as `out_papers/PAPER001/`. Keep `out_papers/` beside `rounds/` and `additional_papers/` at the project root.
Use a new paper task identifier, pairs, and budget. For explicit continuation, keep the original task and directory.

If setup stopped, check missing steps in order. Check whether a number was assigned under `recovery.md`. Do not increase the round number.
Do not change `CURRENT.yaml.current_round` or the research `latest_handoff`.
Before first subagent startup, apply model settings under `dispatch.md`.
For new paper integration with specified comments from an earlier task, read the requested content under `controller.md`.

For a new task, use current project rules. Fix the input graph and scope.
Unless the user limits the scope, include all results available at task start.

For continuation, keep the original graph, scope, and agreements with effective changes. Do not automatically include later results.
Use the original request and effective changes to determine where to stop.
A new integration or a complete paper after a topic-only task starts a new task.
Reuse only permitted results. Leave pending reviews, pairs, and balances with the earlier task.

| Record | Contents |
| --- | --- |
| `PAPER.md` | User request, scope, topic, fixed input and output graphs. Original target version and mathematical result. Record `project_rules_ref`, `subagent_models`, task exceptions, delivery progress, budget summary, and open items. Identify the last successful delivery and fixed package location. Record the proposed revision's version and progress separately. |
| `INVENTORY.md` | Result identifiers, sources, admission states, topic groups, inclusion decisions, and reasons. Contribution claims and references to originality verdicts. |
| `pairs/` | Tasks, drafts, fixed submissions with `PROOF_IDEA.md`, and fixed reviews. |
| `src/` | `main.tex`, `references.bib`, and the reviewed `CLAIMS.yaml`. The claim list maps each target to its source location, proof branches, and exact evidence. |
| `fact_subgraph/MANIFEST.yaml` | Entry point for the read-only subgraph. Cite fixed sources, the reviewed `src/CLAIMS.yaml`, and permitted source graph records. Identify selected targets and branches, evidence locations, coverage, access limits, and gaps. |
| `out/` | `paper.pdf` and `BUILD.yaml`, with fixed sources, graph version, command, build time, and tools. |

## Continue a separate paper task

After authorization, the controller starts with `PAPER.md`. Identify the requested step, scope, and fixed records.
Check independent work separately. One file cannot establish completion of a phase.
Read only what the action requires. Expand the check only to resolve a version question or conflicting evidence.

| Next step | Records and action |
| --- | --- |
| Inventory or topic selection | Check the original input graph, scope, and applicable batches in `INVENTORY.md`. Complete missing entries. Verify coverage and reasons for inclusion or exclusion. |
| Pair work, verdict, or submission | Check the pair's `TASK.md`, fixed submissions, receipts, formal verdicts, and `audit/EVENTS.jsonl`. Include every record that affects a shared balance. Correct the budget summary from formal evidence. |
| Mathematical integration or literature work | Keep individual admissions, supports, and versions. Check current availability, credit, and disclosure permission. Assign missing connections to the responsible pair. |
| Originality checks | Distinguish initial searches from final verdicts. Check the exact accepted proof versions. Recheck items that new sources or contribution changes affect. |
| Manuscript or presentation review | Check each pair's assignment and verdict separately. The main verifier reviews the complete fixed manuscript and claim list. |
| Rework after a formal verdict | The worker submits a new version. The verifier compares both complete versions. Count the new version once on formal receipt. |
| Compilation after approval for delivery | Use the source and `src/CLAIMS.yaml` from the same approved submission. Compilation of unchanged fixed source uses no submission. |
| Package after compilation | Check delivery authority, `out/BUILD.yaml`, source, and final PDF. Use the fixed output graph. Check `fact_subgraph/MANIFEST.yaml` and evidence from the recipient's location. |
| Only the delivery location is missing from the reply | Verify the delivered version and location. Give that location without another delivery. |

For pair work or publication, use "Check pairs, usage, and publication" in `recovery.md`.
Keep pair identifiers and usage for rework, replacement, and review of the same version.
Continuation does not reset limits or usage. If no pair slots remain, do not add a pair.

For a missing file or path to the same fixed evidence, the controller checks the repaired package references.
Keep the fixed submission intact. The main pair must review changes to mathematical mappings, support selection, or proof coverage, even with unchanged `TeX`.
Changes to reviewed language or layout require a new verdict before delivery. Layout alone does not reopen originality checks.

## Reading requirements by phase

| Stage | What to read and record |
| --- | --- |
| Inventory | Check every catalog entry in scope. Read its ID, version, name, topic, main conditions, admission status, and restrictions. Check coverage and omissions against round handoffs and paper records. |
| Paper topic selection | Read the complete candidate statements, definitions, and hypotheses. Check connections, scope, and main obstacles. Record the reasons for inclusion and exclusion in `INVENTORY.md`. |
| Mathematical integration | Read each selected statement, fixed proof or original source, actual support, and necessary dependencies. Check the conditions and permission for each use. |

Record progress for each batch under `evidence.md`. Identify restricted results and proofs.
If a catalog entry does not establish the value, conditions, or restrictions, read the full record immediately.
Do not exclude a result on its title, search rank, or a partial list alone.

If selected evidence comes from contributed material, follow its source references even if the user did not name `human/`.
Read the specific register entry and fixed manuscript as necessary to confirm the author and current permission for public use.
Record the item version, mathematical basis, author, and permitted public use in `INVENTORY.md`.

Select unpublished proofs within the recorded permission. Follow the recorded requirements for credit.
Check restrictions on each support under `materials.md`.
If a restriction takes effect during the paper task, revise the affected selection and keep its earlier source records.

Read graph records, round handoffs, papers, and cited proofs as evidence.
These reads do not resume execution.
Do not add a previous research pause because paper integration starts.
Unaccepted results can enter the inventory, but cannot serve as accepted premises.
Get admission for omitted mathematical results before use as established facts.

The controller checks restricted sources within permissions. Do not give subagents other pairs' pending texts for inventory.

## Assignments, cumulative limits, and isolation

Use at most 8 pairs in total for a paper task. For a complete paper, use 6 pairs by default.
Schedule pairs according to their work dependencies. They can run at different times.
Each limit in the table includes the first formal submission.

| Work | Pairs | Submissions per pair |
| --- | --- | --- |
| Result inventory and paper topic selection | 1 | 3 |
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

The presentation worker submits a report and proposed changes to the pair's verifier. List versions, scope, and evidence. Each member independently checks mathematical language, proof ideas, citations, and agreement between source and PDF.

The verifier gives a verdict on this report. Identify changes to mathematical meaning or coverage. Send them to the manuscript pair for review. Report acceptance cannot replace a full manuscript verdict.

The main worker incorporates accepted results and reviewed presentation changes into its manuscript.
The main verifier decides on that worker's exact complete manuscript.
The presentation decision does not replace the main manuscript decision.
The controller can organize records and compile source files.
The controller must not supply mathematical connections or give manuscript verdicts.

Use candidate statements and method outlines for simultaneous initial originality work.
Do not share any part of unaccepted proof text with another pair.
Only designated research pairs can access old drafts for separately authorized standalone or targeted redo checks. Paper assignments give no automatic access.
Final method-originality checks must refer to exact proofs that passed mathematical review.

The presentation pair reads admitted mathematics and its evidence. Send new deductions to their own pair first.

## Controller checks of pair results

| Pair | Records for the controller |
| --- | --- |
| Inventory and paper topic selection | Read the full inventory. Check coverage, topics, and reasons for selection or exclusion. |
| Mathematical integration | For the selected results, read the admission evidence, mathematical connections, gaps, and limits. |
| Originality check | Under `originality.md`, read each verdict in full. Check applicable versions. |
| Manuscript integration | Read the complete manuscript verdict and all delivery limits. Under `manuscript.md`, check the fixed manuscript and claim list. At delivery, check the paper subgraph and package under `paper-export.md`. |
| Presentation and delivery | Read the proposals, review scope, evidence, and obstacles that affect revisions or delivery. |

Count actual usage from delivery records under `pair.md`. Use separate formal records for manuscript, originality, and presentation checks.

## Steps for a complete paper

1. Complete the result inventory and coverage record.
2. Organize results by topic, dependencies, and scope.
3. Select a topic supported by existing results.
4. List the proposed contributions.
5. Run mathematical integration and initial originality checks together.
6. Select results using the topic and check outcomes.
7. Record omitted results and their disposition.
8. Incorporate admitted mathematical work.
9. Complete language changes, references, and preliminary compilation.
10. Under `manuscript.md`, submit the fixed full manuscript and claim list to the manuscript verifier.
11. Under `manuscript.md`, compile the delivery PDF from reviewed fixed source files.
12. Check the file versions, references, and agreement between the PDF and source files.
13. Check the subgraph from the recipient's delivery directory or archive.
14. Deliver the reviewed paper, its supporting records, and its subgraph.
    In `PAPER.md`, cite the subgraph manifest and the corresponding complete manuscript review.

Start originality work after topic and contribution selection, not after the whole manuscript is complete.
Use the outcomes to revise content and contribution claims.
Keep the paper independent of research logs.
Examine conflicting definitions, missing conditions, circular arguments, and contribution claims in the whole manuscript.
Acceptance of individual results does not establish acceptance of the whole manuscript.

Recheck the manuscript and contributions within their respective change scopes. Match the last accepted version, compilation inputs, and delivery subgraph. For inventory or paper topic selection alone, stop at the specified stage.

## Limits, interruptions, and completion

Work through the authorized stages in one request. Make necessary repairs within the task.
Do not end at a topic proposal or draft when the request is for a paper.
Do not set `PAUSE` for a paper task or use round interruption procedures to authorize its continuation.
If a core argument needs extended research, change the topic or selected results.

For a subagent model configuration error, stop the entire paper task. The controller notifies all active subagents and checks stop coverage.
In `PAPER.md`, record the affected delivery or revision as incomplete and give the reason. Report the error to the user.
Check settings again under `dispatch.md` only after an explicit request to continue.

Near a submission limit, reduce the scope to a coherent paper with sufficient evidence.
Review changed content within the remaining budget. Scope reduction does not remove review requirements.

Complete the review of the last permitted submission.
If the last review fails, stop further submissions by that pair.
Other pairs can continue work that does not depend on the failed item.
If you omit a nonessential failed result, the changed manuscript still needs review within budget.

For unresolved core defects or required checks, mark the proposed delivery incomplete in `PAPER.md`. Give the specific reason.
Retain admitted mathematics, existing files, used counts, and review outcomes.
Do not increase submission limits automatically.

After an interruption, record the stop under `controller.md` when possible. Resume only on explicit request.
For an authorized revision of a delivered paper, keep the task, pairs, and remaining limits. Check only requested changes and their effects.

1. Before you update files with the same names, verify access to the previous package at a fixed location.
   Keep its source, claim list, review evidence, build record, PDF, fact subgraph, and mappings.
2. Revise a working copy. Never overwrite a fixed submission.
3. If the revision stops or fails, record only its progress and limits. This includes configuration errors and insufficient capacity.
   Keep the previous delivery on record.
4. Update the current delivery reference only after all mandatory reviews and delivery checks pass for the new version.

Handle mathematical errors, invalid evidence, or changed disclosure permissions under the applicable correction, evidence, and permission rules.
A historical delivery does not establish current permission to use or deliver that version again.
For a package check or verdict query alone, report only the requested information. Leave integration, verdicts, and delivery status unchanged.

With permission to maintain published records, complete formal identifiers and revisions in original literature entries from verified correspondences. The original responsible researcher or a qualified replacement adds them. The controller verifies them. Do not restart integration, change original verdicts, or change delivery status.

In a paper task, check admitted results for duplicates and publish them under `publication.md`.
Identify the paper task as the source of its new or revised support. Preserve the source of any support you reuse.
No research round is necessary for these results.

Keep the original target's mathematical result separate from paper delivery completion.
Review the full manuscript under `manuscript.md`. At normal task closure, follow `controller.md` to create or keep this task's `human.md`.
