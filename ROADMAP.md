# hiverness roadmap

What's planned across the hiverness repos. Horizons, not dates:

- **Now**: being worked on.
- **Next**: first in line once Now lands.
- **Later**: wanted, but waits on something named in the item, or is still to be decided.

The hub's plan, phase by phase, is in
[docs/hub-design.md](https://github.com/hiverness/session-orchestration/blob/main/docs/hub-design.md). Bugs and
smaller work live in each repo's issues, such as
[session-orchestration's](https://github.com/hiverness/session-orchestration/issues).

Last updated: 2026-12-04.

## Now

| Item | Repo | Issue |
|---|---|---|
| **Finish the move to hiverness.** The repo now lives at `hiverness/session-orchestration`, but its README, install command, plugin manifests and licenses still name the old owner. One PR updates them. Until it lands, the old URLs redirect. | session-orchestration | none |
| **Hold a pane answer until its gate has run.** A held answer can be sent before its approval gate has checked it. In progress, @Worple. | session-orchestration | [#346](https://github.com/hiverness/session-orchestration/issues/346) |

## Next

| Item | Repo | Issue |
|---|---|---|
| **One signed approval record.** Every answer source (a pane click, a phone tap, later the hub) makes the same record: the action, a hash of the exact content it approves, the session, an expiry and the signing key, all signed. The approval hooks check that record instead of matching text. Step 1 of the hub plan. | session-orchestration | none |
| **Approval-gate fixes.** A prompt given on the command line counts as typed by the user (#379). A later Yes can be checked against the wrong question (#380). | session-orchestration | [#379](https://github.com/hiverness/session-orchestration/issues/379), [#380](https://github.com/hiverness/session-orchestration/issues/380) |
| **Hub server (Phase 3).** A small always-on program, not a Claude session, built on Node 22 and SQLite. It routes tasks and questions between coordinators, keeps the queues and timeouts, lets the first allowed answer win and logs every answer. Its web dashboard sits behind GitHub login and is built for a phone first. The repo owns the API contract (`/api/v1`, the message kinds, the signed record's format) and publishes it as JSON Schema with fixtures, so the plugin tests against it without a running hub. Done when someone answers on a phone, everyone sees "answered by @x", and the answer is in the audit log. Owned by @Worple. Waits on the signed approval record. | [congregation](https://github.com/hiverness/congregation) | none |

## Later

| Item | Repo | Issue |
|---|---|---|
| **Departments on the hub (Phase 4).** The hub becomes one more transport for links, the plugin's coordinator-to-coordinator messages, behind `features.hub`. Each transport gets its own doc, the way each host has one. Tasks and results go over both transports and pass through the same send gate. A control from the hub (model, effort, permission mode) must pass the department's own policy, and `bypassPermissions` is never accepted from it. Done when a dashboard task reaches a department within about two minutes, its person accepts it on the pane, and the PR shows on the dashboard. Waits on Phase 3. | session-orchestration | none |
| **Judgement on the hub (Phase 5), to be decided.** The hub calls a model once per judgement (splitting a ticket, picking an owner, writing a summary) and sends the result to a person as a proposal. It is built only if using Phases 3 and 4 shows the need, and who pays for the model calls is settled first. | [congregation](https://github.com/hiverness/congregation) | none |
| **Hub notifications, to be decided.** Web Push or a self-hosted ntfy, sending only a count and a link. | [congregation](https://github.com/hiverness/congregation) | none |
| **GitLab support.** @Worple. | session-orchestration | [#1](https://github.com/hiverness/session-orchestration/issues/1) |
| **Linear support.** @Worple. | session-orchestration | [#2](https://github.com/hiverness/session-orchestration/issues/2) |
| **WSL checks in setup.** Setup's check finds a Windows `claude` or `python3` ahead of the Linux one on `PATH`, and any missing tool. | session-orchestration | none |
