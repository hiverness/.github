# hiverness roadmap

What's planned across the hiverness repos: from one person's AI coding sessions on one computer to teams on many, and
from GitHub to GitLab and Linear. Horizons, not dates:

- **Now**: being worked on, or in an open PR.
- **Next**: first in line once Now lands.
- **Later**: wanted, but waits on something named in the item, or is still to be decided.

The hub's plan, phase by phase, is in
[docs/hub-design.md](https://github.com/hiverness/session-orchestration/blob/main/docs/hub-design.md); the
[FAQ](profile/FAQ.md#what-do-the-names-mean) explains the names used here. Bugs and
smaller work live in each repo's issues, such as
[session-orchestration's](https://github.com/hiverness/session-orchestration/issues).

Last updated: 2026-12-25.

## Direction: not tied to one provider

Accounts from Claude, Gemini, OpenAI and others should become interchangeable sources of models and tokens. This is a
principle for decisions, not a scheduled item: when we choose between designs, we prefer the one that isn't tied to
one provider. Today the coordinator runs on Claude Code, and task sessions run on Claude Code or on Gemini through
Google's Antigravity CLI (`agy`). OpenAI isn't supported yet.

## Who does what

Three parts share the work; the [FAQ](profile/FAQ.md#what-do-the-names-mean) says what each one is.

| Part | Runs | Does | Today |
|---|---|---|---|
| [congregation](https://github.com/hiverness/congregation) | one per group | Routes tasks and questions between people's coordinators. | Planned: Phases 3 and 4 below. |
| [session-orchestration](https://github.com/hiverness/session-orchestration) | on each person's computer | Splits work into sessions, and picks each one's model and account by how much of the usage limit is left. | Works. It weighs the limits when a session starts, for each kind of task you give a list of models; it picks the account too with `features.accounts` on, but not yet in hivemind. Without hivemind, it also resumes a session after the 5-hour limit resets. |
| hivemind | on each person's computer | Runs and shows the sessions, waits for limit resets, and moves a stopped session to what session-orchestration picks. | Works for its owner; not published, and optional. Moving a stopped session is partly built: only between the two usage limits of Google's `agy`, and hivemind still chooses the target itself. |

**Proposed, not in the hub design yet:** each computer would tell congregation only "has room" or "running short", so
that work can go to someone with room. It would never send accounts or usage numbers.

## Now

| Item | Repo | Issue |
|---|---|---|
| **Hold a pane answer until its gate has run.** A held answer can be sent before its approval gate has checked it. PR [#360](https://github.com/hiverness/session-orchestration/pull/360) is open and reviewed; it needs changes and a rebase. @Worple. | session-orchestration | [#346](https://github.com/hiverness/session-orchestration/issues/346) |
| **GitLab support.** Merge requests, approvals and CI in the pane, with GitLab's CLI, `glab`, behind the same approval gate as `gh`. PR [#364](https://github.com/hiverness/session-orchestration/pull/364) is open and reviewed; it needs approval-gate fixes and a rebase. @Worple. | session-orchestration | [#1](https://github.com/hiverness/session-orchestration/issues/1) |
| **Fixes from daily use.** Tasks that land on a local branch (PR [#362](https://github.com/hiverness/session-orchestration/pull/362)), sessions missing from the status in a project with no tracker (PR [#363](https://github.com/hiverness/session-orchestration/pull/363)), and the issue list on an old `gh` (PR [#361](https://github.com/hiverness/session-orchestration/pull/361)). All three are open and reviewed, and need changes and a rebase. @Worple. | session-orchestration | [#355](https://github.com/hiverness/session-orchestration/issues/355), [#356](https://github.com/hiverness/session-orchestration/issues/356), [#357](https://github.com/hiverness/session-orchestration/issues/357), [#358](https://github.com/hiverness/session-orchestration/issues/358), [#359](https://github.com/hiverness/session-orchestration/issues/359) |

## Next

| Item | Repo | Issue |
|---|---|---|
| **One signed approval record.** Every answer source (a pane click, a phone tap, later the hub) makes the same record: the action, a hash of the exact content it approves, the session, an expiry and the signing key, all signed. The approval hooks check that record instead of matching text. Step 1 of the hub plan. | session-orchestration | none |
| **The hub (Phase 3).** A small always-on program, not an AI session, built on Node 22 and SQLite. It routes tasks and questions between coordinators, keeps the queues and timeouts, lets the first allowed answer win and logs every answer. Its web dashboard sits behind GitHub login and is built for a phone first. The repo owns the API contract (`/api/v1`, the message kinds, the signed record's format) and publishes it as JSON Schema with fixtures, so the plugin tests against it without a running hub. Done when someone answers on a phone, everyone sees "answered by @x", and the answer is in the audit log. Owned by @Worple. Waits on the signed approval record. | [congregation](https://github.com/hiverness/congregation) | none |

## Later

| Item | Repo | Issue |
|---|---|---|
| **Departments on the hub (Phase 4).** The hub becomes one more transport for links, the plugin's coordinator-to-coordinator messages, behind `features.hub`. Each transport gets its own doc, the way each host has one. Tasks and results go over both transports and pass through the same send gate. A control from the hub (model, effort, permission mode) must pass the department's own policy, and `bypassPermissions` is never accepted from it. Done when a dashboard task reaches a department within about two minutes, its person accepts it on the pane, and the PR shows on the dashboard. Waits on Phase 3. | session-orchestration | none |
| **Judgement on the hub (Phase 5), to be decided.** The hub calls a model once per judgement (splitting a ticket, picking an owner, writing a summary) and sends the result to a person as a proposal. It is built only if using Phases 3 and 4 shows the need, and who pays for the model calls is settled first. | [congregation](https://github.com/hiverness/congregation) | none |
| **Hub notifications, to be decided.** Web Push or a self-hosted ntfy, sending only a count and a link. | [congregation](https://github.com/hiverness/congregation) | none |
| **Linear support.** Linear as a tracker: its issue keys, status and links. @Worple. | session-orchestration | [#2](https://github.com/hiverness/session-orchestration/issues/2) |
| **WSL checks in setup.** Setup's check finds a Windows `claude` or `python3` ahead of the Linux one on `PATH`, and any missing tool. | session-orchestration | none |
