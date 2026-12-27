# Paper subgraph for delivery

Version: 2.1.1

The controller assembles only authorized material under the manuscript verdict. Responsible pairs decide mathematical correspondence, proof coverage, and contributions. For a subgraph or package check alone, use the specified delivery version. Report only differences, omissions, and evidence access limits. Do not supply files, change status, request review, publish graphs, or restart paper work.

## Source graph and selected branches

Use the fixed output graph in `PAPER.md` as the source for the read-only paper subgraph.
Publish results admitted during the paper task before you assemble the subgraph.
Start from targets in the reviewed claim list. Follow only selected support and dependencies for each branch.

For each selected record, keep its ID, revision, source, availability in that graph, and evidence location.
Cite fixed statements, proofs, source details, and review verdicts at their original locations in the permitted records.
Keep the actual premises of each branch and the conditions for each use.

Store each shared record once. Keep each branch's reference to it.
The `fact_subgraph/` directory can use paths such as `facts/F0042/r1.json`, `supports/S0017/r1.json`, and `evidence/`.

Take data by target, part, branch, and use location from the reviewed `src/CLAIMS.yaml`. Keep `selected_by: paper` for proofs that the manuscript specifies.
For a theorem without a specified proof, you can select currently permitted valid support for traceability. Record `selected_by: export`. Do not replace a proof that the final manuscript specifies.

## Trace dependencies and detect cycles

Use exact fact and support versions from the fixed graph. Process necessary premises by branch. Include each record once. For each target and use location, keep references, conditions, and applicable gaps.

Check fact revisions, alternative proofs, and permissions for different recipients separately. Reuse applicable checks for shared evidence. Keep the parameters and applicability checks for this use.

If a branch returns to the same unverified dependency, stop traversal of that cycle. Record the gap and affected paths. Joint induction requires a complete admitted argument. Use of a verified lemma in different branches does not create a cycle.

For literature, `use_role: citation_only` applies only at the reviewed location. You can stop at the cited theorem statement without its original proof. Keep version, original location, and applicable conditions. Preserve this paper's verification of conditions, substitutions, and proof of subsequent stronger results.

Without project dependencies, distinguish verified absence from pending checks. For evidence checks, read only fixed records. Rule filenames in those records do not start procedures.

## Example of a delivery manifest

Use target, part, and branch IDs in `fact_subgraph/MANIFEST.yaml` to select entries from the reviewed `src/CLAIMS.yaml`.
Read the text locations, definitions, assumptions, mappings, and proof branches from the claim list.
For separate branch files, follow the fixed references in the claim list.
You do not need to copy these details into the manifest.
Link each addition for this delivery to the affected target, branch, and use.

This example continues the reviewed parts `comparison.i` and `comparison.ii`. Both `b1` and `b2` cite `F0042@r1`. The latter branch uses it at `u1`. Resolve relative paths from the fixed delivery package root.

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

## Independent archive and restricted delivery

For an independent package, include the subgraph manifest, necessary fixed sources, and reviewed claim list.
If selected branches have separate files, include them. Include original fact and support records and necessary local evidence.
For a partial delivery, keep the permitted entries, their fixed sources, and all necessary dependencies.
For restricted access or use, distinguish use rights from recipient access to evidence as specified below.
For external evidence, you can cite a fixed version that the recipient has permission to read.

Identify the source graph, for example `G0008`. Its full manifest also lists results outside the paper.
If you have permission to disclose the full source manifest, you may include or cite it.
If permission covers only selected entries, supply an extract with its scope, graph identifier, and recorded states.
Keep the original manifest in the project. Only the selected branches determine which records enter the package.

State the base directory for each relative path. Replace author-specific paths, changeable drafts, and `HEAD` with fixed references.
For attribution and use of contributed materials, follow `materials.md`.
Disclose identifiers, contents, and gap details only as permitted for this recipient.
Use the fixed graph to reconstruct this delivery. For new use or delivery to another recipient, check current availability and permissions.

## Checks at the delivery location

For delivery, assemble `fact_subgraph/MANIFEST.yaml` from reviewed source and claim list. For an old package check alone, open the existing manifest, `out/BUILD.yaml`, and available fixed references at that delivery location. Check each item below. Report a missing manifest. Do not substitute a later version. In both cases, use the fixed source graph for that delivery.

Keep the correspondence between the sources, claim list, evidence, and review verdict for each delivery.
Use a fixed revision or snapshot. Add a content digest if necessary to check identity.

The main pair decides mathematical meaning and proof coverage. The controller checks the package against that verdict.
If the package includes an export tool, check that it reads the delivered format and resolves references between files.

| Check | What the controller must confirm |
| --- | --- |
| Versions | The manifest and `out/BUILD.yaml` identify the fixed sources used to build the final PDF. From the delivery location, open these sources, the reviewed list, and the permitted graph manifest or extract. Open each reference marked readable. |
| Coverage | Each target in scope has a manuscript location and its branches or known gaps. A program must be able to export any one target by its identifier. Include its exact statement, conventions, selected support, dependencies, and gaps. Trace each internal fact back to at least one target. |
| Meaning | The package preserves the reviewed definitions, quantifiers, hypothesis scopes, and conclusions for each part. Each change of mathematical form refers to the reviewed mapping and its justification. |
| Evidence | Trace each selected support to its branch, dependencies, and fixed evidence or permitted access notice. For each use, locate the applicable part, substitutions, condition checks, and deductions. Check each citation marker against the cited theorem and its application. Check the coverage of each specified proof or construction. |
| Results | Check that the manifest identifies targets with complete project evidence. At delivery, list all such targets. Identify those with external results and those with gaps. Categories can overlap. For main theorem gaps, identify affected parts and dependency paths. |

## Repairs and scope of delivery

The following repairs and updates apply only to authorized delivery work. For read-only checks, report differences and stop.

If a readable file is missing or a path is wrong, supply the same fixed evidence or repair its path.
Open the reference again from the delivery location before you report the evidence as accessible.

If the paper may use a reviewed proof, check whether the recipient may read it.
If access is restricted, mark that gap on the affected branch.
You may deliver the other complete branches within the applicable permissions.
If the paper cannot use the proof or a restricted premise publicly, revise the manuscript or use independent, permitted support.
Submit the affected mathematical content to the main pair again.

If the evidence covers only part of a claim that the manuscript calls proved, record the missing argument.
You can deliver branches with their actual coverage. For a complete paper, supply the proof, narrow the claim, or mark it open.
The main pair reviews the change within its remaining budget. Without the required verdict, mark only the proposed version incomplete in `PAPER.md`.

In `PAPER.md`, record each version's delivery status with its complete manuscript verdict.
Preserve the previous package before you update files with the same names.
Change the current delivery reference only after all required reviews and delivery checks pass.
The manifest reports coverage and gaps for this recipient. The downstream Lean project records its own verification results.
It manages declaration names, mathlib matches, modules, work assignments, auxiliary lemmas, and build repairs.
