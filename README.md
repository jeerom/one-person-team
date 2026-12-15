# One-Person Team

**Run a project with an AI agent and pick it up again in a fresh chat.**

One-Person Team is a lightweight project management method for solo work with AI. You set the goal, make the decisions that change it, and judge the result. The agent does the work, keeps one plan current, and shows what it checked. The plan stays with the project so you can switch chats or tools.

[Quick start](QUICKSTART.md) · [The method](METHOD.md) · [Worked examples](#try-a-worked-example) · [Русский](README.ru.md)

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

For a typo, just ask for the edit. Use the method when work spans sessions, versions or decisions.

## Try a worked example

Each fictional case shows a prompt, a reply that misses something, a reply using the method and an entry in the project plan. The replies are illustrations.

- **[Move 120 notes](examples/software-development/README.md)** · Every ID survived. Why does one link open the wrong note?
- **[Check an April report](examples/financial-analysis/README.md)** · One order balances, yet the total is off by 500.
- **[Compare three suppliers](examples/research/README.md)** · One shipping price is missing. How much could it change the decision?

## Use it again

Keep [the method](METHOD.md) with your project or use the [short prompt](QUICKSTART.md#use-your-own-project). Three optional [agent skills](QUICKSTART.md#optional-skills) cover starting, resuming and auditing. Everything here is plain text.

Tried it? Open an issue with a small, anonymized example. What did you ask, what did the agent miss or catch, and what did you still have to do yourself? Please leave out private files and conversations.

**PM 2.3** · [Sources and acknowledgments](SOURCES.md) · [CC BY 4.0 for the guides and examples, MIT for the skills](LICENSE)
