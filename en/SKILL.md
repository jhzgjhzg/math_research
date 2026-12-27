---
name: math-research
description: Select research problems from the user's interests and requirements. Record the problems the user chooses. Start a mathematical research round or run a sequence of rounds. Start a new round for a standalone check of a proof or proof step. Redo a completed round. Before you resume a round, check its status, evidence of interruption, and the request to continue that round. Summarize progress and estimate the chances of success for existing routes. Review a research project or its rounds to find other ways to prove or disprove the original claim. Integrate results into a paper. Resume a route review, progress summary, or separate paper task only on explicit instructions in the current prompt. Update the register of contributed material. Use the project AGENTS.md from the same release.
metadata:
  version: "2.1.1"
---

# Mathematical research procedure

## Check the entry files

At the start of a research task, each role must read both entry files in full.
Start with either file. Read the other file once. A reference to the first file does not require another read.
Each subagent reads the files in its own fresh context. A controller message, a predecessor's summary, or an assignment list cannot replace this step.

The controller checks the release once at each task start and each request to resume.
Complete the check before you assign work, recover execution records, or write task records.

1. Read the version in `AGENTS.md` at the actual project root.
2. In the active `SKILL.md`, read `metadata.version`.
3. Compare the major, minor, and patch numbers.

Check only these two files at startup. Apply the separate rules for `PROJECT_RULES.md`, `TASTE.md`, and model settings. Check each reference file when you need it. Do not scan the directory at startup.

If an entry file is missing or unreadable, stop the task. Also stop if a version is unknown or the versions differ.
The controller reports known paths, versions, missing information, and the reason to the user. Request files from the same release. After synchronization, check again.

Keep the original files intact. Do not change a version label to pass the check.
Use the actual files. Memory, skill lists, and online release data cannot establish a match.

Each subagent compares both files with the release in its assignment.
If the versions differ or you cannot check them, stop. Tell the controller. Do not repeat the controller's project setup.

## Required files by role

After you read both entry files, use this table for your role and task.
Look in the directory that contains the active `SKILL.md`. Use only its `references/` directory.
Resolve project records from the project root or the base directory that the field specifies.

| Role and task | Required references |
| --- | --- |
| controller | `controller.md` |
| Researcher in a round or paper task, including a replacement assigned only to add missing literature identifiers | `sources.md`, `literature.md`, and `evidence.md`. For an assignment limited to missing identifiers, check only existing sources, evidence, and mappings. Do not start a literature search. |
| Researcher in problem selection | `selection.md` and `sources.md` |
| Researcher in a route review | `route-review.md` |
| worker | `pair.md`, `evidence.md`, `worker.md` |
| verifier | `pair.md`, `evidence.md`, `verifier.md` |

The controller uses `controller.md` to identify the request and select the rules for the next action.
Only the controller uses `recovery.md`.

Subagents check the required files for their role and assignment. Read any required file that the assignment list omits.
If the assignment conflicts with the permissions in `TASK.md`, ask the controller for clarification before access.

## Additional rules by assignment

If several conditions apply, read the necessary rules before each action.
This table applies to subagents. The controller uses the task and action tables in `controller.md`.

| Condition | Additional reading |
| --- | --- |
| A route reviewer must search the literature or check an original source | Before that work, read the applicable parts of `sources.md`. A comparison of released routes and assessments alone does not require it. |
| A researcher in problem selection or route review must read, check, or cite an existing fact | Before you use a permitted fact, support, or fixed item of evidence, read `evidence.md`. This includes independent drafts. Check only permitted material. Do not access isolated history, change the graph, or admit results. |
| A pair has a standalone or targeted proof check | Before access, read `proof-check.md` for access limits and your checks and reports. For a targeted check in a redo, also read `redo.md` for isolation and "Targeted checks and timing of comparisons". |
| Independent work in a redo, including a restart or replacement | Before access, read "Inputs for independent work" and "Targeted checks and timing of comparisons" in `redo.md`. Apply the isolation, comparison, and sharing rules for your role. Do not access material reserved for a targeted check. |
| Pair work in a separate paper task | Read `paper.md` for common restrictions, assignments, applicable limits, and current delivery requirements. If your assignment covers only inventory or paper topic selection, stop at that phase. |
| The main pair prepares, revises, or reviews a complete manuscript, including one in a round | Before writing or review, read `manuscript.md` for the full manuscript, claim list, proof branches, language, and revisions. For a build or PDF comparison, include the compilation rules. |
| The presentation and delivery pair writes or reviews its report | Read "Paper format, language, and revisions" and "Compile and publish the PDF" in `manuscript.md` first. Use only the rules for presentation, effects of changes, versions, and consistency. Do not approve the manuscript or infer an unchecked mathematical correspondence. |
| A fixed pair must check originality, including in a research round | Before a search or comparison, read `originality.md` and `sources.md`. Manuscript review alone does not authorize an originality check. If you have both assignments, combine the reading requirements. Keep the task budget. |

## Combine the required sections

1. Select rules for your role, task, and next action. The controller reads `controller.md` first and uses its task and action tables. Subagents use the two tables in this file. Only these four tables in `SKILL.md` and `controller.md` can require reference files.
2. Check the assignment list. Add missing requirements. Omit unrelated items. Combine ranges by active skill, release, and relative path. A full file includes its sections. For partial reads, include common rules and the parts for your duties.
3. Reuse only the applicable material that you read in full yourself. If you need the full file later, read only the remaining parts. If you cannot confirm the previous scope, read the necessary range again.
4. Treat references in other files as descriptions of duties, prerequisites, handoffs, or sources. Do not follow chains of filenames, links, directory trees, project records, or messages. Check that your selection covers the action. Do not restart at the entry files, run another role's procedure, or repeat completed actions.
5. For a new action, select only the additions from the tables you already read. Examples include a review of a revised submission, a source conflict, or an export. If rules are missing or inconsistent, or authority is unclear, suspend the affected step. Report the problem. Do not read the same references in a loop.

Use only the branches that apply to the role, task, phase, and permissions. Include newly necessary sections even if you read other parts of the file.

For a partial read, use the release and local headings to locate the text. Include applicable opening instructions, shared limits, and exceptions. Headings alone are insufficient. If the tool cannot select sections, you can read that entire rule file. If a requirement is missing, inconsistent, or still inaccessible, stop the affected step and report it. This option never extends access to restricted project material.

Outside the four tables, filenames identify duties or sources. If the tables omit a necessary rule, report the omission and suspend the affected step.

Reading rules does not start work, create pairs, submit versions, publish results, add records, or resume execution. If several conditions require the same action, combine them. Check formal records for outstanding steps. Do each step once.
Reuse does not remove entry checks on restart, individual authorizations, formal delivery, complete reviews, or evidence checks. Actual rework and subsequent rounds require their own steps.

When material, support, or submission versions change, check the affected evidence again. Never transfer a reading history between roles, subagents, or replacements.

Reuse only project records that you read yourself. Each pair member must initially read the full `TASK.md`. In the same task, role, and valid context, one read can meet several requirements. First confirm that content, version, permissions, and conditions still apply.

Keep references to the originals and the checked range. After changes, new doubts, or uncertainty about the effects, check the affected parts again. Read the full permitted original if necessary. Check current pointers, usage, delivery, permissions, and availability for each action.

When reviewing a revision, compare the previous and current fixed submissions in full. When continuing a review of the same version, check the actual review progress. Each new subagent or replacement reads the entry files, required rules, and permitted records itself.
Do not create a reading register across tasks or scan all references at startup.

Check the release of each reference when you use it. If the file is absent, unreadable, or of uncertain or different release, stop work that depends on it.
The subagent reports the location and cause to the controller. The controller tells the user which work this affects.

Reuse rules only in the same task, role, and valid context if the version stays the same.
On restart or replacement, read the rules in a fresh context even if the role and pair stay the same.
After context loss, read both entry files in full if you cannot confirm their contents.
Then read the rules for the current role, task, and phase. The controller still checks the release on each request to resume.

## Assign work

Before a start or replacement, the controller prepares the permitted material. Give each subagent a fresh context.
Specify the project root, active `SKILL.md` path, and checked release.
Give the role, task, applicable rules, permitted inputs, output paths, and necessary reference files.
For a pair, give the location of `TASK.md`.

Reading rules does not extend access to project material. The assignment cannot cancel required reading or formal review.
Check the full fixed submission and the necessary evidence as the task requires.
