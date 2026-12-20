# hiverness

Tools for running many Claude Code sessions together: one session per task, a coordinator that keeps track of them,
memory they all share, and approvals that stay with you.

## Repos

| Repo | What it is |
|---|---|
| [session-orchestration](https://github.com/hiverness/session-orchestration) | A Claude Code plugin marketplace with two plugins. **session-orchestration**: a coordinator session starts one session per task, passes on your answers, and shows what each one is doing and waiting on, in a pane beside the chat; a hook lets a merge or a post through only with your approval. **project-memory**: what one session learns, the next one knows (project memory, a `/graduate` pass into the docs, friction cases, deferred tasks, guards for background sessions), with or without a coordinator. |

**Planned:** [congregation](https://github.com/hiverness/congregation), the hub where coordinators and sessions from
many computers meet (Phase 3). An always-on server, not a Claude session, that routes tasks and questions between
them: the first allowed answer wins, and every answer goes in an audit log, on a phone-first dashboard.

## How they fit

```
you ── pane / phone ──> coordinator ──> task sessions (one per ticket, each ending in a PR)
                            │  every session reads and adds to the project memory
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

```
claude plugin marketplace add hiverness/session-orchestration
claude plugin install session-orchestration@session-orchestration   # the coordinator, with project-memory
claude plugin install project-memory@session-orchestration          # or memory alone
```

Then start a session in a project folder and say *coordinate this project*. It runs in the Claude Code CLI and the
desktop app, on macOS and Linux (both tested in CI; Windows through WSL), and needs bash, git, jq and python3; `gh`,
signed in, if your tasks are GitHub issues and PRs. Setup trouble or a first-run question: see the
[FAQ and troubleshooting](https://github.com/hiverness/.github/blob/main/profile/FAQ.md).

## Roadmap

What's planned across the repos: [ROADMAP.md](https://github.com/hiverness/.github/blob/main/ROADMAP.md).

## Contributing

Issues and PRs go to the repo they're about. Each repo's README lists its checks; CI runs them all. MIT licensed.
See [CONTRIBUTING](https://github.com/hiverness/.github/blob/main/CONTRIBUTING.md),
[SUPPORT](https://github.com/hiverness/.github/blob/main/SUPPORT.md) and, for an approval-gate bypass or other
vulnerability, [SECURITY](https://github.com/hiverness/.github/blob/main/SECURITY.md).
