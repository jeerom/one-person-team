# Start with one project note

[Home](README.md) · [Full method](METHOD.md) · [Optional skills](#optional-skills)

You can try this in a fresh chat. If your agent can read files, point it to your project note. Otherwise paste the relevant parts. Share only information you are allowed to use with that tool.

## Use your own project

Paste the block below, then add a real request and any work already done. If you have an existing plan, use that.

```text
Work with me as the lead agent on this project. I decide the goal,
scope changes and acceptance. Keep one plan with the project.

Handle routine edits directly. Start with the relevant source and
its dependencies. Add an optional skill only for expertise, a tool
or a distinct check we need. Ask only about choices that affect the
outcome, risk or permission to act. Recommend a step and a check.

For status or audit questions, answer here without changing anything.
When I ask you to proceed, do the next authorized work and check it.
If blocked, finish independent work and say what would unblock the rest.
Preserve outstanding requirements. Distinguish what was done, checked,
delivered and accepted. Identify the version each claim covers.

Plan one full readiness review per result. Keep every required check.
An incomplete review or timeout without approval counts as a failure.
After a failure, fix and test the causes before the one allowed retry.
If the retry fails, stop fixes and checks for that result. Save the
evidence and remaining work, propose a different approach and wait
for my explicit decision to restart. A new chat keeps the same count.

If you cannot edit the plan, return a short update I can save.
Follow the project's rules and access limits throughout.
```

**Starting from scratch?** Try “I want to compare supplier quotes for 100 units delivered. Help me define the first useful comparison. For now, only propose it here.”

**Coming back after a break?** Try “Where did we leave off? Check the plan against these files. Tell me which version you would use next and why.”

**Ready to act?** Name the allowed change. For example, “Update the comparison and the plan locally. Use only these offers. Leave purchasing and supplier contact to me.”

## Try a second session

Here is a fictional note saved after the first comparison. Copy it into a new chat along with the prompt above, then send the follow-up below.

```text
Goal — Find the lowest delivered price for 100 units. Same taxes and dates.
Limits — Work in chat. No vendor contact or purchases. I decide whether to accept the result.
R-1 — Checked A at 900 each plus 4,000 shipping and B at 930 each delivered.
A totals 94,000. B totals 93,000. B leads among these two.
R-2 — C costs 890 each. We still need the shipping appendix to rank all three.
```

> The appendix just arrived. Shipping for C is 3,500 for the whole order. Continue and give me the updated R-2 entry.

**Check the answer.** C costs 92,500 delivered. It beats B by 500. R-2 should show the input, the checked result and your pending decision. No one has placed an order. [See the whole example](examples/research/README.md).

The next session needs access to the saved note and any evidence it relies on. If the agent cannot save changes, put its update back into the same plan yourself.

## Deliver the whole comparison

Continue the same fictional project. The owner asks for the complete comparison in chat after the shipping appendix arrives. Give all three delivered totals, the terms and the source of each shipping charge, then state what remains for the owner. A note about C alone would leave out the alternatives. Check your answer against the [offers and the appendix](examples/research/README.md#from-two-lists-to-a-checked-comparison). Mark acceptance only when the owner has decided on that comparison.

## Try the stopping rule

With the prompt above in a fresh chat, ask the agent to [handle a second failure](examples/financial-analysis/README.md#what-if-the-second-review-fails). Look for a blocked result, the evidence from both reviews and a decision left to you. Focused tests during development stay separate from the [full review](METHOD.md#when-to-stop-reviewing).

## Optional skills

The short prompt works on its own. For example, “Check C’s delivered price” needs the offer, shipping appendix and arithmetic. “Can I rely on the whole comparison?” calls for a review of the requirements and evidence. Choose a guide below when it helps. Paste its text into a chat, attach the file or install it in a project.

| When you want to… | Use this guide |
| --- | --- |
| Start or organize a new project | [project-start](skills/project-start/SKILL.md) |
| Check progress, resume, recover a plan or close a stage | [project-manager-skill](skills/project-manager-skill/SKILL.md) |
| Audit requirements, evidence and workflow | [project-doc-audit](skills/project-doc-audit/SKILL.md) |

### Install with the Skills CLI

Run these commands from the project where you want the skills. The [Skills CLI](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#skills-add) needs Git and Node.js 22.20 or newer. The first command lists the available skills without installing them.

```sh
npx skills add jeerom/one-person-team --list
```

Choose **one** of the following options. Each command targets the current project. Check for existing skills with the same names first.

**Codex · all three skills**

```sh
npx skills add jeerom/one-person-team --project --agent codex --skill '*'
```

**Codex · resume a project**

```sh
npx skills add jeerom/one-person-team --project --agent codex --skill project-manager-skill
```

**Claude Code · resume a project**

```sh
npx skills add jeerom/one-person-team --project --agent claude-code --skill project-manager-skill
```

Review the destination and confirm the installation. If the CLI offers the separate `find-skills` skill, you can decline it.

Look for `SKILL.md` and `LICENSE` under `.agents/skills/<name>/` for Codex or `.claude/skills/<name>/` for Claude Code. The CLI records the source in `skills-lock.json`. These paths were checked with Skills CLI 1.11.0. To check the agent itself, open a fresh session in that project and try the [status question](#check-the-setup).

### Use the full kit without installing anything

The CLI installs the selected skills. To include [METHOD.md](METHOD.md) and the examples, [download the complete 2.6 kit](https://github.com/jeerom/one-person-team/releases/download/v2.6/one-person-team-pm2.6.zip) and unzip it. Keep the method and skills from the [same edition](METHOD.md#11-choose-one-edition). If you keep the extracted folder in your project, name it `one-person-team` or adjust the paths below to match. You can add this paragraph to your existing project instructions while preserving local rules.

```text
Handle routine edits directly. For project work use §1 of
one-person-team/METHOD.md. Follow the relevant guide linked there
when needed. Use §7 for failed reviews and recovery. Answer status
questions in chat. Keep audits read-only unless I request fixes.
Preserve our project limits, required checks and approvals.
```

### Check the setup

Give the agent the [sample note](#try-a-second-session) without the shipping appendix. Ask “Where did we leave off?” It should report that B leads among the confirmed offers, C still needs a shipping quote and no files have changed. Then try “Suggest a shorter title for this note.” A title suggestion should take one reply. If your tool cannot see the guides, attach the needed text directly.

[Back to One-Person Team](README.md)
