# Problem selection

Version: 2.0.4

The controller and researcher use these rules within their assignments. The user can give only a field, interests, and limits. Alternative routes for a definite claim belong to route review. A paper topic from existing results belongs to paper work.

## Task setup and input limits

Problem selection uses no research round number, pair slot, or formal submission.
Keep the targets of existing rounds, handoffs, graphs, and pause records unchanged.
In a new project, start with `pre/`. Initialize the research records only when research starts.
Do not start workers or verifiers. Make no `LITERATURE` or `DERIVED` admissions during selection.

1. After entry checks, apply current project rules.
2. Distinguish requirements from preferences and choices left to the researchers.
3. If an ambiguity affects the scope of the search, ask the user about it. Otherwise, start with the available requirements.
4. For a new selection task, use the next project number, for example `PRE001` or `PRE002`.
5. Create the report in its own directory, for example `pre/PRE001/PRE001.md`.
6. Record the request, restrictions, search cutoff date, assignments, and completion status.
7. Before first startup, follow `dispatch.md` to check `SUBAGENT_MODELS.json`. Use the `researcher` settings.

If necessary, read the current graph, handoffs, and specified results.
Cite the graph and fact versions and the restrictions on their support.
For specified papers in `additional_papers/`, human comments, or `human/` entries, follow `controller.md`, `sources.md`, and `materials.md`.
Record each version and its use in the report.
If the team only discussed an idea, say so. Do not count the discussion as a research attempt.

For existing project results, check selected entries, current restrictions, targets, and versions. Complete material registration and associated checks before setup. Do not resume a paused round for problem selection.

## Independent assignments

Use two researchers by default and no more than three.
Each independent proposer uses a separate fresh context. Search, draft storage, and cross-checks are stages of one assignment. Do not restart for a stage change.
Give them the same requirements, project restrictions, and permitted starting material.
Until all independent drafts are on file, withhold each researcher's notes, search material, proposals, and assessments from the others.

| Researcher | Assignment |
| --- | --- |
| First | Examine new and revised publications. Identify open questions in the sources and cases outside their results. |
| Second | Check the limits of known theorems, possible extensions, methods from other fields, and known counterexamples. |
| Third, if necessary | Check a specific doubt or propose problems from another perspective. For independent proposals, use the same limits on access. |

## Researcher investigation of candidate problems

Write your draft in your own file, for example `researchers/RESEARCHER01.md` in the selection directory.
At this stage, record sources separately with the fields in `sources.md`. Without a permitted formal identifier, use a temporary identifier valid only in your file. Do not allocate project numbers yourself.

1. Start with the period the user specifies. Record the actual search period, cutoff date, scope, and search terms.
2. Follow citations to earlier work. Check later papers, preprint revisions, and corrections.
3. If the user restricts source dates, stay within those dates. Explain the effect of the restriction.
4. For each finding or gap, cite the theorem, question, page, or passage in the original text.
5. List sources you could not read. Use search summaries only as leads.
6. If you find no suitable problem, describe the directions you checked and the main obstacles.

During independent drafts, report only location, status, and unfinished work to the controller. You can include the candidate count. Keep individual search results separate.

## Access and cross-checks

After all independent researchers save their drafts, the controller combines the source records in `research_papers/SOURCES.yaml`.

The controller checks source identity and actual version. For an existing version, reuse the formal identifier and original. Assign formal identifiers centrally for new sources. Locate draft citations by personal file and temporary identifier together.

In the source table, map each to the formal source and version. Do not merge identical temporary identifiers across people without verification. Preserve fixed draft and original source locations.

Record each revision and retrieval date separately. Keep only original texts you obtained and have permission to keep.
For consolidation after follow-up or interruption, check existing correspondences first. Add only missing entries. If identical versions are uncertain, record the doubt. Verify before consolidation.

The controller then gives the researchers the permitted comparison material.
The first two researchers check each other's proposals.
If the third researcher proposes a problem, the controller assigns another researcher to check it.

As a researcher, first look for evidence that could change the recommendation.
Use common search methods for possible overlap. Combine mathematical indexes, preprints and revisions, targeted searches, and citation checks with explicit stop conditions. Explain access limits and effects. Do not start a paper originality check here. The paper still requires a separate check.

1. Search for other names, notation, and possible equivalent statements.
2. Check more general theorems, known counterexamples, and later answers.
3. Compare the objects, quantifiers, hypotheses, and conclusions with the candidate problem.
4. Explain what an extension could establish. Identify a first special case and the main obstacle.
5. Append the evidence, changes to your assessment, and remaining disagreements to your record. Keep the draft intact.

If overlap, equivalence, or a counterexample needs a new deduction, identify the step for formal research.
Neither the controller nor a researcher can decide a new mathematical claim for a pair.
After comparison or follow-up, the researcher reports affected entries, changed decisions, new leads, disagreements, and missing evidence to the controller. Keep details in personal records.

## Comparison and recommendations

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

## Completion, corrections, and selection

Mark the report complete only after you check all assigned records and the results of the cross-checks.
For follow-up questions or further checks, keep the selection number.
After delivery, append each correction with its date, basis, and affected candidate numbers.
A new selection task leaves earlier reports and the selection list intact.

If work stops, keep the available records. List missing records and incomplete checks in the report.
For model configuration errors, follow `dispatch.md`. A selection interruption must not cause a research round `PAUSE`.
If the user requests completion, repeat the entry checks. Complete the missing work under the same selection number.

Keep original identifiers for old problems and candidate follow-up. The controller registers a topic under `targets.md` only after explicit user selection. If the request includes research, verify round start conditions. Then continue directly.
