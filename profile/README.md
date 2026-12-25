# hiverness

Tools for running many AI coding sessions together: one session per task, a coordinator that keeps track of them,
shared project memory, and approvals that stay with you.

- **Today**: the tools install as Claude Code plugins, and the coordinator is a Claude Code session. Task sessions run
  on Claude Code, or on Gemini through
  [Google's Antigravity CLI](https://github.com/hiverness/session-orchestration/blob/main/plugins/session-orchestration/features/gemini.md).
  GitHub works out of the box.
- **Direction**: accounts from Claude, Gemini, OpenAI (not supported yet) and others should become interchangeable
  sources of models and tokens, so we prefer designs that aren't tied to one provider.
- **Planned**: teams working across many computers through one shared hub, and GitLab and Linear beside GitHub. See the
  [roadmap](https://github.com/hiverness/.github/blob/main/ROADMAP.md).

## Repos

| Repo | What it is |
|---|---|
| [session-orchestration](https://github.com/hiverness/session-orchestration) | A Claude Code plugin marketplace with two plugins. **session-orchestration**: a coordinator session starts one session per task, passes on your answers, and shows what each one is doing and waiting on, in a pane beside the chat; a hook lets a merge or a post through only with your approval. **project-memory**: what one session learns, the next one knows (project memory, a `/graduate` pass into the docs, friction cases, deferred tasks, guards for background sessions), with or without a coordinator. |

**Planned:** [congregation](https://github.com/hiverness/congregation), the hub where coordinators from many
computers meet (Phase 3). An always-on server, not an AI session, that routes tasks and questions between them: the first allowed answer wins, and every answer goes in an audit log, on a phone-first dashboard.

**Not published:** hivemind, the coordinator app: a separate app that hosts the coordinator and task sessions. You don't need it.

## How they fit

New to the words? See
[What do the names mean?](https://github.com/hiverness/.github/blob/main/profile/FAQ.md#what-do-the-names-mean)

```
you ── pane / phone ──> coordinator ──> task sessions (one per task; code tasks end in a PR)
                            │  Claude Code sessions read and add to the project memory
                            └── link ──> another person's coordinator
                            └── congregation, the hub (planned) <── the group's dashboard
```

- **project-memory** is the base. It works on its own in any project, and session-orchestration installs it too.
- **session-orchestration** runs a coordinator on each person's computer, under that person's own account. It starts
  the task sessions, relays your answers, and holds back merges and posts until you approve them, from the pane or
  your paired phone.
- **congregation**, the hub (planned), sits above several coordinators, one per person. It routes work and questions and shows who
  answered. Each computer's own user still approves its merges and posts.

## Install

You need Claude Code to install and run the coordinator, whichever agent does the tasks:

```
claude plugin marketplace add hiverness/session-orchestration
claude plugin install session-orchestration@session-orchestration   # the coordinator, with project-memory
claude plugin install project-memory@session-orchestration          # or memory alone
```

Then start a session in a project folder and say *coordinate this project*. It runs in the Claude Code CLI and the
desktop app, on macOS and Linux (both tested in CI; Windows through WSL), and needs bash, git, jq and python3; `gh`,
signed in, if your tasks are GitHub issues and PRs. Gemini task sessions also need Google's `agy` CLI, signed in on
an AI Pro subscription. Setup trouble or a first-run question: see the
[FAQ and troubleshooting](https://github.com/hiverness/.github/blob/main/profile/FAQ.md).

## Roadmap

What's planned across the repos: [ROADMAP.md](https://github.com/hiverness/.github/blob/main/ROADMAP.md).

## Contributing

Issues and PRs go to the repo they're about. Each repo's README lists its checks; CI runs them all. MIT licensed.
See [CONTRIBUTING](https://github.com/hiverness/.github/blob/main/CONTRIBUTING.md),
[SUPPORT](https://github.com/hiverness/.github/blob/main/SUPPORT.md) and, for an approval-gate bypass or other
vulnerability, [SECURITY](https://github.com/hiverness/.github/blob/main/SECURITY.md).
