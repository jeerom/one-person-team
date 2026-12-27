# One-Person Team

**Run a project with an AI agent and pick it up again in a fresh chat.**

You set the goal and decide when the result is ready. Your agent does the work, keeps one plan current and shows what it checked. Save that plan with the project so you can switch chats or tools without retelling the whole story.

[Quick start](QUICKSTART.md) · [Install skills](#install-the-optional-skills) · [The method](METHOD.md) · [Examples](#try-a-worked-example) · [Contribute](CONTRIBUTING.md) · [Русский](README.ru.md)

**PM 2.6** · [Start](skills/project-start/SKILL.md), [resume](skills/project-manager-skill/SKILL.md) and [audit](skills/project-doc-audit/SKILL.md) with one plan. When you [prepare a full release](METHOD.md#4-keep-enough-information-to-resume), check what the reader will receive, including the parts that stayed the same.

## Try it in one message

Paste this fictional case into a chat. No setup, files or plugins required.

```text
Help me resume a project. Check the plan against the evidence.
Tell me what I can rely on, what is still open, and the next step.
Answer here only.

Goal: send an approved April sales report.
Plan: "Ready to send."
Evidence: I approved draft 2 using export A. Draft 3 uses export B.
Both exports were called April.csv. Only draft 2 was checked.
Can I send draft 3?
```

**Example reply**

> Hold draft 3. Your approval covers draft 2 with export A. Check which export belongs in the April report. If B is the right one, reconcile draft 3 against B and get approval for that version before sending.

The same filename can hide a change that matters. [Try it on your own project →](QUICKSTART.md#use-your-own-project)

## What do you need today?

| Ask your agent | What to expect |
| --- | --- |
| “Help me start.” | A useful first result, a way to check it, and only the questions that affect the work. |
| “Where did we leave off?” | A read-only answer grounded in the files and decisions you supplied. |
| “Continue.” | The next authorized piece of work, its checks, and an updated plan. A missing input holds up only the work that needs it. |
| “What did we miss?” | A read-only comparison of promises, actual results and evidence, including work you may be repeating. |
| “Close this stage.” | Evidence of what was checked, delivered and accepted, with any outstanding work still visible. |

**Do I need a skill?** To check one shipping charge, give the agent the quote and the calculation. To find out whether *every* quote includes shipping, ask for an [audit](skills/project-doc-audit/SKILL.md). PM 2.6 helps you [choose what to read and when to use a skill](METHOD.md#what-to-read-and-when-to-use-a-skill). Required checks still apply in both cases.

## When should the agent stop?

The first review catches a double deduction. The agent fixes it. The next review finds a missing order. Should it keep going?

**Allow one full readiness review and at most one retry per result.** After a second failure, the agent stops fixes and checks on that result, records the evidence and proposes a different approach. You decide whether to restart. [Try the example](examples/financial-analysis/README.md#what-if-the-second-review-fails) or [read the rule](METHOD.md#when-to-stop-reviewing).

## Try a worked example

Each fictional case includes a prompt you can try, two illustrative replies and a plan entry you can reuse.

- **[Move 120 notes](examples/software-development/README.md)** · Every ID survived. Why does one link open the wrong note?
- **[Check an April report](examples/financial-analysis/README.md)** · One order balances, yet the total is off by 500.
- **[Compare three suppliers](examples/research/README.md)** · One shipping price is missing. How much could it change the decision?

**What does a passing test tell you?** [Two successful runs](examples/software-development/README.md#would-the-release-check-run) can miss a failure on a supported Python version. In a [second case](examples/software-development/README.md#did-the-rerun-prove-a-fix), the same code fails on Monday and passes on Tuesday. Find the difference and decide what the test should measure.

## Install the optional skills

Use the [short prompt](QUICKSTART.md#use-your-own-project) in any chat. If you use an agent such as Codex or Claude Code, you can also install the guides for starting, resuming and auditing projects. Run this in your project folder with Git and Node.js 22.20 or newer.

```sh
npx skills add jeerom/one-person-team
```

Choose the skills, your agent and project scope when prompted. Each skill can be used on its own. [See the commands for one skill or all three](QUICKSTART.md#install-with-the-skills-cli) or [download the complete 2.6 kit](https://github.com/jeerom/one-person-team/releases/download/v2.6/one-person-team-pm2.6.zip).

## Help improve the method

What happened when you reopened a project in a new chat? [Share a small, anonymized example](https://github.com/jeerom/one-person-team/issues/new) or [pick a first task](https://github.com/jeerom/one-person-team/issues?q=is%3Aissue%20is%3Aopen%20label%3A%22good%20first%20issue%22). The [contribution guide](CONTRIBUTING.md) shows what makes a report useful. Please keep private files and conversations out of public issues.

**PM 2.6** · [Sources and acknowledgments](SOURCES.md) · [CC BY 4.0 for the guides and examples, MIT for the skills](LICENSE)
