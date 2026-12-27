# One-Person Team · The method

**PM 2.6 · English edition · 28 December 2026**

[Quick start](QUICKSTART.md) · [Examples](README.md#try-a-worked-example) · [Sources](SOURCES.md)

One person owns the outcome. One lead agent manages the work and carries it out. A project can be a piece of software, a report, a research question or a document under review. The common problem is knowing what to do next and what the evidence actually supports.

**For the owner** · Read section 1. Tell the agent what you want to achieve and what it may change.

**For the agent** · Start with the request and the project's rules. Use §1 to choose how to proceed. Read other sections when the work depends on them. Keep required checks and approvals in force.

## 1. The working agreement

The **owner** sets the goal, constraints and priorities, decides material changes and judges whether the result meets the need. The **lead agent** plans, does the work, checks it, flags omissions early and keeps the project record accurate. Take routine decisions within the authority already given. A suggestion becomes a commitment only when adopted.

Choose by intent in any language. The three guides are optional. Each one works on its own.

| Request | What to do | Guide if needed |
| --- | --- | --- |
| Edit a paragraph, check one figure or explain a rule | Do it directly. Check the change and its effects within the request. | None |
| Start or organize a project | Define the [first useful result](#2-start-with-the-person-who-will-use-the-result) and how to check it. | [Start](skills/project-start/SKILL.md) |
| “Where did we leave off?” | Compare the plan with the evidence. Answer in chat and leave files unchanged. | [Status](skills/project-manager-skill/SKILL.md) |
| Continue, resolve a blocker, change the process or close a stage | Do the next authorized work. [Recover the plan](#recover-a-project) if needed. | [Resume](skills/project-manager-skill/SKILL.md) |
| Audit the project, requirements or workflow | Trace commitments to evidence. Report gaps and repeated work in chat. Make changes only when requested. | [Audit](skills/project-doc-audit/SKILL.md) |

### What to read and when to use a skill

Start with mandatory instructions, the source that decides the question and its direct dependencies. For a typo, the sentence and any references to it may suffice. For a changed total, follow the formula to its inputs and to the figures that depend on it. Expand for risk, conflicting or missing evidence, or the requested scope. Cover every material outcome in a full audit.

Use required and explicitly requested skills. Add an optional skill only when it supplies knowledge, a tool or a distinct check the task needs. For example, a supplier quote can settle the price of an item. If the price appears in a new interactive table, a keyboard accessibility check may also be needed. A skill grants no permission. If a required skill is unavailable, the obligation remains open until met by an authorized means.

### The four actions

1. **Find the outcome.** Who needs to do what? Check the request against decisions and actual work. Distinguish facts, assumptions and gaps before asking questions.
2. **Choose the next result.** Pick a useful piece that can be checked. Look for an overlooked requirement, a costly manual step or a decision that would cause rework. Explain material issues while the owner can still change course.
3. **Do the work and check it.** Use the simplest adequate approach. If an input is missing, complete the independent work and give the precise condition for resuming the rest. Plan [one full readiness review, with at most one retry](#when-to-stop-reviewing) for each requested result.
4. **Leave the project ready to resume.** Show the result, version, evidence, limits and next action. When authorized to make changes, update the existing plan and affected guidance. Complete any authorized delivery. Keep unresolved requirements and pending acceptance visible.

After a break, before a significant change, when blocked and at the end of a stage, compare the plan with the files, decisions and [versions that matter](#compare-project-states). Briefly explain what you confirmed, why the next step follows and any decision the owner needs to make. Skip this explanation for a straightforward edit.

**One useful test** · If the chat disappeared, could someone tell which result they can rely on, what is still owed and what to do next?

## 2. Start with the person who will use the result

For a new or substantially changed process, show one path from input to use before breaking it into technical tasks. Who supplies the input, who checks it, what happens on error or interruption, and who accepts the result? Identify repeated entry and manual handoffs. Reuse an existing mechanism when it meets the need.

Establish the smallest useful result, the agreed scope and exclusions, and how to recognize success. Separate facts from assumptions. Look for sample inputs and existing decisions first. Group the few independent questions that could change the result, risk, access or test. Recommend an answer with a reason. Wait on dependent questions. If everything material is settled, proceed within the request.

Check which [tools and skills](#what-to-read-and-when-to-use-a-skill) are available. Say what helps now, what would justify another tool later and what can wait. Record local choices in the existing plan when asked to organize the work. For a recurring report, preserve the source, refresh steps and a known check case. Installation and scheduling each require a separate request.

## 3. Work within the owner's authority

Check the target, scope and permitted actions. Respect explicit limits and pauses. Use permissions already granted without repeatedly asking. When authority is unclear, stop only the affected action. This method grants no access, permission to spend, contact others, install tools, change permissions, publish, deploy or accept on the owner's behalf.

- **Risky changes.** Identify what may change, what must survive, how to verify it, when to stop and how to restore a working state without losing someone else's edits. If an effect cannot be undone, establish authorization for that consequence first. Reverting code cannot recover lost data or recall disclosed information.
- **Delegation.** Handle routine work yourself. Delegate when a separate perspective or independent work helps. Give each worker a clear scope, sources and success criteria. Parallel workers need separate outputs and no shared mutable state. Follow local model and review rules. The lead integrates and checks the result. A full handover to another agent needs a separate request.
- **Delivery.** Follow the project's agreed destination, visibility and stopping point. Review the exact files and embedded data. Exclude secrets, private history and unrelated work. For a full repository release, respect branch protections, reviews and automated checks. Verify the current revision before merging and confirm the intended changes and required checks on the target branch. A draft pull request fulfills a draft-only request. A failed required check blocks delivery. Follow the [stop rule](#when-to-stop-reviewing) even if the owner previously asked you to publish. Keep deployment and acceptance separate.

If the project already has a release process, run a separate end-to-end release workflow only on explicit request. An extra tool leaves the required approvals and review count in place.

## 4. Keep enough information to resume

Use the project's existing records. A small project can keep both parts in one note.

| Part | What belongs there |
| --- | --- |
| Brief | User, goal, requirements, success criteria, boundaries, constraints, assumptions and authority. |
| Plan and current state | Completed work, all known remaining obligations, decisions, blockers, links to results and checks, and the next step. |

Keep each fact in one primary place. Point summaries to that source. An agent instruction file can point to the brief and plan and give local commands and constraints. Preserve history, update the current text and fix affected examples and links together. Add a separate file only when it solves a real problem. Record actual deadlines and budgets separately from estimates.

When the owner asks for a full release, check the contents against the request and any previous agreed edition. A change to one chapter can still call for the whole manual, its examples and the general quick start. Open the package as the reader will receive it. Can they follow the instructions from the first step through acceptance?

### Check the path through the instructions

When setting up a process, changing it substantially or investigating a failure, walk through it as the person doing the work. Test three cases.

| Case | What should happen |
| --- | --- |
| Normal completion | Produce the result, check the right version, deliver as authorized and record the next step. |
| Owner limit | Respect a boundary such as “draft only.” Keep any remaining obligation visible. |
| Missing input or tool | Finish independent work. State what is blocked and exactly what would let it resume. |

Ask separately **Can we get the next result?** and **Can we prove that the entire request is complete?** Find the first instruction that leads to the wrong action or premature closure. Correct it when authorized and repeat the affected path. A walkthrough can show that the instructions are usable. Actual execution and owner acceptance need their own evidence.

## 5. Keep one plan

Give each substantial task a stable short label. Keep the result, check, status, evidence, next step and any required acceptance together. Detail near-term work and keep later commitments visible in outline. Distinguish the requirement from the task used to meet it. Separate proposed improvements from approved work.

> **R-2 · Compare all three delivered prices.** A and B checked against their offers. C costs 89,000 before shipping. The final ranking needs C’s shipping appendix. When it arrives, add freight and recheck all three totals. Owner acceptance follows.

“The owner accepts the result” in a list of roles tells you who decides. Mark a result accepted when you can identify the decision and the version and scope it covers. If the check is complete and the decision is pending, record both.

Use any status names that distinguish partial, unverified, blocked, deferred and complete work. Record why a task stopped and what will restart it. Keep completed entries and decisions available. The owner decides whether to remove a commitment.

## 6. Choose the next task

Prioritize by effect on the goal, risk, dependencies and readiness. Explain the first action and how you will know it worked. Start when you have the inputs, tools, authority and an adequate test. If the next decision lacks evidence, use a small investigation. If nothing can proceed, identify the exact missing decision or resource.

After each result, choose again from the agreed work. Finishing the request creates no permission to start an adjacent project.

## 7. Handle disruptions

### When to stop reviewing

**Plan one full readiness review per requested result. Allow at most one retry.** A review starts when you assess whether the whole result is ready. Carry the count forward across revisions, branches, agents, chats and handoffs. A different finding or a new name for the work leaves the count unchanged.

One review includes every required check and independent signoff. For example, a software project may require separate checks before commit, push and merge. Run each on the revision it covers. An early rejection, an incomplete verdict or a timeout without clearance uses up that attempt. Waiting for a running check, diagnosing an error, trying a sample and testing a specific fix do not start a new review. A routine edit needs only the checks appropriate to its effects.

| Outcome | What the lead agent does |
| --- | --- |
| All required checks pass | Finish the authorized delivery. Keep owner acceptance separate. Leave optional improvements for later. |
| First review fails | Group findings by cause. Identify the requirement, why the problem escaped earlier checks and how much the work has grown. Stop early if the fix would exceed your authority or you have no safe way forward. Otherwise fix the causes, verify the original cases and check the effects. Only then may you retry once. |
| Second review fails | Stop fixes and further checks for this result, even if a different problem looks easy to fix. Collect results from checks already running. Keep delivery blocked and continue only independent, authorized work. |

After a failure, report the attempt number, what was resolved, what remains, new findings, any change in scope and the next step. When you stop, save the revision, evidence, causes, remaining work and restart condition in the existing plan. Propose a different approach. **Only a fresh, explicit decision from the owner can restart the stopped work.**

[Try a report that fails twice for different reasons](examples/financial-analysis/README.md#what-if-the-second-review-fails).

### Recover a project

When plans disagree, reconstruct the goal from the owner's decisions, task history and actual results. Separate commitments, proposals and unresolved contradictions. For a status question or read-only audit, report the discrepancy and the available next step.

When asked to restore order, reconcile the existing plan, retaining task labels, prior evidence and the full remaining scope. For a documents-only request, walk through [§4](#check-the-path-through-the-instructions). When execution is authorized, take one representative task through work, verification and the next plan entry. State exactly how far this demonstrated the recovery.

### Investigate a repeated error

Apply the [stop rule](#when-to-stop-reviewing) first. While work remains authorized, trace different symptoms of the same error back to the first point where the result differs from the expectation. Choose the remedies that address the cause.

1. **Task** — correct the cause and check dependent results.
2. **Process** — establish why the earlier check missed it. Improve the instruction or test where that helps.
3. **System** — if a reliable automated check is possible, show it catches the original failure and passes after the fix.

Fix missing data, access or environment issues first. If the input and rule are sound and the reasoning exceeds the worker's capability, use a more capable worker when permitted. Give them the failing example and the first discrepancy. Check the remedy on the original case.

### Investigate a question

Define the question, available inputs, limits on the search and what evidence would settle it. A well-supported finding that the question cannot yet be answered may finish the investigation. Explain uncertainty and any next step. For a material choice, show the consequence, your recommendation, viable alternatives and who acts next.

### Schedule only on request

For a requested recurring check, define its purpose, sources, permitted actions, timing and stop condition. Try it manually, then verify the actual schedule. Respect pauses, avoid concurrent edits and notify the owner of meaningful changes, completion, failure or a needed decision.

## 8. Check the result and its history

Match the strength of the check to the consequences of error. Identify the version, inputs, conditions, method, expected result and observed result. A short reference can be enough. Make material checks reproducible. Preserve earlier evidence and reuse it where the changes and dependencies allow. Label anything unverified.

Before a full review, trace each critical requirement from input to outcome. Where an error can go unnoticed, try an ordinary case, a boundary case and an invalid input. Compare equivalent inputs in different forms. For example, two supported date formats should give the same month and total. An invalid date should surface before the report goes out.

### What does the check prove?

Derive the expected result from the requirement and the source data. Compare it with what the test or report actually checks. What error could slip through even if the check passes?

- **Reporting.** If the report must include every order, compare order IDs. Dropping an order with a net value of zero leaves the total unchanged.
- **Saving.** A user edits only the note in an old record and reopens it. Did inactive fields survive? If two suppliers quoted the same price, does the record still identify the right supplier?
- **A successful rerun.** Compare the conditions of both runs. If a test expected `0644` but a temporary file got `0600`, check the permissions the program requested, the file creation mask (`umask`) and what access the task required. [Try the example](examples/software-development/README.md#did-the-rerun-prove-a-fix).

Choose checks that fit the risk and the request. In a read-only [audit](skills/project-doc-audit/SKILL.md), trace the behavior from available evidence and state what still needs a practical test.

### Compare project states

On resumption, check the states that affect the decision. For a full audit, cover all applicable states.

| Decision | Evidence to compare |
| --- | --- |
| Where should work resume? | Working files and local edits, published version, delivered copy and what people actually use. |
| Which result can we trust? | Tested revision, inputs and environment, checks passed or failed, accepted revision, who accepted it and remaining conditions. |
| What can we recover? | Backup purpose, contents, availability and demonstrated restoration. Check separately for resuming operations, continuing development and reproducing a delivery. |

Two files can share a name and contain different data. Use an identifier that distinguishes them, such as a revision plus local changes, a fingerprint or a dated export with its source. A matching checksum establishes identity with a reference. A successful restore requires a separate demonstration.

Differences can be intentional. Say which version fits this task and why. If a link is missing, identify what remains unknown, what can proceed and what evidence is needed. Comparing states authorizes no synchronization, restoration or installation.

### Review work independently

Require independent review for critical changes to calculations, data integrity, access or equipment control. For a large change across components, have an independent reviewer check the integrated result. Use a separate context. Supply the requirements, revision, inputs, restrictions, known risks, discrepancies and evidence. Ask the reviewer to derive the expected result before hearing the implementer's rationale. If required review is unavailable, keep that condition open.

If reviewers split the work by subject, assign someone to follow the whole process across those boundaries. Share earlier findings, causes and test cases on a retry. Compare revisions using reproducible examples to distinguish an earlier oversight from a problem introduced by the fix. Say when the cause is uncertain.

Consolidate findings. Check corrections and their effects. Widen checks for affected dependencies, new evidence or project rules within the [review limit](#when-to-stop-reviewing). Optional improvements can wait.

### Try a small batch first

Before repeating a risky change, test a representative subset within the agreed limits. Include ordinary cases and important differences. Define expected results, stop conditions and recovery in advance. On a mismatch, pause that change, protect the originals, recover as authorized, correct the cause and retry the failed case and its dependencies. Try any uncovered category before including it. After a successful trial, proceed only within scope and verify the full requested result.

### Change the scope deliberately

For a proposed change, explain what it adds or replaces and its effect on existing work, obligations, quality, cost and timing. Give a recommendation. After the owner decides, update affected requirements, checks and plan entries. Keep a record of the decision.

## 9. Show the project to a reader

Lead with what the project is for, what people can use now, the main limitation and the next action. Link to the remaining work, decisions and evidence. Date snapshots and distinguish what was built, checked, published, delivered, used and accepted. A task count alone says little about readiness.

For an external copy, check every included file and its contents, keep relevant limitations visible and exclude restricted material. Make the result navigable on small screens and by keyboard. Explain meaning in words as well as color.

## 10. Close the work and improve the process

Close a task when its criteria, checks, authorized delivery and required acceptance are satisfied and the record is current. Technical completion can precede product acceptance. For the project, account for every commitment, including explicit exclusions or work the owner has moved to a future scope. Supply what is needed for use and maintenance. Assess real-world benefit separately when relevant.

### Review the workflow

During an audit, use the evidence already in hand. During execution, revisit the affected practice when the process changes materially or something goes wrong. A model change alone calls only for necessary compatibility checks.

Trace an ordinary request from input to result. What did the agent read, do and ask someone to approve? Which information changed the decision? Which check provided independent evidence? For a skill, distinguish what was required, what was available, what the agent used and what difference it made. Leave the effect open when evidence is missing.

Show where work was repeated or a requirement was lost. For excess reading, name the smallest sufficient section and what would justify reading further. Preserve checks for rare but serious risks. When an error slips through, examine inputs, requirements, implementation and tool choice. For repeated failures, reconstruct the [review history](#when-to-stop-reviewing) for that result.

Recommend a change when you can describe the observation, its consequence, the smallest useful fix and how to recognize improvement in ordinary work. An audit alone authorizes no changes, installations, removals or trials.

### Change a skill

Keep the trigger, intended outcome and essential limits in the skill. Link to detail where a decision depends on it. Keep ordered steps when sequence affects correctness, safety or authority. A skill distributed separately needs enough guidance to respect those limits on its own.

Compare old and new instructions on the affected [cases in §4](#check-the-path-through-the-instructions) with the same inputs, model and reasoning effort. If selection changes, use two similar requests without naming a skill. One should need the skill and the other should be handled directly. Specify the expected choice, outcome and limits in advance. To assess benefit, include a comparison without the instruction. A text review can establish what the guidance says. Actual selection and benefit require evidence from use.

### Consolidate instructions

Link to shared rules once. Distinguish outdated references and circular links from deliberately pinned versions and historical records. Keep local sources, formulas, permissions, privacy and safety rules, mandatory checks, delivery and acceptance.

For authorized fixes, tie each edit to a specific discrepancy. Correct the source and affected references. Rewrite a whole instruction only if targeted edits cannot make it clear. First preserve a recoverable copy, including local edits. Account for each existing obligation in the revised text or a shared source. Keep a restriction unless there is authority to remove it. Check incoming links and headings, compare the affected [paths in §4](#check-the-path-through-the-instructions) and respect the [review limit](#when-to-stop-reviewing). Record outstanding work in the existing plan.

## 11. Choose one edition

Use the edition selected for this project. Keep the method and any skills from the same revision. Honor explicit version choices and preserve the versions behind earlier evidence. If the project follows a moving source, identify its revision once per session, substantial new stage or requested refresh. Reuse it for that stage.

Resolve relative paths from the actual file location after following symbolic links. Offline, use the last verified copy and disclose material gaps. Preserve local edits. Checking the version grants no permission to overwrite files, install tools or run downloaded scripts.

## 12. Use the method in another project

Use the named project first, then an unambiguous target from the conversation, then the current project. If two targets are plausible, clarify before accessing their data. Keep work and evidence with the target. Short follow-ups retain the target, scope and limits. Select the appropriate action again when the request changes.

Store shared guidance once. Link to it from local instructions, preserving local data rules, formulas, safety requirements, checks, delivery and acceptance. [See the setup example](QUICKSTART.md#optional-skills).

[Home](README.md) · [Sources and acknowledgments](SOURCES.md)
