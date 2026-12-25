# FAQ and troubleshooting

## Before you install: check the prerequisites

```
claude --version && git --version && jq --version && python3 --version && bash --version | head -1
gh auth status
```

Each line should print a version (`gh auth status` matters only if your tasks are GitHub issues and PRs). A missing one: install it with your package manager (`brew install jq`,
`sudo apt install jq`, …) and run the check again.

## What do the names mean?

- **Coordinator**: the AI session you talk to. It starts task sessions, passes on your answers and tracks what each one
  is doing and waiting on. Each person runs their own.
- **Task session**: an AI session that works on one task and reports to the coordinator. Some docs say *worker*.
- **Pane**: the coordinator's panel beside the chat. It shows tasks, sessions, PRs and pending decisions, with
  approvals as buttons.
- **Project memory**: notes on decisions and pitfalls that one session writes and later ones read. The
  **project-memory** plugin provides it, with or without a coordinator.
- **Approval gate**: the hook that lets a merge or a post through only with your approval, in coordinated projects and
  sessions.
- **Hub**: the planned always-on server that will route tasks and questions between people's coordinators. It is a
  program, not an AI session. **congregation** is its repo; *hub server* means the same thing.
- **Department**: in the hub's plan, one person's coordinator and its task sessions, connected to the hub.
- **Coordinator app** (hivemind): a separate app that hosts the coordinator and task sessions, and shows approvals in its own
  inbox instead of the pane. It isn't published, and you don't need it. Some docs say just *the app*.

## Is it only for Claude?

No, but you need Claude Code today: the tools install as Claude Code plugins, and the coordinator is a Claude Code
session. Task sessions can also run on Gemini, through Google's Antigravity CLI (`agy`), signed in on an AI Pro
subscription. You choose the model for each kind of task; releases and research can't run on Gemini. A Gemini session
loads no plugins and can't ask you through the pane; it reports when its run ends. Details:
[Gemini workers](https://github.com/hiverness/session-orchestration/blob/main/plugins/session-orchestration/features/gemini.md).

## Which code hosts and trackers work?

GitHub works out of the box. Jira, Bitbucket and Forgejo need an adapter and a CLI of your own
([plugin README](https://github.com/hiverness/session-orchestration/blob/main/plugins/session-orchestration/README.md)).
GitLab and Linear are planned: see the [roadmap](../ROADMAP.md).

## Which systems work?

macOS and Linux, both tested in CI on every PR. Windows works through WSL (below). The plugins run in the Claude
Code CLI and the desktop app.

## Setup failed or stopped halfway

- **`claude plugin install` can't find the plugin**: add the marketplace first
  (`claude plugin marketplace add hiverness/session-orchestration`), then install.
- **"coordinate this project" does nothing**: the plugin isn't loaded in that session. Run `claude plugin list`; if
  it's there, start a new session (plugins load at session start).
- **Setup complains about the folder**: start the session in the project's folder (or a folder above its repos),
  not in your home directory, and say *check the coordination setup*: setup reports what's missing and fixes what
  it can.
- **No terminal tab opens**: setup found no terminal it can open tabs in, so it prints the command for you to run.
- **No pane beside the chat**: in a narrow terminal, type `/coordinator` to open it. Otherwise run `/reload-plugins`
  and look for the `session-orchestration` tools in `/mcp`. The desktop app needs version 2.1.286 or later, and has no
  pane over WSL. Without the pane the coordinator still works, and asks you in plain text.
- **Still stuck**: open an issue (see [SUPPORT.md](../SUPPORT.md)) with `claude plugin list`, your OS and setup's
  output.

## WSL

- Install Claude Code, git, jq and python3 **inside** the Linux distro, not only on Windows.
- Check that the Linux tools come first on `PATH`: `which claude python3` should print paths under `/usr` or your
  Linux home, not `/mnt/c/...`. A Windows one ahead of the Linux one is the most common WSL failure.
- Keep projects in the Linux file system (`~/...`), not under `/mnt/c`: git and file watching are much slower there.

## How do I stay up to date?

Turn on auto-update for the marketplace, or now and then run `claude plugin marketplace update session-orchestration`, then `claude plugin update <plugin>@session-orchestration`. Only the latest release gets
fixes.
