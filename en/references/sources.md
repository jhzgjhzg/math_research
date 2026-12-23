# Literature sources

Version: 2.0.4

These rules apply to researchers in research rounds, paper tasks, and problem selection. They also apply to researchers who search the literature or verify original sources during a route review.
Paper originality pairs use these source rules. `originality.md` specifies the depth and criteria for contribution checks. The controller uses these rules to find and verify original sources.

For existing facts, ordinary pairs check necessary evidence under `evidence.md`. For missing external facts, ask the researcher through the controller.

## Search scope and methods

First identify the claim, definition, method, or obstacle to check. Obey the user's time, material, and access limits.
As necessary, find earlier results, proofs, scope limits, counterexamples, open problems, later solutions, revisions, and corrections.
Select search methods for the question. For possible overlap, check early and recent work. Cross-check aliases, alternative terms, notation, special cases, possible equivalents, more general theorems, and known proof methods.

- Mathematical indexes, such as zbMATH Open or accessible MathSciNet.
- Preprints and updates, such as arXiv, author pages, revisions, and corrections.
- Targeted web searches and directly relevant citation paths, including books and notes.

Follow only citations that could change the decision. Set stop conditions first. For example, stop after you find the original source and confirm coverage. You can also stop when no direct lead can change the decision. Keep a gap for unverified critical text.

You need not use every platform. If access fails, try other applicable sources. Record limits and effects. Read key original sources. Compare exact statements and proof locations. Search summaries and text similarity checks cannot replace mathematical comparison.

For problem selection, use these methods for evidence that could change the recommendation. For ordinary research, search as necessary. Main paper contributions have additional mandatory coverage and decision criteria. Do not apply the full contribution check to problem selection or every ordinary premise.

## Check original sources

1. Check the version that you read, later revisions, and errata. Use search summaries, unverified accounts, and text similarity only as leads.
2. Read the original statement and necessary context. Check definitions, notation, local assumptions, quantifiers, parameter ranges, and conclusions.
3. Identify the section, page, theorem number, or passage. For proven claims, record the proof location or the proof source that the text cites.
4. Distinguish definitions, local assumptions, theorems, conjectures, and experimental observations. A definition alone needs no proof location. Associated existence, uniqueness, or equivalence claims still require evidence.
5. If you cannot verify the original or critical conditions, identify missing material and affected decisions. Keep useful leads. Do not admit the full theorem on this basis.

## Record and reuse source versions

| Item | Required record |
| --- | --- |
| Identity | Source identifier, for example `L001`, title, authors, year, and link or document identifier. Independent problem selection drafts can use personal temporary identifiers. |
| Version and search | Version read, search date and time, and access limits. As required, record search scope, terms, cutoff date, and inaccessible sources. |
| Original and location | Give the actual PDF path or other location if available. For each result, identify the exact passage and necessary proof location in that version. |

Record each source revision separately. Keep all search dates. Reuse the identifier and original for the same version, including material from problem selection.
For human sources, the researcher records the entry identifier, version, original author, basis for permitted use, source, and review assignments. Fix this record for citation in support records.

Save only files that you obtained and can keep. Do not create placeholder PDFs. Before reuse, check the current target, version, and original conditions.

A citation in a problem selection report cannot establish a claim. During independent work, do not use shared source records to access isolated materials. Each temporary identifier applies only to its personal record. At consolidation, the controller assigns formal references by source identity and version.

## Source records by task

| Task | Location and permitted use |
| --- | --- |
| Literature research in rounds and paper tasks | Record sources in the task's `research_papers/SOURCES.yaml`. Record results in use in `research_papers/RESEARCH.md`. The researcher admits literature facts under `literature.md`. |
| Problem selection | Record sources independently in each `researchers/RESEARCHERNN.md`. After all independent drafts are on file, the controller consolidates sources in the selection's `research_papers/SOURCES.yaml`. Permit comparison under `selection.md`. |
| Route review | In your review, record the question, authors, title, exact location, and original conditions. Compare them with this problem. List new results as leads and new deductions as proposals for review. |
| Paper originality check | Cite sources in the pair's fixed submission and review for this round or paper task. Keep search and comparison evidence. Under `originality.md`, record contributions and applicable proof versions. For new derivations, the worker submits the proof. The pair's verifier reviews it. |

Problem selection and route review prohibit mathematical admission. Their requirements for independent drafts and reports after comparison apply even without a literature search.

## Specified papers and search limits

List, scan, or read `additional_papers/` only for material that the user specifies. Do not monitor it routinely. Do not scan it incidentally at startup, continuation, or recovery.
Preserve original paths and filenames. Papers can stay in place. For rounds and paper tasks, record actual use in `SOURCES.yaml` and `RESEARCH.md`.

For problem selection, record versions and use under `selection.md`. Later reuse of admitted facts requires no new directory scan.

If a search finds no match, describe actual directions, scope, obstacles, and access limits. A negative search alone proves neither absence of literature nor global originality.
