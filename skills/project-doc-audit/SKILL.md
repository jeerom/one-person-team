---
name: project-doc-audit
description: "Use when asked to audit a project, its documentation, requirements, readiness claims, workflow or choice of skills."
---

# Audit a project

**Read only and report in chat by default.** Change only what the owner explicitly requests. An audit cannot restart stopped work. Use the named project, then a clear target from context, then the current project. Clarify ambiguity before accessing data.

For a narrow question, stay with the claim and its source. For a full audit, cover every material outcome. Find the request, approved changes, local rules, applicable edition and prior findings. Continue within the available evidence. Revisit affected criteria even if unchanged. Check overlooked scenarios and mark resolved, open and recurring issues.

## Compare commitments and evidence

What could go wrong while the checks still pass?

- **Coverage.** Trace goals to criteria, tasks and evidence or remaining work. Are the criteria sufficient together? Trace tasks, exclusions and pauses to requirements or decisions. Separate proposals, preparation and results.
- **Consistency.** Open links. Compare sources, plan, instructions and examples for the same object and environment. Check figures, units, periods, versions and conditions for resuming. Respect historical snapshots.
- **Proof.** Match results and decisions to dates, revisions, inputs and scope. Derive expectations independently from requirements and inputs. Inspect what tests actually compare. Check both sides of each threshold. Verify required independent reviews.
- **Workflow.** Follow alternative paths through the next user action. What is visible before a decision? Consider delays, cancellation, partial failure and retries. For new, changed or failing workflows, trace normal completion, an owner limit and a missing input. Separate plan repairs from execution.
- **Readiness.** Compare working, published, delivered, in-use, tested and accepted versions. Verify release contents, approvals and final checks on the main branch. Identify backup contents, demonstrated recovery and where work can resume.

## Follow the risks in scope

- **Code.** Trace each launch, build, test and release path, including each CI job and publication hook. Compare required versions, commands, settings and actual executable paths and versions. A shell and a hook may resolve `python3` differently through `PATH` or virtual environments. Follow scripts and transitive imports. Check syntax, expressions evaluated at import time and dependencies against each supported minimum. Distinguish intentional differences, proven incompatibility and unknowns. Compare failure logs with successful retries for changes in the environment. For temporary files and snapshots, compare requested permissions, effective permissions after `umask` and what the test expects.
- **Data.** Reconcile keys, sources, periods, filters, omissions and duplicates against independent inputs. Distinguish missing rows from hidden ones. Explain sampling.
- **Preservation.** Compare records by key before and after saving, reopening, migration or merging. Check history, inactive fields and each row’s source when amounts match. What can change when editing an unrelated field?
- **Conversion.** Trace clearing and replacement rules back to raw input. If zero clears a field, explicitly compare blank, zero and an unfinished decimal such as `0,` in a decimal-comma locale. Show how each passes through opening, parsing, saving only a note and reopening. Locate the first lost distinction or evidence gap.
- **Access and delivery.** Check what each role can do, denials, side effects and recovery. Inspect hidden and nested contents. Verify the recipient’s settings, rights, linked files, services and reference data during use and updates.

## Examine the same evidence for wasted work

Which skills were required, available or used? What evidence shows they helped? Identify repeated steps, excess reading and when to read further. Consider inputs, rules and implementation. Preserve local safeguards and mandatory checks.

Count documented readiness reviews per result across revisions, branches, findings, agents and chats. Include every required approval, including separate commit, push and merge checks where applicable. A rejection, incomplete verdict or timeout without clearance counts. Diagnostics, focused tests and a repeat audit alone do not. Before the sole retry, check why the defect escaped, how scope changed and what verified the fix and its effects. After two failures, stop fixes and checks on that result until a fresh, explicit owner decision. Identify evidence, remaining obligations and independent work that can continue.

## Report and repair

Lead with the decision and limits. Separate defects, risks, evidence gaps and accepted constraints. For a defect, cite the claim, versioned source, evidence, impact, fix and verification. Is the requirement, test or implementation wrong? Justify blockers and identify the missing evidence or owner decision.

Date a full audit. State coverage, sampling, next feasible task and outstanding acceptance. Say when no discrepancy was found.

For authorized edits, preserve history, local changes and safeguards. Fix the source and affected references. Rewrite only when targeted edits cannot restore clarity. Recheck obligations, links and affected paths. An audit alone authorizes no trials, installations, removals or schedules.

[PM 2.5 · Project states](https://github.com/jeerom/one-person-team/blob/v2.5.2/METHOD.md#compare-project-states) · [Workflow and skills](https://github.com/jeerom/one-person-team/blob/v2.5.2/METHOD.md#review-the-workflow) · [Review limit](https://github.com/jeerom/one-person-team/blob/v2.5.2/METHOD.md#when-to-stop-reviewing)
