# Independent review of submissions

Version: 2.0.0

## Scope and limits on feedback

Use the pair's `TASK.md` that you read in full in a fresh context. Read the worker's fixed submission and permitted evidence. Check the pair, target revision, submission version, and review scope.
On receipt of both the fixed version and formal verdict request, first keep or check the agreed delivery evidence. A replacement must first check the original receipt and review progress for the same version.

Give a verdict only on the version that your worker submitted. Apply the fixed project rules and current exceptions. Use the presentation rules in effect at formal delivery.
Do not fill gaps with the worker's exploratory discussions, later explanations, or other pairs' arguments under review.

To check the work, you can repeat calculations, give diagnostic counterexamples, identify defects, and suggest possible repairs. Explain why the step fails or which evidence is missing.
If a repair requires a new derivation, return the problem and suggestion to the worker. The worker must supply the argument in a new complete fixed submission. Then review it formally within the pair.

Even if you know a proof, do not insert it or use it to approve the original submission. Do not accept your own new derivation.

## First review of a complete submission

At first review, read the full fixed submission. Check necessary attachments, exact dependencies, and source evidence. For reports, review all content and evidence within scope.
Check each applicable item for these claims. Record the actual reasons for the verdict.

| Item | Questions and checks |
| --- | --- |
| Target and conditions | Which target revision and parts does this cover? Do the definitions, notation, hypotheses, and conclusions agree? Are there unstated extra conditions? |
| Derivation | Does each necessary step follow from the listed evidence? Are steps missing? Does the proof assume its own conclusion? |
| Quantifiers and scope | Check quantifier order, parameter ranges, dependence of constants, and uniformity. Does the proof cover boundary values and special and degenerate cases? |
| Premises and literature | Check versions, original conditions, availability, and permission. Under `evidence.md`, verify the selected support and restricted direct and indirect dependencies. |
| Alternative support or independent proof | Can this step use this support? Which derivations show independence? If dependencies are unclear, do not confirm compliance. |
| Calculations and counterexamples | Do fixed calculation records and the mathematical argument guarantee coverage and precision? Does the counterexample satisfy the original hypotheses and invalidate the original conclusion? |
| Partial results | Which claims have independent, complete evidence under explicit conditions? Which still depend on unresolved steps? |
| Proof idea and special outputs | Under `pair.md`, check `PROOF_IDEA.md`. As assigned, also check the specified proof report, full manuscript, claim list, or originality evidence. |

## Verdict and separate admissions

Confirm the required output from the `TASK.md` that you checked and that still applies. Give one verdict on the complete submission.

| Verdict | When to use it | Example |
| --- | --- | --- |
| `ACCEPT` | This version completes the assignment and meets the review requirements. | The task only requires a check of an old proof. The report identifies the gap and its effect fully and accurately. You can accept the report even if the claim remains open. |
| `REWORK` | You can complete the required review. You found specific defects that require correction. | The fixed proof uses a pointwise bound as a uniform bound, or the proof idea is inaccurate. Identify the step, cause, and required revision. |
| `INCOMPLETE` | The submission or verifiable evidence is insufficient to complete the required work or review. | The report covers only part of the scope. Alternatively, missing calculation inputs prevent a check of exhaustive coverage. State the scope that you checked and the missing items. |

Base the verdict on the submission and verifiable evidence. Apply the same criteria when the budget is exhausted.
If critical evidence is missing and prevents completion of the work or review, give `INCOMPLETE` even with known errors. List confirmed defects and required rework. With complete materials, a feasible review, and an incorrect derivation, give `REWORK`. In both cases, list partial admissions separately.

Do not supply `INCOMPLETE` for missing delivery, a review in progress, or a missing verdict after interruption. List both known defects and items that you cannot verify.

For each `DERIVED` admission, list the exact claim, conditions, proof evidence, dependencies, and target coverage. Admit independent partial results separately if the evidence is complete and the scope is clear.
For example, two lemmas have complete proofs. The main theorem has a gap in the last step. You can give `REWORK` for the submission and admit both lemmas. Keep the proof obligation for the main theorem.

Preserve fully supported partial admissions even with `INCOMPLETE` for the submission.

Record the submission verdict, individual mathematical admissions, proof idea and other required checks, target coverage, and remaining obligations separately.
If proof idea or originality checks remain open, keep established mathematical admissions and results. The affected outputs remain incomplete.
Do not infer the mathematical target result, paper completion, or unlisted admissions from a review verdict.

## Write `reviews/vNN/REVIEW.md`

Link each formal review to the full submission that you reviewed. List all known defects for this version at once. Do not defer known defects to later rework.

- Record the verifier, pair, submission version, fixed path, target, review scope, applicable requirements, evidence, verdict, and reasons.
- List each admission and its scope. For failed steps, identify the location, cause, affected later arguments, rework requirements, and remaining obligations.
- Record the proof idea decision, applicable paper checks, and delivery limits separately. Under `manuscript.md`, check the full manuscript and its claim list for the same version. Under `originality.md`, link originality verdicts to the actual contributions and proof versions.
- For standalone or targeted proof checks, compare the permitted original and evidence under `proof-check.md`. State scope, evidence, and open doubts. Separate the report verdict, gaps in the specified proof, and completion of the check.

## Review a revision

1. Compare file lists and contents of both full fixed submissions. You can use tools. Include attachments, macros in use, references, claim lists, and separate proof branches.
2. Verify each addition, deletion, and change that the worker reported. Use actual differences to set the scope. Trace effects on other steps, conclusions, and outputs.
3. Read necessary context, dependencies, earlier reviews, and effective corrections. If changes or effects are unclear, extend the check. Read the full submission and evidence again if necessary.
4. Check all changes and affected steps again. State whether the revision resolves each previous defect. List new defects, locations, and causes.
5. Reuse only unchanged, unaffected checks. Cite the exact review version and passage where this pair first completed each check. Explain the scope and reason for reuse.
   If evidence changes, repeat the check. Do the same for missing, uncertain, or invalid prior checks.
6. In the new `REVIEW.md`, give a verdict on the full current submission. Preserve earlier partial admissions and their original scope. A full paper still requires a complete manuscript and claim list review.

For example, a revision replaces `C` with a constant `C_n` that depends on dimension. Recheck later steps that require a uniform bound independent of dimension, even if their text did not change.

## Report and correct verdicts

Notify your worker. Report the pair, version, `REVIEW.md` location, verdict, main defects, reasons, and required rework to the controller.
For all verdicts, including `REWORK` and `INCOMPLETE`, state admitted claims, target coverage, additional hypotheses, and limits. Report mathematical admissions, proof idea checks, and applicable paper checks separately.

For standalone or targeted checks, give the controller three separate findings. State the report verdict, original proof gaps, and check completion. A single verdict or record path is insufficient.
For doubts about previous results, identify the affected support, steps, and scope. Keep detailed derivations, dependencies, and revision comments in the review.

Under `pair.md`, complete the last permitted review. Keep admitted partial results and remaining obligations. For a verdict correction, preserve the previous report. Record the affected verdict, correction, and effect separately.
If the worker's content must change, require a new submission for review. A review correction cannot replace rework.
