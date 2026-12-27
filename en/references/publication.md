# Publication of the project fact graph

Version: 2.1.1

Only the controller can manage the shared fact graph. Before publication or a change of availability, check the evidence under `evidence.md`.
Check for duplicates individually or in batches in every round and paper task. You can start checks and publication as soon as the evidence and admission records are fixed. You need not wait for other work to end.

## Graph structure and versions

Rounds and papers share `fact_graph/` at the project root. Resolve the paths below from that directory.
Assign stable fact and support identifiers in sequence across the project. For a revision, keep the identifier and assign a revision number.
Use unique graph identifiers from one sequence for rounds and papers. Update shared records and publish versions in sequence.

| Record | Required contents |
| --- | --- |
| `HEAD.yaml` | Current `graph_id` and `graph_path` to the manifest. |
| `facts/F0042/r1.json` | Fact identifier, revision, logical type, complete statement, definitions, quantifiers, hypotheses, notation, parameter ranges, and scope. |
| `supports/S0017/r1.json` | Support identifier and revision, exact target fact version, admission procedure and verdict, dependencies, evidence paths, responsible role, and source task. |
| `graphs/G0008.json` | Graph identifier, publication time, parent graph, reason, all cumulative fact and support references, availability, and reasons. |
| `index.jsonl` | One search record per line. Include source graph, fact identifier and revision, name, topic, key conditions, availability, and path. |

Keep published facts, supports, and manifests unchanged. A manifest can include several revisions of one fact.
Keep all exact dependencies and statuses, including withdrawn or invalid entries, identifiers, and reasons.
A complete graph consists of its manifest and referenced records. Keep original evidence in the source task. Do not duplicate the mathematics in the manifest.

Point `CURRENT.yaml.current_fact_head` only to `fact_graph/HEAD.yaml` at the project root. Set the path after the target exists.
Do not store a second current graph identifier in `CURRENT.yaml`. Record fixed input and output graphs in `ROUND.yaml` for a round or `PAPER.md` for a paper.
Do not overwrite the current graph with a handoff graph or historical redo input.

## Check each admission

Fix the exact statement and admission evidence of each result first. Read the complete formal record. Check conditions, scope, support, actual dependencies, and necessary evidence.
In a redo, only then access the corresponding isolated material for duplicate checks.

| Procedure | Records the controller checks |
| --- | --- |
| `LITERATURE` | Under `literature.md`, check the researcher's full admission, fixed source version, exact location, conditions, and notation changes. For a possible solution or conflict, read the full applicable passage and evidence of correspondence with the target. |
| `DERIVED` | Check the worker's fixed submission and the pair verifier's formal verdict for that version. Confirm each accepted claim, proof, additional hypothesis, dependency, and extent of target coverage. |

Faithful extracts qualify directly for `LITERATURE`. Generalizations, equivalence checks, and proofs that require new derivations need `DERIVED`.
For contributed evidence, trace support references to the fixed source or formal submission. Check entry identifier, version, original author, basis for use, and actual duties. Return omissions to the responsible role.

Record the overall verdict, local mathematical admissions, mathematical result, and delivery status separately.
You can publish explicitly accepted local lemmas after `REWORK` or `INCOMPLETE`. `ACCEPT` covers only the work actually checked and accepted.
Acceptance of a report that identifies a gap does not refute the claim. Keep items without admission evidence open.

## Duplicate checks, reuse, and revisions

Read the current manifest from `fact_graph/HEAD.yaml`. Find candidates under `evidence.md`. For an absent or obsolete index, rebuild it or consult the manifest directly.
Compare each result with the current graph and other results in its batch. Similar names, text, or methods only identify candidates.

Compare full statements, definitions, hypotheses, quantifiers, scope, and conclusions. Before support reuse, also check fixed proofs or sources, actual dependencies, and reviews.

| Comparison | Graph action |
| --- | --- |
| Same statement and same usable fixed evidence | Reuse the fact and support versions. Keep this task's source or submission and review records. Record reproduction separately. |
| Same statement with another admitted proof or source | Keep the fact version. Add support with its own source and actual dependencies. New wording or a submission number alone cannot establish a new proof. |
| Correction to evidence or dependencies of one proof | Create a support revision. Keep the old version. |
| Correction to a statement, definition, or hypothesis | Create a fact revision. Register support specifically for that revision after a decision on applicability. |
| Distinct claims that permit separate citation | Register separate facts. For example, stronger and weaker conclusions can have separate entries. |
| Claim absent from the current graph | Create only one fact for that claim in the batch. Register each distinct admitted support once. |
| Only availability changes, for example withdrawal of a support | Keep fact and support versions. Publish a new manifest with scope and reasons. |
| Complete reuse without status changes | Keep the current graph. Draft edits and rejected candidates also require no new graph. |

Each support must identify the exact fact version it proves. An applicability decision can cite a fixed earlier proof without a copy. Never transfer proofs or replace dependencies automatically.
The controller checks only identities, versions, and existing admission scope. If a new argument is necessary, assign a fixed pair under `DERIVED`. This includes equivalence, implication, relations between proofs, and applicability.

Use remaining pairs and formal submissions in the round or paper task. For insufficient budget or an unchecked relation, keep separate exact admissions and evidence. Record the unresolved relation.
Require evidence before you combine entries or reuse support. Do not increase the budget automatically.

## Publication order and interruptions

You can publish several admissions together. Each needs separate verifiable evidence. Update the graph pointer once and record one event per batch of changes.

1. Complete admission and duplicate checks. Record the task results, fixed evidence, and correspondence to new or existing records.
  On a repeated request, check existing mappings first. Register each fixed version once. Do not add evidence found during comparison to the premises of the original proof.
2. Check the current graph again before publication. If it changed after comparison, check affected entries against the new manifest.
3. Save new or revised facts and supports with their actual source tasks.
4. Write a complete manifest with the current graph at publication as its parent. Keep all other facts, supports, and dependencies. Give availability and reasons.
5. Check all references and versions. Update `HEAD.yaml` only after all necessary records exist.
6. Rebuild `index.jsonl` for this graph.
7. Check `audit/EVENTS.jsonl` in the source task. Record one event for the actual graph version.

For an initial graph, use this sequence during round setup. An initial graph has no parent and can contain no results. Save the required records and manifest before you set the pointer.
If the graph stays unchanged, skip the new graph and publication event. In publication or handoff records, identify the comparison graph and final output graph even if identical.

For new and reused literature entries, check the official fact identifiers and revisions against the original admissions. Notify the responsible researcher within permitted scope. Check the additions. Do not expose restricted supports. The controller must not write `RESEARCH.md` for the researcher.

Before a normal end, check remaining admissions for duplicates and publish necessary changes. Check the full output graph and `new_results_this_round` under `handoff.md`.
A redo also outputs the complete current graph. List independent results and actual evidence separately. Distinguish new claims, new support for existing claims, and reproductions.

A paper task publishes its admitted results directly without another research round. Keep admission and paper delivery status separate.

An interruption record cites the last complete publication. Do not use unpublished fragments as a new graph.

For read-only checks, report differences only. Identifier maintenance alone gives no authority to publish or resume integration.
For continuation of a round, check both conditions under `recovery.md`.
For a separate paper, require an explicit request to continue that task under `controller.md` and `paper.md`.

Check each result from the original batch before any authorized repair or publication.
Compare `HEAD.yaml`, fixed manifests, parent graphs, source tasks, formal admission records, index, and events.
An advanced pointer alone does not establish what happened to the batch.
Staged manifests, an index, or the presence or absence of an event cannot establish publication alone.

| Verified status | Action within maintenance or publication authority |
| --- | --- |
| Published graph still current | Repair a missing or obsolete index first. Check the event separately. Use publication evidence to add a missing event once. Do not rewrite the pointer or create another version. |
| Published graph with a later current graph | Keep the current pointer and index. Add only a missing historical event, once, from verified evidence. |
| Reused | Complete only missing mappings. If all results were reused without publication, create no publication event. |
| Unpublished, including staged work when another task changed the pointer | Use the current graph at publication as the parent. Check affected entries, mappings, versions, and duplicates again. Reuse verified records. Publish only missing results. Never switch directly to an old staged manifest. |
| Uncertain | Defer disputed writes until you verify the status. Do not move the pointer back, test by publication, republish a version, or register it twice. |

Only the responsible role can add missing source mappings or literature identifiers within its authority. For stopped papers, apply the limits below.

For a stopped paper, maintenance authority must explicitly cover missing literature identifiers. Include only published or reused fact identifiers and revisions. The controller verifies the original admission, fixed version, confirmed mapping, and omissions. If complete, assign no work.

Otherwise the original researcher or a permitted replacement adds only missing entries to the original `RESEARCH.md`. The controller checks each addition. If authority, mappings, or required settings are uncertain, keep and report gaps. Do the same if no eligible researcher is available. Do not repeat searches, admissions, publication, or submission. Keep the budget and delivery status unchanged.

## Support status and dependent results

Check doubts and their scope under `evidence.md`. For each availability change, publish a new manifest with versions, scope, reasons, and evidence.
Keep historical graphs, original evidence, and verdicts. Distinguish mathematical defects, permission changes, and task-specific restrictions.

| Condition | Controller action |
| --- | --- |
| A specific doubt can change the conclusion | Mark the support, scope, and reason in the manifest. Trace actual direct and indirect effects. Apply restrictions immediately. |
| A formal check resolves the doubt | Cite the verdict. Remove only restrictions from this doubt. Keep other doubts and permission limits. |
| A formal check confirms a defect or conflict | Disable the affected support. Follow reverse dependencies to check each affected result and use. |
| Independent valid support establishes the same exact claim | Check and register or reuse it. Supply it within task permissions. Keep the original proof's doubts, defects, and specified checks separate. |
| A result loses all applicable valid support | Stop its use. Loss of support alone does not establish a refutation. |
| Withdrawal, closure, or permission change for contributed material | Check scope and effective point under `materials.md`. Apply current limits to affected supports and active tasks. Keep the mathematical verdict. In separate register work, update only permitted material records. |
| No check budget remains | Keep unresolved restrictions in the current graph. Record each doubt and next check in `final/FRONTIER.md` for a round or `PAPER.md` for a paper. |

For example, `A` has two supports, `S1` and `S2`. For `B`, support `S3` uses a construction from `S1`.
If `S1` has a defect, independent valid permitted support `S2` can still establish `A`. It cannot automatically replace the construction in `S3`.
If a later result uses only the conclusion of `A`, check whether alternative support establishes the exact necessary claim. Assign a fixed pair for any new argument.

Keep actual proof dependencies. A restriction on one proof for one task does not disable that proof across the project.

## Share results and isolate redo evidence

Other authorized pairs in the task can use a result after admission, duplicate checks, and publication.
Specify the exact fact version and permitted support or fixed evidence in the task record. Supply permitted material under `pair.md`.
Keep the original source for reused support. Record how this task's independent source or derivation corresponds to it. Comparison does not extend pair access.

| Redo record | Permitted use |
| --- | --- |
| Historical input graph | Use only selected evidence from this graph that remains available. Check dependencies in the same manifest. List permitted support versions or fixed evidence for each item in `TASK.md`. Do not add later proofs to the initial evidence. |
| Current graph at publication | The controller checks current availability and permissions. Compare isolated results for duplicates only after you fix each independent result. Publish against the current graph. Do not give independent pairs the entire current graph. |
| Independent result from permitted inputs in this round | After admission, duplicate checks, and publication, supply permitted proofs or sources to other independent pairs. Exclude restricted earlier proofs even with the same fact identifier. |

For example, a redo starts from `G0008`. The current graph is `G0015`. The first pair proves a lemma independently. An earlier graph, `G0012`, already contains a different proof of the same lemma.

The controller fixes the new evidence and admission, reuses the fact identifier, and registers the new proof. The second pair can use the permitted new proof. Isolate the old proof and comparison results.

Record actual dependencies of duplicate checks and targeted checks of old drafts. You can use these findings to verify mappings, update support status, and publish changes.
Withhold old submissions, conclusions from isolated material, and information that reveals comparisons from active independent roles.
Disclose only permitted limits. Keep the evidence that each pair actually used. Use `redo.md` for comparison timing and `handoff.md` for the handoff of independent results.

## Migration and export

Keep old snapshots and handoffs as fixed evidence. Separate claims, supports, and graph status before checks of identity and version conflicts.
For a change only to support or availability, keep the claim version. Preserve identifiers, revisions, dependencies, status, and sources.

Map each old graph to its new manifest. Store identical versions once. Record mathematical conflicts. Do not invent missing admissions or dependencies.
Before the switch, resolve identity conflicts that affect historical references. Check the current graph for completeness and historical graphs for reproducibility.

For an independent package, specify scope, fixed source graph, path base, exact external versions, and access limits.
Include the manifest, dependency records, and necessary local evidence. Handoff references alone are insufficient. Keep project-relative paths. You can omit or rebuild the index.

| Export scope | Contents |
| --- | --- |
| One complete graph | Manifest and all referenced fact and support records. |
| Full history | All published graph versions and their referenced records. |
| Paper subgraph | Publish the paper task's admitted results first. Under `paper-export.md`, start from the output graph in `PAPER.md`. Follow selected branches of reviewed claims. |

Keep exports read-only. Respect recipient permissions. Identify partial exports. For new uses or recipients, check availability and permissions again.
