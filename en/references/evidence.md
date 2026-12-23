# Mathematical evidence

Version: 2.0.4

These rules apply to researchers in rounds and paper tasks and to all workers and verifiers. Stay within permitted access.
For selection and route reviews, researchers use these rules only to read, check, or cite facts. The controller applies them to evidence and graph management.
Before use as a premise, check admission scope, current support availability, and permission for this task separately.

## Facts, supports, and fixed evidence

| Object | Example | What to check |
| --- | --- | --- |
| Fact | `F0042@r1` | Exact claim at this revision, including definitions, hypotheses, quantifiers, notation, parameter ranges, and conclusion. |
| Support | `S0017@r1` | One source or proof that establishes this fact revision. Check the admission procedure, verdict, actual dependencies, and evidence location. |
| Fixed evidence | Specified version and passage of source `L001`, or fixed submission `R003P01/v02` and its verifier's verdict | In the source task, check the actual passage or argument and its admission evidence. |
| Graph version | `G0008` | The publication manifest gives exact fact and support versions, availability, and reasons. |

A claim can have several supports. Trace each one to its own evidence.
An existing proof can establish the claim without validating another argument. A new proof of a known fact still requires admission through `DERIVED`.
Cite submission, fact, support, and graph versions separately. Drafts, latest copies, and paths to `HEAD.yaml` alone are insufficient as fixed evidence.

## Read the fact graph

1. Check permitted graphs, material, and cutoff. Fix one graph version per query.
2. Use the matching `index.jsonl` to find candidates. You can filter by identifier, topic, availability, source task, or graph version.
  Use the index only for searches. If missing or obsolete, consult the permitted fixed manifest directly. Only a controller with maintenance authority can rebuild the index.
3. Read each selected fact's full statement and admission evidence. A summary cannot replace definitions, hypotheses, quantifiers, or scope.
4. Read the necessary supports, dependencies, and original evidence. Return exact version references for dependency, reverse dependency, or history queries.
5. Check availability, disputes, and permissions. For historical reconstruction, use the status in that graph. For new use of an earlier result, also check current status and restrictions.

In ordinary research, read only necessary records. Before use of a handoff result, read any remaining required entries.
Complete these checks before you declare success, skip a problem, or end a sequence early.

For a paper inventory, examine all directory entries in scope in batches. Record coverage, remaining entries, and the next position for each batch.
If entries alone are insufficient, read complete records before selection. Truncated output or top matches cannot establish completeness.
Scripts can follow all references without returning full texts to the model. No specific query tool or installation path is necessary.

## Premises and citations

For existing premises, select admitted graph facts with applicable support and current permission.
Check each original hypothesis against the present object. Cite exact definition and dependency versions.
Record basic logic and project conventions. Individual arithmetic steps need no separate facts. Do not treat model memory, proposed routes, handoff summaries, or unaccepted drafts as established premises.

| Use | Citation and check |
| --- | --- |
| Theorem statement only | Cite the fact version. Check applicability and available support. Keep quantifier order, parameter ranges, uniformity, and dependencies of constants. |
| Specific proof, construction, or method, including a contribution claim | Also cite the support version or fixed proof version. Check the actual steps in use. |
| Alternative support | Record the exact version and explain why it suffices. The verifier checks the version and its use. |
| Local lemma in one complete submission | The worker can prove and use the lemma in that submission. Other pairs can list it as an open target. Authorized pairs can use it as an existing premise only after admission, duplicate checks, and publication. |
| From `L ⇒ T` to `T` | Also establish `L`. For an existing `L`, supply admitted, available support that meets task restrictions. |

Circular dependencies cannot establish a proof. Joint induction requires admission of the complete joint argument.
If the current path returns to the same unestablished basis, stop that path. Identify the support and gap. Reuse applicable checks of common evidence across paths. Check conditions at each use separately.

For papers, record the correspondence between claims and proof branches under `manuscript.md`.

## Dependency checks and restrictions

Identify the restricted object, scope, effective time, indirect dependencies, and permission for an independent proof.
Follow the selected support's actual dependencies. Do not combine the dependencies of alternative supports as common premises.

| Restriction | Action |
| --- | --- |
| Conclusion | Do not cite it within the restricted scope, even with a different proof. |
| Proof or method | Specify the actual support version. You can select permitted independent support. Verify that the argument avoids the restricted proof or method. |
| Indirect dependencies | Specify the selected support version. Trace its dependencies to the necessary fixed proofs and sources. Missing records cannot establish independence. |
| Step under examination | Exclude direct and indirect reliance on that step. Neither an earlier verdict nor another proof replaces the specified check. |
| Contributed material | Trace the entry identifier, original version, author, and basis for use. The controller checks permissions under `materials.md`. Each role observes authorization, attribution, closure, and withdrawal requirements. |

If a fact or proof uses contributed material, keep a traceable source. The researcher uses a fixed source record. The worker uses the formal submission. Give the entry identifier, original version, author, basis for permitted use, and exact location. Distinguish the author, person who checked the work, and any separate supplier.

The verifier checks attribution, permission, and actual dependencies within scope. Evidence references in the support must lead to the fixed record. Ask the controller for missing permitted details. Do not browse restricted originals, complete usage records, or other roles' material.

For example, `A` has support `S1` that depends on `C` and support `S2` that depends only on `D`. If the task excludes `C`, independent, valid, permitted support `S2` still permits citation of `A`.
For a claim of independence, the verifier must check the derivation that establishes it. Without verifiable dependencies, do not conclude that the support meets the restriction.

## Doubts and alternative evidence

For a possible proof gap or conflicting accepted sources under identical conditions, identify the fact, support, step, or premise.
Record the exact location in fixed evidence, the doubt, and possible effects. Subagents report to the controller.
A request for a check or a failed reproduction alone cannot establish a defect.

In a round or paper task, the controller assigns a formal check. The researcher checks originals and errata.
A fixed pair checks new arguments within scope and remaining budget. The controller uses formal records to manage availability under `publication.md`.

If doubts can change a conclusion, extend restrictions along actual direct and indirect dependencies.
Until resolution, do not rely solely on the disputed support within the affected scope. This limit covers new premises, claims of success, early termination of a sequence, and complete paper delivery.
For conflicting admitted sources under identical conditions, stop using disputed supports and affected dependencies. You can still use unaffected independent evidence with permission.

Use valid permitted independent support or prove the conclusion separately. You can also state the disputed claim as an explicit hypothesis.
For example, if the only support for `A` needs a check, the verifier can admit `A ⇒ B` from a complete argument. An unconditional proof of `B` still needs other usable evidence.

Without applicable support, stop using the result. A finding that the claim is false requires evidence. Even with another proof, complete the requested check under `proof-check.md`.

## Restricted evidence

Check access, use as a premise, and disclosure to the recipient separately. A graph entry or permission to inspect an earlier submission grants no other rights.
Apply restrictions to indexes, dependency queries, source records, messages, and tool output. For mixed records, the controller supplies permitted parts and fixed locations.
Each new subagent or replacement checks permitted records in a fresh context. Do not transfer a predecessor's session or bypass isolation with summaries.

In a redo, specify permitted support or fixed evidence for each item. Researchers use their authorized scope. Pair members use their `TASK.md`. A common fact identifier never permits access to an isolated proof.
The graph is read-only during problem selection, route review, progress summaries, and separate register updates.

If doubts arise in these four contexts, report the location, impact, and pending checks in permitted records or replies. Do not initiate mathematical reviews, change graph records, or rebuild indexes in response.
