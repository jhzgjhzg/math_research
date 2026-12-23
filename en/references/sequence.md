# Sequences of rounds

Version: 2.0.1

The controller uses these rules to start, change, recover, or continue a research sequence. Determine only the next authorized work and applicable budget. Send the next round to normal setup only after transition conditions hold. For same round recovery, use original records. Do not restart the same task.

## Authorization, main target, and first round to count

Start a sequence only on the user's explicit request or agreement.
A sequence normally has one main target. Its original claim is the statement of that target.
Use the request and problem statement to identify the exact revision and hypotheses.

Work on several problems only on an explicit request. Follow the user's order. Assign each round to one main target.
Subtargets use the rounds and allowances of their main target.
Apply each method, material, and budget restriction within its stated scope.

Use the agreed round limits for the sequence or for each problem. Each limit must be a positive integer.
If the agreement gives no such limit, ask the user for one before you start.
For example, two rounds per problem for two problems permit up to four rounds in total.
An unused round for one problem does not increase another problem's limit.
If both types of limit apply, keep within both.

When a sequence starts with an ordinary new round, check the evidence before you create that round.
Use only admitted evidence that remains available and meets the restrictions.
If the user requests only a decision and the evidence settles the claim, report the basis and zero rounds.
For successive topics, check the transition conditions in this file for each topic.
If the user explicitly requests an independent redo, do the redo with its permitted inputs.
If the user specifies a proof method, check which method the admitted proof uses.

By default, count from the next new round.
If the request includes a resumed round, count that round after its handoff.
If the user requests new rounds after recovery, count from the first new round.

A redo uses a new round number, new pairs, and a new budget. Use the original round's fixed inputs.
For authorized continuation after a redo, use the latest applicable handoff and full current graph under ordinary round rules. Obey user input limits.
If the count origin is unclear, ask the user. Include any required confirmation under `recovery.md` in the same question.

## Record the agreement and changes

In the first round you start or resume, record the user's exact request in `ROUND.yaml`.
Keep the fixed statement or a fixed reference for each main target and its revision.
Record the order, the first round to count, the stopping point, and the conditions for a change of problem.
Identify the additional requirements for each problem.

For each problem and the full sequence, record the applicable limits on rounds, pairs, and formal submissions.
For each cumulative limit, identify the work it covers. Use the usual round limits unless the agreement changes them.
For a resumed round, append this agreement to the existing requirements.

If the user changes the agreement, append the change to its original entry in `ROUND.yaml` before work continues.
Include any change to target versions, order, limits, rounds in scope, stopping conditions, or restrictions.
A change of priority in `pre/target.md` alone does not change this agreement.
Keep the original entry and all changes. For each change, record the round or step where it takes effect.
In each later or resumed round's `ROUND.yaml`, cite the exact entries for the agreement and its applicable changes.

Identify the main target version for that round. Apply the latest instruction in effect for each item during work and recovery.

## Reserve work for subsequent problems

Use this procedure when the user requires an attempt at every problem.
Identify the first check for each later problem.
Before the first round, check that the minimum work fits all applicable limits.
If it cannot fit, apply any priorities for this case that the user specified.
If a choice remains necessary, explain the conflict. Ask the user for all necessary choices together before you start.

1. Identify topics that still need rounds. Check current evidence and additional requirements.
2. If there is only a total round limit, reserve one round for each later problem that needs one.
3. Estimate the pairs and formal submissions necessary for each first check.
4. Reserve those allowances under the applicable limits. Follow any specific allocation or change conditions from the user.
5. Record the plan in `ROUND.yaml`. Keep planned amounts separate from actual use.

A check of the literature alone uses no pair or formal submission.
If a fixed pair must review the first check, reserve enough pairs and submissions for that work.
If the work changes, update the estimates and the plan before the next allocation.
If the limits no longer cover the minimum work, use the same rule for user choices.

Before you assign work, start a pair, or authorize delivery, check that the later checks can still proceed.
If the next action would use a necessary reserve, withhold that action.
Complete necessary reviews at this point. Under `handoff.md`, complete the handoff before the agreed topic change.

For example, the first check on problem B needs one pair and one formal submission.
If only one submission remains, do not authorize another delivery for A.
A reserve alone counts as no submission. Count under `pair.md` only when B's verifier receives the formal submission.

## Usage and completed rounds

Before each assignment, pair start, or formal submission in a sequence, check the formal records in scope.
For each resource, calculate actual use and the amount left under the round, problem, and sequence limits.
Check the reserves for later required problems before authorization. Do not count reservations as use.
Include usage from the active or paused round. Count each charge once.

Under shared submission limits, authorize only the specified pair and version for each actual request. Verify unknown usage first. Do not deduct before delivery. Count one delivery once in each applicable scope.

Do not submit separately for each level or deduct twice within a scope. Check the next request against updated balances and reserves. Reviews can run in parallel.

For example, the pairs have used five of six submissions with no reserve. Two pairs have drafts ready.
Authorize only one delivery. The verifier reviews the sixth submission.
The other pair keeps its draft. Record the limit that prevented delivery in the handoff.

At the cumulative pair limit, start no more pairs. An active pair can finish authorized work within its other limits.
Authorized literature work can also continue within its own limits.

For completed round counts, check formal closure records and actual handoffs for each round in scope. You can reuse eligible handoff checks.
Count each round once, after normal completion and a complete handoff.

Set up or assign work for the next round only after a complete handoff and all transition conditions.
Pairs can work in parallel within one round. Each new round has its own pairs and budget.
Carry the amount used under each cumulative limit forward to the next round.

## Decide whether to continue, change problems, or stop

Complete necessary reviews. Check the normal closure record and actual handoff. Confirm that `latest_handoff` points to the latest verified applicable handoff before the next decision. With unresolved omissions or conflicts, do not count completion or start another round on this basis.
On pause, stop the entire sequence. Check the original round, handoff between rounds, or remaining report according to the interruption point.

Stop the sequence at its applicable round limit or agreed stopping point.
For the current main target, use the `handoff.md` criteria for `PROVED` and `DISPROVED`. Check only permitted evidence.
Check each additional requirement separately, including a requested proof check.
For a single problem, stop after the handoff if the evidence meets all requirements.

A normally completed independent redo fulfills a request for one attempt, even if its result is `UNRESOLVED`.
If the user requires an independent proof or specifies a proof method, check the admitted proof itself.
Mark that requirement complete only if the proof meets the stated restrictions.

After each handoff, check the remaining allowances and the agreed conditions for each change of problem.
Determine how many later topics still require rounds. Check current reserves.
If only the reserved rounds remain, change problems under the agreed conditions.

| Condition | Action |
| --- | --- |
| The evidence settles the current main target and meets all additional requirements | Proceed to the next authorized problem, if any. |
| The current problem reaches its limit with a mathematical goal or an additional requirement still open | Record completed and outstanding work in the handoff. Change problems only if the agreement permits it. |
| Further work would use a necessary reserve | After the required reviews and handoff, change problems as agreed. |
| The user requires a result or method for A before B | If the prerequisite remains open, do not start B. If work must stop, report the reason and identify B as unstarted. |

For example, A has a proof, but the user requested a constructive proof.
If A reaches its limit without that proof, record both the evidence and the outstanding request.
If the agreement requires an attempt at each problem, proceed to B within the remaining limits.
If the user requires the constructive proof before B, stop before B.

Before the first round for the next problem, check the current graph again.
Use only admitted evidence that remains available and meets the restrictions.
If that evidence meets all requirements, give the basis and report zero rounds for that problem.
Do not create an empty round. Apply the same check to the next authorized problem.
If the connection needs a new deduction, assign it to a pair within the authorized budget.

A round can end normally with no new facts, an obstacle on one route, or no budget left.
For a problem with work still authorized, select a specific next task from the latest handoff and the current graph.

Before you open another round, check that the latest agreement permits it and that a round remains.
Check budgets and reserves for the round, topic, and sequence together.
If the task fits, start the round without a new request.
If you continue the same route, specify the open step or the new condition to check.

If a cumulative limit prevents the task, check for other authorized work within the remaining allowances and reserves.
If such a task exists, continue with it. Otherwise, end the sequence.

## Report results in execution order

During normal execution, give one report in the conversation at the end of the sequence.
Give the latest applicable round limit or stopping point and the number of completed rounds.
For each main target, give the version, completed round count, mathematical result, and status of each additional requirement.

Identify unfinished work. Distinguish an unstarted problem from one that existing evidence settled without a round.
Do not record `UNRESOLVED` for an unstarted problem.
Give the reason for stopping. For each cumulative limit, report usage against the limit and any work it blocked.

Use `new_results_this_round` in each round's `final/RESULT.yaml` and the corresponding `final/FRONTIER.md`.
Give one line per completed round in execution order.
Give the round's target and its result. State the new result and its conditions, or identify the specific obstacle.
Identify any result that the round reproduced.
If a resumed round is outside the count, list it separately from the actual number of new rounds.

If the user requests a saved report, follow the archive rules in `progress.md`.
