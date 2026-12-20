# FAQ and troubleshooting

## Before you install: check the prerequisites

```
claude --version && git --version && jq --version && python3 --version && bash --version | head -1
gh auth status
```

Each line should print a version (`gh auth status` matters only if your tasks are GitHub issues and PRs). A missing one: install it with your package manager (`brew install jq`,
`sudo apt install jq`, …) and run the check again.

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
- **No tab or pane opens**: setup found no terminal it can open tabs in, so it prints the command for you to run.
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
