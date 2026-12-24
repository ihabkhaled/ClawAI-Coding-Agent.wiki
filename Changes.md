> Mirrored from [`docs/wiki/changes/README.md`](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/wiki/changes/README.md). Edit it there; this page is regenerated on every push to main.

# Changes

What this answers: what changed in the product, release by release, and where the full change records live. Part of the [project wiki](Home).

## Where changes are written

| What                                          | Home                                                                         |
| --------------------------------------------- | ---------------------------------------------------------------------------- |
| Every release, newest first                   | [CHANGELOG.md](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/CHANGELOG.md) (1.0.0 to 1.148.0; 1.113 is not in it) |
| One big change, with before, after and why    | [docs/changes/](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/changes/) (four records, below)                        |
| The story of the project in eras              | [timeline](History-timeline)                                           |
| Decisions that came with a change             | [decisions](Decisions)                                          |
| Failures of the release gate, and the fix     | [docs/CI_FAILURES.md](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/CI_FAILURES.md)                                  |
| Per-release detail for 1.98.0 and 1.99.0 only | [docs/releases/DETAILED_CHANGELOG.md](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/releases/DETAILED_CHANGELOG.md)  |

## Change records

| Date       | Record                                                                                                             | What                                                                             |
| ---------- | ------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------- |
| 2026-12-05 | [security and opt-in tools](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/changes/2026-12-05-security-and-opt-in-tools.md)                                 | Repositories only narrow; spending and watching tools off by default             |
| 2026-12-05 | [feature backlog wiring](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/changes/2026-12-05-feature-backlog-wiring.md)                                       | Which backlog items were built and which were left unwired                       |
| 2026-12-22 | [licence and copyright notice](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/changes/2026-12-22-licence-and-copyright-notice.md)                           | Apache 2.0 with the Commons Clause, visible notice                               |
| 2026-12-23 | [bulk feature release](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/changes/2026-12-23-bulk-feature-release.md)                                           | The backlog and the competitor items released together                           |
| 2026-12-24 | [safer defaults and parallel conversations](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/changes/2026-12-24-safer-defaults-and-parallel-conversations.md) | Sandbox on by default, private files everywhere, several conversations at once   |
| 2026-12-24 | [a fake backend for the editor tests](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/changes/2026-12-24-fake-backend-for-the-editor-lane.md)                | The editor tests sign in with no account; they found the wrong server at sign-in |

## Latest releases

- **1.151.0 (2026-12-24):** the sign-in form shows the saved server; a helper agent falls back to another model; `--prompt-file`; a commit that changes code without a document is refused.
- **1.148.0 (2026-12-23):** the context meter shows what the window holds, not every step's total; a workspace search answers within a time limit ([ADR 0020](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/adr/0020-a-workspace-search-answers-within-a-time-limit-with-what-it-found.md), [ADR 0022](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/adr/0022-the-context-meter-shows-what-the-window-holds-not-what-every-step-sent.md)).
- **1.147.0 and 1.146.0:** never published. 1.147.0 stopped at the notices check ([lesson](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/memory/README.md)).
- **1.145.0 (2026-12-22):** the licence change.
- **1.141.0 to 1.144.0 (2026-12-05):** the changelog text is a placeholder; see [drift](Drift).
- **1.140.0 (2026-12-05):** repositories only narrow what the agent may do.

## Limits

- The changelog is written by the release tooling plus hand edits; where it disagrees with the code, the code wins and the disagreement is in [drift](Drift).

Review when: a release is published, a change record is added, or the changelog format changes.

Last verified 2026-12-24.
