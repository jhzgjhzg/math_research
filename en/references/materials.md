# Contributed material

Version: 2.0.2

The controller works alone. Distinguish project originals in `human/`, task comments in `human.md`, and literature in `additional_papers/`.

## When to check or update the register

Use project originals as new inputs only on explicit user request. For previous results, check current restrictions on selected support. For papers, also trace authorship and permission for external use.
See `controller.md` for the register check at entry, the full task stop for a missing register, and documentation. A check of task comments alone does not trigger an original material check.

Start a separate material update when the user asks you to organize new or revised material in `human/`.
The user can also request an update to add a missing attempt or to close or reopen an item.

The controller organizes material alone, without subagents. Give each operation a separate identifier, for example `U001`.
A material update uses no research round number, pair slot, or formal submission.
Use the fact graph, `CURRENT.yaml`, and existing task directories as read-only sources.

## Originals and revisions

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

## Maintain `human/STATUS.md`

- **Original intent and source**  Summarize the problem, method, conditions, and main gaps.
  Give the version, registration status, original path, and fixed source location, including the page or section.
  Name the original author and, if different, the contributor.
- **Use record**  Identify the last task and location that you checked. Distinguish no recorded attempt, discussion only, and an actual attempt.
  For an attempt, record the method and outcome or obstacle. Cite the task record.
  Cite the fixed fact or review version for an existing verdict. Verify the entries from research rounds.
- **Next action**  Record whether to try now, retry under listed conditions, or keep the item in the archive.
  Give the reason for a priority retry. For closure, record the user's instruction, its scope, and any reason the user gave.
- **Permitted use**  Record project research permission and external paper permission separately.
  State the credit and citation requirements. Give the basis for the permissions and requirements.
  If permission for public use of unpublished material is unknown, use it only within the project.

## Usage records and missing entries

When you select an item, record its identifier, version, route, and intended use in this round's `ROUTES.md`.
After every change to that use record, immediately update the item's use history in `human/STATUS.md`.
Include the material version, round, route identifier, and evidence location.
Record an attempt only after it occurs. Then enter its result or obstacle in both files.

After an interruption between writes, wait for permission to continue. Use the entry version and evidence location in this round's `ROUTES.md`. Check current permissions. Complete missing fields in the original register. Do not substitute the latest revision.

Count each attempt once. If a retry condition requires a search of earlier rounds, leave it for a material update.
Check only matching entries. If `human/STATUS.md` is missing, stop the entire task under the missing register rule. For an unmatched entry or version, report the gap and suspend affected use. Do not create entries, inspect restricted history, or start separate organization to complete a record.

Route reviews, paper tasks, and problem selection record use in their own task records.
Add that use to the register during a material update.

For one attempt in two records, check the entry version, task, route, and evidence location. Record discussion, route selection, and actual attempts separately.

## Retries, closures, withdrawals, and changes to permissions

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

## Proposals and mathematical evidence

Registration records what the author proposed. The controller can report existing verdicts. Leave new proofs and counterexample checks to formal research.
Use an idea as a possible route. An explicit user assumption supports only a conditional conclusion.

For an eligible literature source, the researcher admits a faithful extract through `LITERATURE`.
For an original proof or counterexample that needs verification, the worker prepares a fixed submission.
The assigned verifier examines it under `DERIVED`. Record who wrote the original and who verified the work.

Use admitted results under the fact graph rules. Permission for public use still applies.
A change in use or closure leaves mathematical verdicts intact. Send doubts about correctness through the existing review and graph procedures.
