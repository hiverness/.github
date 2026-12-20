# Security policy

## What counts

hiverness tools let a Claude Code session merge, push or post only with your approval. **The approval gate is a
security boundary.** Anything that gets a gated action through without a matching approval is a vulnerability:
a bypass of the approval hook, a forged or replayed approval, an answer applied to the wrong question, or a way for
one session to act under another's grant. So is anything that leaks credentials or tokens, or runs code that a
page, issue or tool output planted.

## Reporting

Report privately through GitHub's private vulnerability reporting: open the affected repo's **Security** tab and
choose **Report a vulnerability**. Please don't open a public issue, PR or discussion about it.

Include the version (`claude plugin list`), the host (macOS, Linux, WSL), the steps to reproduce, and what you saw
against what you expected.

## What to expect

We aim to acknowledge a report within 7 days, and to keep you updated until it's fixed. Once a fix is released we
publish an advisory, crediting you unless you'd rather not be named.

## Supported versions

Only the latest release of each plugin gets fixes. Turn on auto-update or run `claude plugin marketplace update session-orchestration`, then `claude plugin update <plugin>@session-orchestration`, to stay on it.
