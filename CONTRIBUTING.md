# Contributing to local-llm-net projects

Thanks for your interest in contributing. This guide applies to every local-llm-net repository that doesn't have its own CONTRIBUTING.md. Where a repository has its own guide, follow that one first.

For desktop and mobile apps, start with [Clowd](https://github.com/local-llm-net/clowd), [Clowd Mobile](https://github.com/local-llm-net/clowd-mobile), [Ukkin](https://github.com/local-llm-net/ukkin) and [HeyMate](https://github.com/local-llm-net/heymate). For developer tools, explore [Mullama](https://github.com/local-llm-net/mullama), [Llamafu](https://github.com/local-llm-net/llamafu), [llmdot](https://github.com/local-llm-net/llmdot) and [unillm](https://github.com/local-llm-net/unillm). For teaching and examples, see [zigllm](https://github.com/local-llm-net/zigllm).

Interested in voice or accessibility? [HeyMate testing tasks](https://github.com/local-llm-net/heymate/issues?q=is%3Aopen+label%3Atesting) cover microphones, native desktop controls and local model performance. Use disposable windows with invented text. Keep personal audio, clipboard data and private screenshots out of reports.

## Picking an issue

Browse open issues in each repository or visit the [local-llm-net roadmap board](https://github.com/orgs/local-llm-net/projects/1). Board items have a Priority (P0 is most urgent) and a Size:

- **S**: under two hours
- **M**: about a day
- **L**: several days

Look for these labels:

| label | meaning |
|---|---|
| `good first issue` | Small, well-defined, good for a first contribution. |
| `help wanted` | Maintainers would welcome a contribution. |
| `agent-ready` | Scoped with file pointers and acceptance criteria, so it is suitable for a coding agent (and for people who like a clear brief). |
| `integration` | Connects a project to another of our projects or to an outside tool. A good second issue once you know one codebase. |

Issues without `help wanted` usually need a maintainer decision, special hardware, or access to release credentials. You're welcome to comment on them, but please don't start a PR without checking first.

Quick links: [all good first issues](https://github.com/search?q=org%3Alocal-llm-net+is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22&type=issues) · [help wanted](https://github.com/search?q=org%3Alocal-llm-net+is%3Aissue+is%3Aopen+label%3A%22help+wanted%22&type=issues) · [agent-ready](https://github.com/search?q=org%3Alocal-llm-net+is%3Aissue+is%3Aopen+label%3Aagent-ready&type=issues) · [integration](https://github.com/search?q=org%3Alocal-llm-net+is%3Aissue+is%3Aopen+label%3Aintegration&type=issues). Not sure which project to start with? [Pick a track](https://github.com/local-llm-net) on the organisation page.

## Claiming an issue

Comment on the issue to say you're working on it, so two people don't do the same work. If you stop, say so in a comment. If a claimed issue has had no activity for two weeks, it's fine to ask whether you can pick it up.

## Making a change

1. Fork the repository and create a branch from the default branch, named after the issue, for example `fix/42-gguf-header-check`.
2. Keep the change focused on one issue. Small PRs get reviewed faster.
3. Run the project's build, test, lint and format commands before you push. Each repository's AGENTS.md (or CLAUDE.md) lists them, and they match what CI runs.
4. Add or update tests for behaviour you change. Several projects need model files or a GPU for some tests; if you can't run a test locally, say which ones in the PR.
5. Open a pull request that links the issue (`Fixes #42`) and says how you tested it. CI must pass before merge.

Commit messages should say what changed and why in plain English. If you used a coding agent, that's fine: you're responsible for understanding and standing behind every line in the PR.

## Credit

- **Contributor wall.** People whose work has landed in our public repositories appear on the contributor wall on the [local-llm-net profile](https://github.com/local-llm-net). It is refreshed every Monday.
- **Talent hub.** Once a pull request of yours is merged in a public local-llm-net repository, you can add a page to [local-llm-net/talent](https://github.com/local-llm-net/talent) that links your merged work. See [how to join](https://github.com/local-llm-net/talent/blob/main/JOINING.md).
- **Making it count.** [Standing out as a contributor](STANDING-OUT.md) has tips on making your work easy to find, on CVs and on writing about what you built.

## Design questions and ideas

If an issue needs a design choice, or you want to propose something new, start a thread in the project's Discussions under **Ideas** before writing a lot of code. Open questions that are already being discussed are posted there as RFCs.

## Questions

Ask in the project's Discussions under **Q&A**. There are no silly questions.

## Mentorship

local-llm-net runs a voluntary [Open Source Mentorship Programme](https://github.com/orgs/local-llm-net/discussions/2): review, help scoping work, and credit for people who want to grow by contributing. To join, introduce yourself in [Mentorship: introduce yourself](https://github.com/orgs/local-llm-net/discussions/1), or open a PR on a `good first issue` and mention that you'd like mentorship.

## Becoming a member

Invitations to the organisation's **Contributors** team are considered once someone has **at least four merged pull requests** here and has helped others (reviews, answers, triage). It's a judgement, not an automatic step. (The first three outside members of the team were invited earlier, at the maintainers' discretion; from then on, four merged pull requests is the minimum.) Access is per repository: members get triage access on the repositories where they have had pull requests merged, so they can label and close issues, request reviews and help steer pull requests there. When your first pull request is merged in another repository, you are added to that repository too. Membership is a thank-you, not an obligation, and you can leave at any time. Once you accept, you can choose to show your membership publicly on the organisation page.

## Security

Never report a security problem in a public issue, pull request or discussion. Instead, open the affected repository's **Security** tab and choose **Report a vulnerability**. Private vulnerability reporting is enabled on every public repository, and only the maintainers can see the report.

## Code of conduct

Everyone taking part is expected to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## Licence

By contributing, you agree that your contributions are licensed under the licence of the repository you're contributing to.
