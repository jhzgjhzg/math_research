# Admission of results from the literature

Version: 2.0.2

Only a researcher in a research round or paper task can admit facts through `LITERATURE` under these rules.
The controller uses these rules to check admission records, target correspondence, and conflicts. Problem selection, route review, and originality searches alone give no mathematical admission.

## Literature research

1. Check the target and revision, hypotheses, applicable rules, input limits, permitted previous results, and open search questions.
2. Under `sources.md`, search and verify originals and errata. Record source versions in this task's `research_papers/SOURCES.yaml`.
3. Extract the full mathematical statement of each result. Record exact locations and notation changes. Decide separately if each result qualifies for `LITERATURE`.
4. Compare results with the current target. Record coverage, remaining gaps, candidate routes, and obstacles in `research_papers/RESEARCH.md`.
5. Give the controller full admission records and route material. The responsible researcher adds formal fact identifiers and revisions to `RESEARCH.md`. Preserve the original admitted statements and fixed locations. Check each source task, admission entry, fixed version, and formal correspondence. Add only missing items. Include correspondences for reused facts. Do not duplicate entries on repeated notice. Check conflicts first. Do not rewrite old admissions or infer isolated proofs from common identifiers.

For an assignment only to add existing identifiers to a stopped paper task, skip searches, extraction, and admission. The original or replacement researcher checks only permitted fixed entries, versions, and formal correspondences that the controller verified. Append missing identifiers and revisions to the original `RESEARCH.md`. Report the location. Do not rewrite original text or resume the paper. Stop and report insufficient evidence, conflicts with existing records, or work beyond authorization.

## Scope of `LITERATURE`

The researcher can directly admit faithful extracts with precise locations and complete conditions. No new proof or verifier review is necessary.
Preserve original definitions, hypotheses, quantifier order, notation, parameter ranges, norms, topology, regularity, uniformity, and dependence of constants.
If definitions with the same name have different conditions, state each original meaning. Do not substitute the project definition without verification.

| Material or operation | Scope of admission |
| --- | --- |
| Explicit theorem, proven result, or counterexample | Admit the exact original claim and conditions. Keep the proof location or cited proof source. |
| Change of notation with no change of meaning | Record the original notation and correspondence. Keep the original conditions and conclusion. |
| Original definition or local assumption | Preserve the definition and its scope. A local assumption alone is no proven conclusion. Verify each additional claim. |
| Conjecture, experimental observation, abstract, or unverified account | Identify the original status or keep it as a lead. Do not admit it as a proven theorem. |
| Equivalent reformulation, extension, or extra condition that needs proof, new deduction from multiple sources, or new counterexample | Separate verified original results from open steps. Give new derivations to a fixed pair. Use them only after a successful `DERIVED` review. |

For example, the source proves `∀n ∃C_n ∀x, P(n,x) ≤ C_n`. The target requires `∃C ∀n ∀x, P(n,x) ≤ C`.
Admit only the original result that permits dependence on `n`. List the missing proof steps for a uniform bound.

## Admission records and research limits

`SOURCES.yaml` stores source identity and version. `RESEARCH.md` records the mathematical extracts and decisions for this task. Cite the source record by entry.
Link each admission to a fixed original and full statement. For existing fact identifiers, give the exact revision. Before publication, you can cite the exact admission entry.

| Item | Required content in `RESEARCH.md` |
| --- | --- |
| Research scope | Current target, search boundaries, limits, unverified items, and their effects. |
| Admission entry | Exact claim, original definitions, full conditions, conclusion, fixed source version, exact location, proof evidence, and notation correspondence. |
| Human source | If applicable, cite the fixed record with the entry identifier, version, original author, and basis for permitted use. Identify the source and actual reviewer. |
| Effect on target | Proof obligations that the result covers, missing conditions, and possible direct proof or disproof. |
| Route material | Method, evidence, main obstacles, and open steps for each proposed route. Separate admitted facts, literature leads, and proposals that need proof. |
| Open items | Specific conflicts, missing information, completed checks, and next check. |

## Compare the result with the target

Before you cite a theorem, check the target object against each original hypothesis. Explain how the original statement corresponds to the target. List all extra conditions.

| Relation to current target | Next action |
| --- | --- |
| An admitted result proves or disproves the exact target | After full verification of the correspondence, the controller can report the mathematical result without a proof pair. A counterexample must satisfy the original target hypotheses and invalidate the conclusion. |
| Only a special case, weaker conclusion, or result with extra hypotheses | Keep the original target. State the valid scope and remaining obligations. Do not apply the result with missing hypotheses. |
| Applicability, equivalence, extension, or connection still needs proof | List usable premises and open steps. Give them to a fixed pair. The controller and researcher must not supply the missing proof. |
| Known conclusion with a user request for a new proof, specific method, or stronger result | Keep the admission. Continue the additional work separately. |
| No directly applicable result | State the scope of checks, actual obstacles, and candidate routes. The search cannot decide the truth of the claim. |

## Conflicts, missing information, and reports

For a possible source conflict, the researcher first checks original context, versions, revisions, and errata. Compare definitions, notation, hypotheses, quantifiers, and conclusions individually.
For inaccessible text, incompatible conditions, or open conflicts, identify affected decisions. In a round, give the following items to the controller. Under `handoff.md`, the controller records them with stable identifiers in `final/FRONTIER.md`. Cite them in `final/RESULT.yaml`.

In a paper task, record affected content and unfinished work within the task.

| Item | Required information |
| --- | --- |
| `MISSING_SPECIFICATION` | Necessary missing target information, effect, sources searched, reasons the researcher cannot supply it, affected tasks, and required user input. |
| `LITERATURE_CONFLICT` | Exact conflicting claims and locations, hypotheses, quantifiers, notation, versions, affected dependencies, completed checks, and open questions. |

Distinguish open items from mathematical results. Record contradictory hypotheses explicitly. A proof gap alone does not show missing target information.
For missing target information, identify the unknowns. Stop only work that depends on them.
If admitted sources conflict under identical conditions, suspend disputed support and affected dependencies under `evidence.md`.

The controller manages availability under `publication.md`. For new mathematical decisions, assign a fixed pair within the remaining budget.
If an admitted literature counterexample directly disproves the target, record `DISPROVED` for that target. Do not classify it as an unresolved source conflict.

The researcher reports fact versions or locations of entries for publication. State conclusions and conditions that affect the target. Identify possible direct proofs or disproofs. Include the method and main obstacles for each route.
Before use or publication, the controller reads each applicable admission record, theorem statement, and conditions in full. Check necessary source locations.

For a possible solution or conflict, read the full applicable original text and evidence of correspondence to the target. Messages can point to records. They cannot replace this check.
