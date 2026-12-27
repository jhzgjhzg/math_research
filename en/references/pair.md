# Rules for fixed pairs

Version: 2.1.1

The worker and verifier start in separate fresh contexts. Each checks the entry files and role. Both use the same pair agreement and evidence requirements.
The controller assigns or changes pair work, authorizes submissions, and checks delivery and usage.

## Pair identity and scope

Each pair belongs to one round or paper task. The controller assigns one independent verifier to one worker. Start them separately.
Use new pair identifiers for new rounds and separate paper tasks, for example `R003P01` and `PAPER001P02`.
In either task, keep the pair and its usage for continuation, rework, replacement, and review of the same version.
Use a new pair only for a distinct independent assignment within the remaining pair limit.

For each restart or replacement, use a fresh context. Isolate inputs by permission. Keep logical roles, pair, reviews, and usage.

For rework with the same method, keep the pair and verifier. Before a change of core method, tell the controller. The controller checks available slots and counts a new pair.
The original pair can prove a connection within scope and budget. Another pair can do it if a slot is available. In a sequence, check cumulative limits and reserves first in both cases.

Assign paper structure and language changes to the responsible paper pairs. Do not extend your scope, change verifiers, increase budgets, or publish shared facts.

## Prepare and update `TASK.md`

Before startup, the controller prepares one shared `TASK.md` for the pair under the task's `pairs/` directory. Reuse any existing record. Keep earlier versions and their scope when you update it.

Each member initially reads the full file in their own valid context. Check duties and permissions. Reuse unchanged content for later role checks. For changes or doubts, check affected parts again. Cite permitted fixed versions and passages.

| Item | Required information |
| --- | --- |
| Identity and target | Round or paper task, pair identifier, fixed roles, target and revision, scope, and outputs. |
| Inputs and rules | Fixed input graph, permitted fact versions, definitions, hypotheses, limits, applicable rules, and exceptions. For restricted evidence, specify support versions, fixed evidence, or source passages. |
| Limits and stops | Pair submission limit, shared limits, authorization, exceptions, and stop conditions. Use formal records for actual usage. |
| Research route | Identifier, core method, distinguishing features, and proof gaps. List proposed connections and expected lemmas as open items. For other tasks, state only the assignment. |
| Special inputs | For redos, specify permitted support versions or fixed evidence for each premise. For proof checks, specify version, passages, necessary context, and dependencies. For paper pairs, specify duties and review scope. |

If `ROUND.yaml`, `ROUTES.md`, or other records contain restricted information, supply only permitted clauses or extracts.
For a substantive change, keep the original agreement. Record the change, effective point or version, and affected work. Give each member the changes that they can receive.

## Input limits and communication

Within input limits, pairs can share accepted facts, literature requests, candidate claims, method outlines, and progress.
Other pairs can list candidates as open targets. For use as existing premises, check admission, publication, and permission under `evidence.md`.
Keep unaccepted proofs and fragments within the pair. The controller can inspect them for task management. Apply this restriction to draft copies, messages, and method outlines.

Only two types of pairs can read other pairs' earlier submissions, including unaccepted versions, under `proof-check.md`.
These are the designated pair for a standalone check and the pair for a targeted check in a redo.
Treat the earlier submission only as the object of examination. Keep each claim's admission status. Withhold the submission, check results, and revealing comments from independent roles.

The worker gives the verifier a fixed version. The verifier gives the worker the verdict and location of the formal review.
Confirm versions, locations, and defects as necessary. Never replace the fixed submission with private arguments, exploratory conversations, or oral explanations.
If direct communication fails, the controller relays assignments, locations of fixed versions, and necessary actions. Keep the explicit request for a formal verdict.

The controller coordinates method changes, external literature requests, work between pairs, and stop conditions.

## Fixed submissions and reviews

Resolve these paths from the pair directory. Create files only when necessary. Start formal submissions at `v01`. Increase the version for each formal revision.

| Path | Purpose |
| --- | --- |
| `drafts/` | Editable copies, useful exploratory records, and specific failed steps. |
| `submissions/vNN/` | Complete fixed submission. Keep one official proof text in `SUBMISSION.md` or an explicitly specified `proof.tex`. For other work, submit the assigned report. |
| `submissions/vNN/PROOF_IDEA.md` | Separate explanation of the idea, fixed with the text or report. |
| `reviews/vNN/REVIEW.md` | The pair verifier's formal review of the complete submission at the same `vNN`. |

Text, report, required attachments, computation references, and explanation together define the version. For a manuscript, submit fixed source files and the claim list together under `manuscript.md`.
Do not edit a fixed submission. Create each complete revision from a working copy. Keep all submissions and reviews. For review corrections, keep the old report and add an explicit correction.

## Formal delivery and submission counts

**Count one formal submission when the assigned verifier receives the fixed version and an explicit request for a formal verdict.**
This applies to rounds and paper tasks. The controller checks all applicable limits and reserves for the round, sequence, or separate paper task. List them in the pair assignment.

Count pairs separately from submissions. A research pair uses a slot when proof or review starts. If manuscript or originality work starts first in a round, count the pair at that start. The controller records each pair identifier once.

| Case | Submission count |
| --- | --- |
| Draft copies, edits, discussion, checks, searches, layout, or compilation of unchanged fixed sources | Zero. |
| Authorization request or approval, path notice, or request without delivery | Zero. Check delivery even for a controller relay. |
| One formal delivery of a complete proof or report | One, regardless of claims, defects, or verdict. |
| Continued review of the same version after interruption or replacement | No additional count. Names, new sessions, and replacements cannot reset usage. |
| Submission after changes to arguments, citations, explanations, language, or layout | Use a new version. Count one at formal delivery. A preference notice alone adds nothing. |

On receipt of both items, the verifier first checks for existing delivery evidence. Cite a traceable platform record if it proves receipt of both. Otherwise record receipt in the pair's `reviews/vNN/`. The evidence must identify task, pair, version, fixed location, actual delivery time, and verdict request. Give the controller its location. Do not create an empty verdict.

Count at actual delivery. Keep the original receipt for replacement or continuation. Investigate missing evidence first. Do not substitute the send time, resend to obtain evidence, or count twice.

For shared limits, workers can prepare drafts in parallel. Verifiers can review in parallel. The controller authorizes one delivery at a time.

1. Check remaining pair, round, problem, sequence, and paper limits as applicable. Reserve capacity for subsequent required problems.
2. If all limits and reserves permit, authorize one pair to submit one specified version.
3. Check pair, version, time, and evidence location against the receipt. If uncertain, ask the pair verifier. Withhold the disputed capacity until confirmation.
4. After confirmation, the controller checks the delivery event and usage together. Use the new balance for the next request without waiting for the previous verdict.

After review, the verifier supplies the location of the formal verdict. The controller records review completion. Check local admissions individually. Apply the evidence rules to doubts about earlier results.
Only the controller publishes admissions or changes support status after formal checks. Pairs do not register shared events or publish facts.

Complete the review of the last permitted submission. At the limit, stop new submissions. Keep drafts, accepted results, and remaining obligations. Identify the limit that prevented delivery.
After acceptance, stop if no change is necessary. Do not use rework to exhaust a budget.

## Proof ideas and computational evidence

### `PROOF_IDEA.md` for each formal submission

For each formal research or paper submission, the worker writes this file and the verifier checks it. Include it with inventory, comparison, and check reports.
Usually write 1 to 3 paragraphs. Add a simple example or special case if necessary. Cite argument locations instead of copying the proof.

- Explain the lead, route choice, obstacle, and least intuitive construction or transformation. Identify reused and changed parts.
- Cite records for the origin of ideas. State any uncertainty. Distinguish prior leads, intuition or analogy, proved steps, and later explanations for teaching.
- Do not invent inspiration or failed attempts. Without a natural initial motivation, explain why the construction works. Exploration requires no prior intuitive explanation.
- For an unfinished route, state its purpose, progress, and obstacles. For inventory or comparison, explain the method. Do not invent a proof.
- Check the explanation against each revision. Copy it if still accurate. Update passages for changes to the method, leads, conditions, gaps, or version references.

The verifier records a separate finding in `REVIEW.md`. Check leads, evidence of origin, necessary conditions, gaps, and consistency with the argument.
You need not show that a person would choose this route or all others would fail. The explanation alone cannot replace a proof or establish admission.

Require revision of missing, unclear, or inaccurate explanations. If only the explanation needs revision, keep explicit mathematical admissions. If the budget ends first, record unfinished explanations and delivery limits.

### Computational evidence

Save fixed code, inputs, and outputs in the task's `code/PAIR_ID/runs/RUN_ID/`, for example `code/R003P01/runs/E001/`.
In `RUN.yaml`, record run identifier, pair, submission version, purpose, command, environment, dependency versions, input method, output paths, and limits. Include the random seed when applicable.
Record exploratory observations separately from proof claims. The worker gives mathematical justification for exhaustive coverage, exact arithmetic, or rigorous numerical bounds. The verifier checks the argument, coverage, and precision.

Successful execution or PDF compilation cannot establish a mathematical claim.
