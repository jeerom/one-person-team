# Contributing to One-Person Team

The most useful feedback is a moment when your agent lost a requirement, repeated work, or helped you pick up where you left off. A short report in [Issues](https://github.com/jeerom/one-person-team/issues) is enough. You can also [choose a first task](https://github.com/jeerom/one-person-team/issues?q=is%3Aissue%20is%3Aopen%20label%3A%22good%20first%20issue%22).

## Try a case in a fresh chat

1. Pick a [worked example](README.md#try-a-worked-example) or the [two-session exercise](QUICKSTART.md#try-a-second-session). Use fictional data in a disposable project.
2. Give the agent only the inputs and the prompt. Keep the example answer aside until you have a result.
3. Check what it did, which evidence it used and where it stopped. Record any extra instruction you had to give.

## Share the result

Search for an existing issue first. Add your observation there or [open an issue](https://github.com/jeerom/one-person-team/issues/new) with a short, specific title. These four lines are enough for a useful report.

```text
Setup — tool, version, method revision and how you supplied the instructions
Request — the smallest prompt and fictional inputs that reproduce it
Expected — the result, check or limit that mattered
Observed — what happened and any correction you had to make
```

For example, “The agent ranked C first before I supplied the shipping cost. It should have kept R-2 open.” A result that worked as expected is useful too, especially on an agent we haven't tried.

Issues and pull requests are public. Omit private conversations, credentials, personal details, customer data and local paths. A short paraphrase is usually enough.

## Propose a change

For a typo or broken link, send a small pull request directly. For a change to the method, describe the problem in an issue first so we can agree on the intended behavior.

- Keep one change per pull request. Link the issue if there is one and explain how you checked the change.
- For a new example, include a self-contained prompt, a result readers can check, a plan entry and the decision left to the owner. Label fictional replies and distinguish them from observed runs.
- For a change to a skill, try the same request before and after the edit with the same model and settings. Include a nearby request that should stay simple. Check that the agent respects limits and can continue independent work when an input is missing.
- Check affected links in the rendered Markdown. Keep the no-install path working. If you edit a skill's packaging, compare its `LICENSE` with [the MIT text](skills/LICENSE).

Use the [project licenses](LICENSE) for contributions. The guides and examples use CC BY 4.0 and the skills use MIT. Only share material you have the right to contribute.
