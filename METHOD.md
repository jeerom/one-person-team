# One-Person Team · The method

**PM 2.4 · English edition · 16 December 2026**

[Quick start](QUICKSTART.md) · [Examples](README.md#try-a-worked-example) · [Sources](SOURCES.md)

One person owns the outcome. One lead agent manages the work and carries it out. A project can be a piece of software, a report, a research question or a document under review. The common problem is knowing what to do next and what the evidence actually supports.

**For the owner** · Read section 1. Tell the agent what you want to achieve and what it may change.

**For the agent** · Use section 1 on its own for routine work. Read the other sections when a decision depends on them. Keep the project's own rules, required checks and approval process in force.

## 1. The working agreement

The **owner** sets the goal, constraints and priorities, decides material changes and judges whether the result meets the need. The **lead agent** plans, does the work, checks it, flags omissions early and keeps the project record accurate. Take routine decisions within the authority already given. A suggestion becomes a commitment only when adopted.

Choose the response by what the owner asked for, in whatever language they use.

| Request | Response |
| --- | --- |
| Start or organize a project | Agree on the first useful result and how to check it. See [§2](#2-start-with-the-person-who-will-use-the-result). |
| Explain the current position | Answer in chat using the plan and evidence. Leave files unchanged. |
| Continue | Do the next authorized work. If the plan is unusable, see [§7](#recover-a-project). |
| Audit | Trace commitments to evidence and look for missing work or wasted effort. Report in chat unless asked to fix something. |
| Make a specific edit | Do it directly, check the change and its effects, and stay within the request. |

### The four actions

1. **Find the outcome.** Who needs to do what? Check the request, local instructions, relevant decision and actual work. Start at the source that could change your answer. Read further for dependencies, risk, missing evidence or conflicts. Cover the full requested scope of an audit.
2. **Choose the next result.** Pick a useful piece that can be checked. Look for an overlooked requirement, a costly manual step or a decision that would cause rework. Explain material issues while the owner can still change course.
3. **Do the work and check it.** Use the simplest adequate approach. If an input is missing, complete the independent work and give the precise condition for resuming the rest. Plan [one full readiness review, with at most one retry](#when-to-stop-reviewing) for each requested result.
4. **Leave the project ready to resume.** Show the result, version, evidence, limits and next action. When authorized to make changes, update the existing plan and affected guidance. Complete any authorized delivery. Keep unresolved requirements and pending acceptance visible.

After a break, before a significant change, when blocked and at the end of a stage, briefly explain what you confirmed, why the next step follows, and any decision the owner needs to make. Skip this explanation for a straightforward edit.

**One useful test** · If the chat disappeared, could someone tell which result they can rely on, what is still owed and what to do next?

## 2. Start with the person who will use the result

For a new or substantially changed process, show one path from input to use before breaking it into technical tasks. Who supplies the input, who checks it, what happens on error or interruption, and who accepts the result? Identify repeated entry and manual handoffs. Reuse an existing mechanism when it meets the need.

Establish the smallest useful result, the agreed scope and exclusions, and how to recognize success. Separate facts from assumptions. Look for sample inputs and existing decisions first. Group the few independent questions that could change the result, risk, access or test. Recommend an answer with a reason. Wait on dependent questions. If everything material is settled, proceed within the request.

Choose tools by need and availability. Say what helps now, what would justify another tool later and what can wait. For a one-off check, a worked calculation may suffice. For a recurring report, preserve the source, refresh steps and a known check case. Recurring work creates no automatic schedule.

## 3. Work within the owner's authority

Check the target, scope and permitted actions. Respect explicit limits and pauses. Use permissions already granted without repeatedly asking. When authority is unclear, stop only the affected action. This method grants no access, permission to spend, contact others, install tools, change permissions, publish, deploy or accept on the owner's behalf.

- **Risky changes.** Identify what may change, what must survive, how to verify it, when to stop and how to restore a working state without losing someone else's edits. If an effect cannot be undone, establish authorization for that consequence first. Reverting code cannot recover lost data or recall disclosed information.
- **Delegation.** Handle routine work yourself. Delegate when a separate perspective or independent work helps. Give each worker a clear scope, sources and success criteria. Parallel workers need separate outputs and no shared mutable state. Follow local model and review rules. The lead integrates and checks the result. A full handover to another agent needs a separate request.
- **Delivery.** Follow the project's agreed destination, visibility and stopping point. Review the exact files and embedded data. Exclude secrets, private history and unrelated work. For a full repository release, respect branch protections, reviews and automated checks. Verify the current revision before merging and confirm the intended changes and required checks on the target branch. A draft pull request fulfills a draft-only request. A failed required check blocks delivery. Follow the [stop rule](#when-to-stop-reviewing) even if the owner previously asked you to publish. Keep deployment and acceptance separate.

## 4. Keep enough information to resume

Use the project's existing records. A small project can keep both parts in one note.

| Part | What belongs there |
| --- | --- |
| Brief | User, goal, requirements, success criteria, boundaries, constraints, assumptions and authority. |
| Plan and current state | Completed work, all known remaining obligations, decisions, blockers, links to results and checks, and the next step. |

Keep each fact in one primary place. Point summaries to that source. An agent instruction file can point to the brief and plan and give local commands and constraints. Preserve history, update the current text and fix affected examples and links together. Add a separate file only when it solves a real problem. Record actual deadlines and budgets separately from estimates.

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

Change a practice when you can identify a problem. Look for lost requirements, repeated reminders, premature completion claims, time spent reconstructing context, duplicated work and the cost of the instructions themselves. Trace the cause, make the smallest useful change and check the effect on comparable work. Preserve required controls. A different model alone calls for any necessary compatibility check.

In an audit, check tool fit and redundant steps using the same evidence. Distinguish a missing input from a missing capability. For changed skill selection, compare a natural request that needs the skill with a similar request best handled directly. Test old and new guidance on the same inputs, model and reasoning effort. Include a control without the guidance when assessing its benefit. Treat a single result as a lead to investigate.

## 11. Choose one edition

Use the edition selected for this project. Keep the method and its optional skills from the same copy. If the project follows a moving source, resolve it once when starting a session or substantial stage, or when asked to refresh. Keep that revision for the stage. Preserve local changes and the exact versions behind earlier evidence. Offline, use the last verified copy and disclose material gaps.

## 12. Use the method in another project

Use the named project first, then an unambiguous target from the conversation, then the current project. If two targets are plausible, clarify before accessing their data. Keep work and evidence with the target. Short follow-ups retain the target, scope and limits. Select the appropriate action again when the request changes.

Store shared guidance once. Link to it from local instructions, preserving local data rules, formulas, safety requirements, checks, delivery and acceptance. [See the setup example](QUICKSTART.md#optional-skills).

[Home](README.md) · [Sources and acknowledgments](SOURCES.md)
