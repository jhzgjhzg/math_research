# Manuscript review and compilation

Version: 2.1.0

These rules cover full manuscripts in research rounds and separate paper tasks. The manuscript worker is responsible for the text and mathematical correspondence. The pair's verifier gives a verdict on that complete version. The controller compiles and delivers according to the verdict.
In separate paper tasks, presentation and delivery pairs use only language, revision effects, fixed versions, and consistency within scope. Manuscript review in a round gives no automatic separate paper task, paper budget, or subgraph delivery.

## Fixed manuscript, claims, and review scope

For a requested paper, use `src/main.tex`, `references.bib`, and `CLAIMS.yaml`.
Map paper labels to exact fact versions and proof locations in `CLAIMS.yaml`.
For new proof or method claims, also identify the actual support or fixed proof version.
Keep open claims clearly identified as open.

For delivery as a completed paper, assign the complete manuscript to a fixed worker and verifier.
This applies to papers from one round and papers from several rounds.
The controller can arrange existing text and compile the paper. Give new mathematical arguments to a pair for admission.
For integration across rounds, use the full separate paper task procedure.
Use the default `amsart` format and mathematical language rules below.

1. Have the responsible worker submit the exact, fixed, complete manuscript to its verifier.
2. Have that verifier check the definitions, notation, hypotheses, cross-references, links between arguments, and contribution claims throughout the manuscript.
   Complete the other checks that apply to this paper. Record the verdict for this exact manuscript.
3. After acceptance, build the final PDF from the reviewed fixed sources. Check that the PDF matches those sources.

When a `PAPER` task requires a complete paper, the main worker submits `src/CLAIMS.yaml` with all TeX sources.
Keep them in the same fixed submission.
For rework, the manuscript worker copies the previous fixed source, claim list, and necessary attachments to the draft area.
Include all source files, the bibliography, and the macros, notation, and conventions that affect meaning.

For each part, record the hypotheses, selected facts and support, and the basis for the mapping.
You can cite fixed records for these details.
If they omit the application, explain it in the claim list or cite the exact steps in the fixed proof.
For branches in other files, include a fixed copy or version reference for their mathematical content.

In this review, the main verifier checks each mapping against the manuscript and the admitted evidence.
Check which conclusion, proof, or construction the evidence covers. Cite the fixed claim list in the review verdict.
The complete manuscript requires review even when the user selects only some targets for export.

If an admitted result still needs a graph identifier, cite its fixed admission evidence in the submission.
After publication, the controller checks the assigned identifier against that same evidence.
For delivery, the controller uses the sources and claim list from the same approved submission.
If the delivery needs copies, copy those files directly.

Within a research round, use a suitable existing pair or an available pair slot.
Charge the manuscript and formal repairs to that pair's remaining submissions in its own task.

For originality or priority checks in a round, the controller first checks round limits, applicable cumulative limits, and reserves. Explicitly assign the originality check to a suitable fixed worker and verifier. Use an existing pair or a remaining slot. Record scope in the pair's `TASK.md`. Manuscript review cannot replace the originality verdict.

An existing `PAPER` task uses its own pairs and budget. Keep round and paper budgets separate.
If the budget is insufficient or a required review remains open, record incomplete paper delivery. Keep admitted mathematical results.

Without authorization, capacity, or evidence for originality checks, make no unverified claims. After removal or adjustment, apply the revision review rules. Do not deliver a finished paper with required core contribution checks incomplete.

A research round can retain a partial manuscript or PDF. Record the completed work, actual review scope, and outstanding checks.
Record paper delivery separately from the mathematical result. A partial manuscript alone does not start a `PAPER` task.

## Locate each target in the final text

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

## Check each proof branch and use

Start each supported branch at its exact fact and support versions.
Trace each support to its target, fixed proof, or source at each level. Check actual premises.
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

For shared facts, keep every use location and its conditions for individual checks at export.

## Citations, reformulations, and dependency gaps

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
The researcher admits faithful literature extracts through `LITERATURE`. Give new derivations to a fixed pair. Its verifier decides admission through `DERIVED`.

For an empty internal dependency list, state whether the check found no internal dependencies or the dependencies still need examination.
The first case can include an external theorem or a direct proof in the text.
Check for cycles. For joint induction, cite the complete admitted argument. For circular references alone, record the gap and its affected targets.

## Example of a claim list

In both YAML files, you can write short lists and simple mappings on one line.
Use separate lines for long statements, complex conditions, and nested mappings.
Keep full IDs, versions, scopes, and use markers. Leave fixed files intact.

In this example, the fixed manuscript and delivery package share a root. Resolve paths in both the claim list and subgraph manifest from that root. For independent archives, specify the base for each path.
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

Here `b1` uses the support that the final text specifies. In `b2`, `u1` cites only the theorem. Record later export choices in the delivery manifest. Do not attribute them to the manuscript.

## Paper format, language, and revisions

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
In the report and review, the presentation and delivery pair distinguishes wording changes from mathematical changes. Identify parts for manuscript pair review.

After changes to reviewed content, request a new formal verdict within the remaining budget.
Compilation of unchanged fixed sources does not use another submission.

A change to a part's mapping, hypothesis scope, selected support, or coverage by a cited theorem requires review.
This rule also applies when the TeX stays the same.
The main worker submits the revised claim list with the complete fixed manuscript to its assigned verifier.
The verifier checks affected branches and actual dependencies. Count formal submissions under `pair.md`.

Within delivery authorization, the controller can repair paths, supply omitted files, or add identifiers for the same fixed evidence.
For these repairs, check the reference again without a new submission.

Repair paths to the same fixed evidence only in delivery references. Do not revise the original fixed submission. First send changes to mathematical meaning, proof coverage, or evidence selection to the manuscript pair for review.

## Compile and publish the PDF

For a separate paper revision, preserve the previous delivery under `paper.md` before you replace files with the same names.
For PDF publication, save `out/paper.pdf` and `out/BUILD.yaml`.
Record the build time, fixed source location, graph version, command, and necessary tools.
Keep separate source records for separate published versions.

Compile from accepted fixed source files. Check agreement between PDF and source. For separate paper delivery, take source and claim list from the same authorized submission. Both the build record and subgraph entry must locate that source version.

The presentation and delivery pair checks only the report's source version, build evidence, and actual PDF. State unchecked parts and obstacles. This gives no authority to approve the manuscript or publish the PDF.
