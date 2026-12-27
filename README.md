# Math Research

Version **2.1.1** · [简体中文](README_zh_cn.md)

Math Research helps you select research problems and study mathematical conjectures with Codex.
You can start with a field and a few requirements or give a specific claim.

In each round, the controller states the claim and its hypotheses, then assigns groups to investigate possible proofs or counterexamples.
For results drawn from the literature, the researcher checks each statement and its hypotheses against the original source.
A worker who proposes a new result submits the argument to its assigned verifier for review.

The project fact graph links accepted results from all rounds to their proofs or sources.
It records the dependencies of each argument.
At the end of a round, the handoff lists the questions that remain open.

## Set up a research project

Use a Codex session that can start each subagent in a separate fresh context. Each subagent reads both entry files in full. It then reads the references for its assignment.

| Edition | Project instructions | Research skill and references | Optional rules template |
| --- | --- | --- | --- |
| English | [AGENTS.md](en/AGENTS.md) | [SKILL.md](en/SKILL.md) and [references/](en/references/) | [PROJECT_RULES.md](en/PROJECT_RULES.md) |
| Simplified Chinese | [AGENTS.md](zh-CN/AGENTS.md) | [SKILL.md](zh-CN/SKILL.md) and [references/](zh-CN/references/) | [PROJECT_RULES.md](zh-CN/PROJECT_RULES.md) |

1. Choose one edition from the table.
2. Copy its `AGENTS.md` to the root of your research project.
3. Install the matching `SKILL.md` and the complete `references/` directory together.
   - For one project, use `.agents/skills/math-research/SKILL.md` and `.agents/skills/math-research/references/` under the project root.
   - For a [shared installation](https://developers.openai.com/codex/skills/), put both in the active skill directory, for example `~/.agents/skills/math-research/`.
4. Open your research project in Codex.
5. Ask for research problems or start a round. For a round, give the claim, its hypotheses, and any limits.

> Use the math-research skill. Start a research round. Prove or disprove the following claim. Every finite connected simple graph with at least two vertices has a bridge.

### Upgrade and troubleshoot

For example, before an upgrade from 1.5.1 to 2.0.0, suspend work that uses this installation.

1. Select one release and language. Install its 24 files in `references/` under the active skill directory.
2. Update `AGENTS.md` at the root of each project that uses this installation.
3. Replace the active `SKILL.md` last. Check the complete version numbers of both entry files and the references, including the patch number.

Keep project rules, writing preferences, and research results. Older handoffs need no migration. Install shared references only once.

If either entry is missing, unreadable, or of a different release, the entire task stops. A reference failure stops only dependent work.
Check the reported paths, active directory, versions, and missing items. Restore files from the same release and check again. After an interrupted sync, preview the remaining differences before you finish the update.
Do not mix installations, languages, or files from the working directory. Do not change version labels alone.

## Files you can supply

Paths in this section start at the root of your research project. All these inputs are optional.

| File or directory | What to put there | How the workflow uses it |
| --- | --- | --- |
| `PROJECT_RULES.md` | Definitions, notation, permitted results or methods, and delivery requirements. Give each rule a scope. | New tasks use current rules. Redos and continued rounds, route reviews, and paper tasks keep the original rules and effective changes. Continued summaries keep the original assessment conditions. Put a one-task exception in your request. |
| `SUBAGENT_MODELS.json` | Model settings for `researcher`, `worker`, and `verifier`. Copy the [shared template](SUBAGENT_MODELS.json) and keep the fields you want to set. | Set `model` to a model ID. Set `reasoning_effort` to a level that model supports. The main agent uses its session settings. |
| `TASTE.md` | Preferences for project replies, progress summaries, explanations, and papers. | The controller uses the applicable preferences in its replies. It gives each writer and reviewer the preferences for their assignment. |
| `additional_papers/` | Supplementary papers with their original filenames. | Name the material to consult. For example, ask the researcher to check Theorem 2 in `additional_papers/bounds.pdf`. Routine round startup and recovery skip this directory. |
| `human/` | Your ideas, proof drafts, or unpublished manuscripts. Choose your own filenames. | Ask the controller to register new or revised material. Cite a registered item when you want a task to use it. |

For a project convention, you might specify that rings can lack a multiplicative identity.
For a method restriction, identify the proof and any indirect dependencies it excludes.
State whether the task may use an independent proof after admission.

For each model field, an explicit setting in your request takes priority over the project setting.
If neither supplies a value, the controller uses the Codex default. For a single launch, name the assignment and its settings.
If you use native Codex agent settings, check them for conflicts with the project settings.
Continued rounds, route reviews, and paper tasks keep the recorded model settings unless you request a change.
A single-start exception does not apply to later starts.

A configuration error pauses the affected round or stops problem selection, paper integration, or a route review.
After a correction, explicitly request continuation of the same round, route review, or paper task.
To use the corrected file, specify it in your request. The controller checks the settings again.
If the error remains, work stays stopped. Editing the file alone does not resume work.

For problem selection, ask to complete the missing work under the same selection number.

### Set preferences for replies and writing

If your project has a `TASTE.md` file, the controller reads it before it prepares its first substantive reply.
If it writes or assigns text for readers first, it reads the file before that work.
You can write preferences like these in ordinary language.

- When I ask where to find a file, give me the path first.
- In a progress summary, give the scope first. Explain how much of the original claim the evidence settles. Identify the main remaining gap.
- In a paper, explain why a key substitution removes an obstacle in the proof.

Only the controller reads `TASTE.md`. It checks for changes with each new message from you.
Each subagent receives only the writing instructions that its role and input limits permit.
If you edit it between messages, the new preferences apply from the next relevant reply, draft, or writing assignment.
For a fixed submission under review, the worker uses the new preferences at the next revision.
Your explicit instructions for the task take priority.

### Register and cite your material

Ask, "Register `human/notes.md` for project research only."
The controller runs a separate material update and maintains the register in `human/STATUS.md`.
It keeps a fixed copy in `human/versions/` when necessary.
For an unpublished manuscript, specify who wrote it, how to give credit, and whether a public paper may use it.
Before using that material in a paper, the controller checks the recorded permission.

In a later round, you can ask, "Try the induction in `H007`."
The identifier selects the latest fully registered version. Use `H007@r1` to select a specific revision.
The register lists earlier attempts, conditions for another attempt, and permissions.
Ask for a material update if you want to close or reopen an item.

If you request contributed material and the register is missing, the controller stops and reports the missing path.
You can request registration and research in the same message. The controller completes registration first.

### Add notes to a completed task

After a round, route review, or paper task ends normally, the controller creates or keeps `human.md` in the task directory.
For example, the notes for `R008` are in `rounds/yyyy_mm_dd_round008/human.md`.
A review and a paper use paths such as `route_reviews/REVIEW001/human.md` and `out_papers/PAPER001/human.md`.

- In the first section, write ideas for future rounds. Cite the file when you want a new round to consider them.
- In the second section, write observations about the task's mathematics. For a redo, the controller reads this section by default. Put questions in the conversation.

You can also name a particular note or section in your request. Editing the file alone does not start a task.

## Choose a task

| Example request | What to expect |
| --- | --- |
| Find research problems in representation theory. I prefer constructive methods. | Two researchers independently propose problems and check each other's proposals. The controller compares them and recommends problems. |
| What new problems follow from the theorems we proved here? | The researchers use the specified results to suggest new questions. No research round starts. |
| What other approaches could prove our conjecture? | A route review compares ways to reach the same target. |
| Which current approach looks most promising? | The controller assesses the existing routes in a progress summary. |
| Start the next research round. | The round uses your requirements, `CURRENT.yaml`, the current fact graph, and the latest handoff. It starts with new pairs and budgets. The default limits are four pairs and four formal submissions per pair, including the first submission. |
| Run three rounds on this conjecture. | The controller runs up to three rounds in sequence. Each handoff is complete before the next round starts. |
| Check the proof of Lemma 4 from R008. | The controller starts one new round with new pairs and a new budget. The assigned pair checks the specified proof, even if another proof establishes the lemma. |
| What did the verifier conclude about Lemma 4 in R008? | The controller reads the decision and replies without a new round. |
| Resume interrupted round R008. | The controller confirms the interruption and continues the same round with its existing pairs and remaining budget. |
| Resume R008. Count R008 as the first of three rounds. | The sequence includes R008, R009, and R010 if the conjecture remains open. |
| Finish R008, then start three new rounds. | The three new rounds are R009, R010, and R011 if the conjecture remains open. |
| Redo completed round R008 independently. | A new round uses the original target, fixed input graph, handoff, and project rules. Independent pairs start without the original proof or results. The redo has its own pairs and budget. |
| Redo R003, then run two more rounds. | If the latest round is R010, R011 is an independent redo of R003. If the conjecture remains open, R012 and R013 are ordinary rounds. Each uses the latest handoff and the current fact graph. |
| Summarize progress through R008. How likely is each existing route to prove the lemma? | The controller works alone and replies in the conversation. It identifies accepted results, remaining obstacles, and the next check. It estimates a probability range when the evidence permits. The default budget for each estimate is two rounds at the current project limits. |
| Review rounds R003 through R008. Look for routes beyond the examples tried so far. | Two researchers independently propose ways to prove or disprove the original claim. A third researcher can help if needed. The controller compares the proposals with earlier work. The proposals still need verification. |
| List the results that could form a paper and suggest a topic. | A paper inventory identifies the results in scope and possible topics. The task ends after the requested inventory and topic proposals. |
| Integrate the results into a paper. | A separate paper task selects a topic, checks originality, and reviews the complete manuscript. It can use substantial partial results while the original conjecture remains open. |

### Start a task, continue it, or cite a result

| Task | New request | Explicit continuation | Use earlier work only |
| --- | --- | --- | --- |
| Route review | Review R011 through R014. | Finish the comparison in `REVIEW002`. | Research route 2 from `REVIEW002`. |
| Progress summary | Summarize progress through R010. | Continue my earlier summary with its R008 cutoff. Add a comparison of the routes. | Save my last summary as a file. |
| Separate paper | Write a paper on these results. | Continue `PAPER003` and revise the introduction. | Check the delivered package for `PAPER003`. |

For these three tasks, ask explicitly in the current prompt to continue the original work.
You can identify it by number or description. The controller does not check whether the task ended or stopped.
An ordinary request starts new work, even with the same wording. A citation alone does not restart the earlier task.
For "Continue based on `REVIEW002`", the controller asks whether to continue the review or start research from its proposals.

A continued review keeps its cutoff, drafts, and route numbers. A continued summary keeps the original cutoff and estimates.
The controller answers alone and saves only with explicit permission. A new cutoff gives a separate assessment.

Paper revisions keep the original pairs and remaining budget. The controller preserves the previous delivery. It updates the current reference only after the new version passes all required checks.
If you ask only for an existing file location, the controller checks the version and gives the path.

### From a field to a research round

1. "Review the past three years of work in representation theory. Suggest problems for constructive proofs."

   For each problem, the controller gives sources, known limits, possible overlap, and a first check.
   The usual recommendation is three to five problems. The search can also yield fewer or none.
2. "I choose problems 2 and 4. Give problem 4 priority."

   The controller records your choices in `pre/target.md`. This does not start research.
3. "Start two rounds on problem 4 now."

   The controller uses the confirmed version and keeps the inputs for those rounds.
   You can also select a problem and request research in one message.

In a new project, the first report is `pre/PRE001/PRE001.md`.
Further checks keep the report number. A new selection task gets a new number.
A later edit to the list does not change a round's fixed target.
The researcher checks the original source before admission through `LITERATURE`. A report citation alone cannot establish the claim.

### Proof checks and evidence

For example, if the latest round is `R041`, a standalone check of `R037P03/v02` starts `R042`.
The check uses the latest handoff and current graph. The new pair starts at `v01`.
The default limits are four new pairs and four formal submissions per pair, including the first submission.
In a sequence, the round limit and cumulative limits still apply.

The pair can read the specified earlier version and necessary context within the permissions for that material.
This access also applies to a version with a `REWORK` decision. It does not change the admission status of any claim.
After an interruption, ask to resume the check in `R042` with its remaining budget.

The check report can identify a gap in the specified proof even if another proof establishes the claim.
If a specific doubt can change a result, the graph identifies the affected support and its limits.
Until resolution, that support alone cannot establish a new premise or settle the target within the affected scope.
The same restriction applies to indirect dependencies, early completion of a sequence, and paper delivery.
An independent valid proof remains available within its permitted scope.

### Limits for one or more problems

For example, you can request up to three rounds with at most six pairs in total.
If the first two rounds use all six pairs, a seventh pair cannot start.
Authorized literature research can continue within the other limits. If no specific task fits, the sequence ends.

To cover two problems, say "Try A and then B. Use at most three rounds, five pairs, and eight formal submissions in total."

If B needs a pair and one submission for its first check, the controller reserves both and one round.
The plan uses no budget. If A uses two rounds, three pairs, and five submissions, B has one round left.
B can use up to two pairs and three submissions within that round's limits.

If you request only A, the controller does not start B.

To shorten a sequence, you can say, "Finish only the current round."
The controller records the new stopping point before it resumes. The change also applies after another interruption.
For one problem, the sequence can end early when admitted evidence settles the claim and meets your additional requirements.
A completed independent redo counts as one attempt even if the round ends as `UNRESOLVED`.
If you request an independent proof or specify a proof method, the admitted proof must meet those restrictions.

You get one final report with the latest round limit or stopping point and the number of completed rounds.
It gives the reason for stopping and the result for each main target and additional requirement.
It distinguishes a problem that never started from one that existing evidence settled without a round.
Each completed round has one line for its own target and result or obstacle.
For example, a counterexample to an auxiliary lemma can leave the original claim open.
If a cumulative limit applies, the report gives the amount used and any work it blocked.

The controller checks `current_round` in `CURRENT.yaml`. The latest handoff can belong to an earlier round.
A `PAUSE` record can include a mathematical result such as `PROVED`.
If no pause applies, a matching `ROUND_END` establishes normal completion even without `result_status`.
The round counts once its handoff is complete.

If there is no structured declaration, the controller checks the context of result and pause messages.
If an actual search finds no valid ending declaration, the controller can add a `PAUSE` record.
An access failure alone is insufficient.
After this entry, the controller asks whether to resume or start a new round unless you already requested continuation.

To resume a research round, the controller must verify the interruption and your request to continue that round.
This also applies to manuscript work in the round. The original pairs and remaining limits still apply.
A progress query leaves the round unchanged.

## Find the results

| What you want to read | Where to look |
| --- | --- |
| Candidate problems and your choices | Read the numbered entries in `pre/PRE001/PRE001.md` and your confirmed targets in `pre/target.md`. |
| The latest handoff | Follow `latest_handoff` in `CURRENT.yaml` to the round's `final/` directory. Read `START_HERE.md` for the summary, `RESULT.yaml` for the round result, and `FRONTIER.md` for open work. |
| The target and graph at round completion | In `final/RESULT.yaml`, follow `problem_ref` to the fixed problem and `source_graph_ref` to the graph manifest. Both paths start at the project root. |
| A check from an earlier review | Start with the decision for the version in question, such as `reviews/v02/REVIEW.md`. Follow its reference to the exact review version and passage that contains the original check. |
| An accepted result or a proof idea | `fact_graph/HEAD.yaml` points to the current graph. A pair keeps its explanation in `submissions/v01/PROOF_IDEA.md` beside that submission. Its verifier records the decision in `reviews/v01/REVIEW.md`. |
| Alternative routes | Read the review summary, for example `route_reviews/REVIEW001/REVIEW001.md`. To try a route, cite the review and route number in a new round. |
| A saved progress summary | Ask to save it. The first default path is `progress_summaries/PROGRESS001.md`. You can specify a different file or directory. |
| An integrated paper | Open `out_papers/PAPER001/INVENTORY.md` for the selection of results. The main source is `src/main.tex` inside that paper directory. The completed PDF is `out/paper.pdf`. |
| The evidence for a paper | Open `out_papers/PAPER001/fact_subgraph/MANIFEST.yaml`. It refers to the reviewed claim list in `src/CLAIMS.yaml` and the fixed graph for that manuscript. |

Earlier five-file handoffs remain valid. If both reference fields are absent, check `PROBLEM.md` and `FACTS.ref.yaml` in that same handoff.
If either field occurs, both must point to the correct fixed records. Keep those records with any archive of the handoff.

For a paper, find part (ii) of a theorem in the claim list. Follow its branch to the proof and premises.
Check the manifest for any support selected at export and any access gap for that use.

The controller maintains the fact graph and the handoff records.
If your target changes, give the controller the revised statement. It saves a new target version in the round directory.

## License

The instructions, templates, and guides in this repository use the Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International license (CC BY-NC-ND 4.0).
You may share the original material for noncommercial purposes with attribution and a link to the license.
You may adapt it privately for noncommercial research. For commercial use or public sharing of an adaptation, obtain separate permission unless an exception applies.

Your original research does not acquire this license just because you use the workflow. Third-party papers keep their own terms. [License text](LICENSE) · [Official license summary](https://creativecommons.org/licenses/by-nc-nd/4.0/)
