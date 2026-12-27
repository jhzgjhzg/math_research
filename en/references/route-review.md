# Independent route review

Version: 2.1.1

The controller organizes independent proposals. Each researcher completes assigned work in a separate fresh context. Accept requests about a project, a specified round, a research route, or alternative proofs and disproofs. For new problems alone, use problem selection.

## Task setup

After entry checks, use current project rules for a new review. For continuation, use the original agreement under `controller.md`.
Propose routes only. Leave proofs, counterexample verification, and mathematical admission to formal research.
A route review uses no research round number, pair slot, or formal submission.

For each new review, take the next project review number, even for the same scope.
For explicit continuation, keep the original number, directory, participant identifiers, and assigned route numbers.
If setup stopped, check whether a number was assigned under `recovery.md`.
Write the review files in their own directory, such as `route_reviews/REVIEW001/`.

You can read `CURRENT.yaml`, earlier route records, `final/` handoffs, and the project fact graph to organize the review.
Treat all these inputs as read-only.

Name the summary by review identifier, for example `REVIEW001.md`. Record the date, original claim and revision, limits, and `project_rules_ref`.
Record the cutoff round, fixed graph version, and permitted starting material. Keep the original cutoff, even for "the latest round".

Before the first start, check model settings under `dispatch.md`. Select each researcher parameter separately.
Save `subagent_models` and applicable exceptions in the same report after the check passes.

For each participant, list the assignment, independent draft location, comparison material disclosed, and work still due.
Record only actual steps. Never send an independent researcher a full report with user concerns or earlier assessments.

In the summary, identify each participant record as received, unfinished, or missing. State whether the summary is complete.
If work stops or a participant cannot finish, keep the available material. Record what is missing and why, where known.
Complete the summary only after you receive and read all required records from all participants.

Address the specified scope and user concerns during comparison. Do not reveal concerns to independent researchers in advance.
Do not start proof pairs, admit facts, or publish a graph. Recommendations alone do not start research.

## Continue a review by assignment

The controller checks each assignment separately. Keep a compliant original session if available. Check uncertain access under `AGENTS.md` first.

For a replacement, use a fresh context, the same participant identifier, and the original starting material.
Supply only fixed records permitted for that phase. Record the actual participants and replacements. Count the assignment as one opinion.

| Verified progress | Next action |
| --- | --- |
| One of the first two drafts saved | Preserve it. Continue the other assignment. Withhold history and both opinions until both drafts are saved. |
| Both drafts saved before access to earlier work | Check both originals and their inputs. Open only the authorized comparison material. Do not request new drafts. |
| One comparison complete | Keep it. The other researcher uses its draft and permitted history. Append the comparison to that draft. |
| Independent third researcher | Require a separate saved draft before comparison, even if the first two researchers finished comparison. |
| Targeted third assignment | Continue the specified search or obstacle analysis. Do not count it as an independent draft. |
| Draft missing after access to comparison material | First look for a verifiable original. If a new independent draft is necessary, start a replacement in a fresh context without comparison material. |
| All personal work complete | Check the records. Finish the comparison, summary, and account of disagreements. Do not restart those researchers. |

## Independent proposals and access to earlier work

Use two researchers by default and no more than three.
Use a separate fresh context for each new start.
Give both the same starting material. Specify what they may read for the first draft.

- Include the original claim and its version, the definitions, and the user's requirements for independent work.
  Include the applicable project restrictions and exceptions.
- Include the necessary admitted facts with their versions.
- Exclude earlier routes, assessments of those routes, and other participants' views from the material you supply.
  This includes routes and assessments in a preceding progress summary.
  Share the user's concerns about earlier routes only during comparison.

Each researcher uses only this material to propose routes and save an independent draft in its own record.
Wait until both save their drafts before sharing the designated historical material and participant records for comparison.
Share the user's selected contributed routes and notes from earlier tasks only during comparison.
Record comments in actual use under `controller.md`.
In the review summary, record the item, version, and comparison. If the review only discussed the route, say so.

If you identify a separate search question or another approach, you can assign a third researcher.
The third researcher can start with the others or after the first drafts.
This researcher can search the literature, propose routes, or do both.
A search can cover recent papers, results under other terms, or known counterexamples.

For an independent opinion, use the same fresh context setting, starting material, and reading limits.
That researcher must also save its own draft before it sees comparison material.
For proposals only about a known obstacle, give the third researcher that obstacle and permitted materials. Do not count this targeted advice as independent work.

## Individual researcher records

Write personal records in this task's `researchers/` directory. Use `RESEARCHERNN.md` as the filename. Create a third record only if a third researcher participates.
Start with your assignment and the material you received. Identify the claim and restrictions for independent work.
For work on a known obstacle, state the question the controller gave you.

- Give each proposed route a title that identifies its method. State what you hope to prove or where to look for a counterexample.
- Describe the construction, reduction, or special case you would try. Give a concrete mathematical observation or source that suggests it.
- State the necessary conditions. Give versions for admitted facts and identify steps that still need proof.
  Name the main obstacle and the first check that could show whether the route is worth further work.
- For a literature search, state the question. Give the authors, title, and a specific location such as a theorem number, page, or link.
  Explain which result or method could apply and how its conditions compare with the claim's conditions.
  A researcher assigned only a search can report just these findings after the opening.

Keep new source results as literature leads and new deductions as proposals for verification.
If you find no useful new lead, record the directions you examined and the obstacle you found.
Keep your independent draft intact. After comparison, append only the necessary items by route to your record.

During independent work, report only your draft location, status, and unfinished items to the controller. You can include candidate counts. Do not disclose routes, evaluations, or comparison materials early. The third researcher reports purely targeted work as assigned. It does not count as an independent draft.

| Finding | What to add |
| --- | --- |
| No change | Do not repeat the original assessment. If new evidence helps with the check, cite the entry and summarize the evidence. |
| Overlap | Give the earlier round and route number, the overlap, and any material difference. |
| Changed assessment or disagreement | Identify the affected assessment, new evidence, consequences, and open doubts. |
| New route | Describe the complete route as specified above. Cite common material already on file. |

Do not copy another researcher's report. Identify any new deductions that still need verification.
After comparison or follow-up, report affected entries, changed decisions, new leads, disagreements, and missing evidence to the controller. Keep details in personal records. Researchers without literature searches must also report by stage.

## Earlier routes and disagreements

Before you combine proposals, read each participant's complete record, including the independent draft, additional searches, and comparison notes.
If you already read the full draft and confirmed no changes, read only additions.

Write a summary that readers can use without the individual records. Keep the completion note and list the rounds compared.
Briefly describe earlier methods and their main obstacles.
Compare proposals with the relevant rounds' `ROUTES.md`, `final/FRONTIER.md`, and admitted facts.
Use the core method and key obstacle to identify overlap.

During comparison, treat the user's concerns about earlier routes as questions to check.
Use fixed records from the specified rounds to answer them.
For example, the user may ask whether earlier work focused too much on specific examples.
Report what those examples established, which general proof obligations they settled, and which gaps remain.

## Review summary and corrections

Give each candidate route a stable number within the summary and a short title. For each route, include the following information.

- State what the route could prove or disprove. Give the proposed method and the reason to try it.
- Identify the related earlier route and the key difference. You can combine proposals with the same method and obstacle.
  Link to the relevant section in each contributor's record.
- Give the relevant fact versions or source locations in the summary. Distinguish admitted facts, literature leads, and unverified proposals.
- Identify the open step and the first useful check. If researchers disagree, give the reasons for each view.
  When available, describe a check that could distinguish those views.

If a comparison needs a new deduction or an unadmitted claim, leave the judgment open for verification.
This includes any claim of equivalence, implication, or impossibility that still needs admission.
Do not prove or decide a new claim to combine routes or settle a disagreement.
Give the actual comparison scope, unresolved differences, and gaps. If no useful new route remains, give the reasons.
If all proposals repeat earlier routes, report the overlap and the remaining obstacle.

After delivery, append corrections to the summary. Give the date, reason, and affected route numbers for each correction.
Preserve the original text and route identifiers. In ordinary new rounds, consult summaries and corrections by original identifier only on user request.
At normal review closure, follow `controller.md` to create or keep this task's `human.md`.
