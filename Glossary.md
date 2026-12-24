> Mirrored from [`docs/wiki/glossary.md`](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/wiki/glossary.md). Edit it there; this page is regenerated on every push to main.

# Glossary

What this answers: terms - the domain words a newcomer meets, and what each means here.

Part of the [project wiki](Home). One canonical home per fact -
link to it, never copy it. Current truth, history and future intent are
kept apart and labelled.

Rewritten 2026-12-24 for extension version 1.148.0. The terms are in one alphabetical list (punctuation and backticks ignored when sorting). Each term is defined once, in plain words, with a link to the page that owns the fact.
Some words have two meanings here (turn, receipt, grant, flagship, hook, marketplace, plan). Each meaning is listed under its own name. The feature pages are listed in [features](Features).

## A

- **ADR** - an architecture decision record in `docs/adr/`, numbered and never renumbered. See [ADR index](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/adr/README.md).
- **Advisor** - the agent asks a different model for a second opinion, without sending files. See [models](Features-models-routing-compare). For a full review by other models see **Model team**.
- **After-edit checks** - after the agent edits a file it is told which errors its edit added (up to 3 rounds per file), and your own formatter runs only if you turn it on. See [after-edit checks](Features-after-edit-checks).
- **Agent and Chat (the Run selector)** - Agent works in steps and may edit; Chat is a plain conversation. Compare and Compare + Judge are the other two choices. See [chat guide](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/guide/chat-and-agent.md).
- **Agents and Runs** - the side bar view that lists chats, sub-agents, background processes and schedules with Open, Stop and Show Approval Request. See [agents overview](Features-agents-overview).
- **Akinator** - the always-on pass that makes every change also update docs, wiki, skills, rules, context and memory. See [skill](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/skills/akinator/SKILL.md) and [ADR 0009](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/adr/0009-akinator-runs-on-every-change.md).
- **Approval card** - the "Approval required" card in the chat. It shows the real effect of the call (the full command, request, statement or typed text), with Approve, Reject, or **Always allow in this workspace** for routine access. See [permission modes](Features-permission-modes-approvals).
- **Approval mode (permission mode)** - how much the agent may do without asking: Plan, Ask for Approval (default), Auto Edit, Autonomous Scoped, Strict (`clawAI.permissionMode`). A repository setting can only make it stricter. See [permission modes](Features-permission-modes-approvals) and [PERMISSION_MATRIX](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/PERMISSION_MATRIX.md).
- **Ask from a code comment** - type a comment that ends in `AI!` (do it) or `AI?` (answer) and save the file; off by default (`clawAI.commentRequests.enabled`). See [comment requests](Features-comment-requests).
- **Attachment** - a file, image, document or voice note added to a message. Limits: 10 files, 25 MiB each, 50 MiB in total. See [vision and attachments](Features-vision-attachments-media).
- **AUTO** - the default routing mode (`clawAI.routingMode`). The backend picks a model for each message. See [models](Features-models-routing-compare).
- **Autonomous Scoped** - routine edits and commands inside the workspace go through; commit, push, delete and MCP calls still ask, and protected paths always ask. See [permission modes](Features-permission-modes-approvals).

## B

- **Backend** - the ClawAI services the extension calls under `/api/v1`. They own auth, sessions, entitlements, quota, routing, provider keys, inference and audit. See [API contracts](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/API_CONTRACTS.md).
- **Billed read** - reading an audio or video file as a transcript. It is billed to credit, capped at 15 MB, and never retried on purpose. See [files tool](Features-tool-file).
- **Branch (conversation)** - start a new conversation from any saved answer that carries everything up to it; the original is not touched. See [conversation branch](Features-conversation-branch).
- **Browser evidence** - the one report (steps, screenshots, errors) the conversation shows after the agent checks a page, kept 7 days by default (`clawAI.browserEvidence.retentionDays`). See [browser evidence](Features-browser-evidence).
- **`browser.page`** - a hidden browser on allowlisted hosts to click and check a web app. See [browser tool](Features-tool-browser).

## C

- **Cache read and cache write** - prompt-cache tokens. Cache write is shown in the token tooltip and usage dialog since 1.111.0, proven with fixtures only. See [PARTIAL_REMAINDERS](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/parity/PARTIAL_REMAINDERS.md).
- **Channel** - a signed webhook that drops alerts into a per-user inbox in the editor. The text is data, never run. See [channels](Features-channels-mobile-pairing).
- **Chat navigation** - find text in a conversation (Ctrl/Cmd+F), pin conversations, quote an answer, send code from an answer to a file, and bookmark answers. See [chat navigation](Features-chat-navigation).
- **Checkpoint** - a saved state of the files the agent changed (**Create Checkpoint**, **Restore a Saved Checkpoint…**); restoring can also rewind the conversation. See [edits](Features-edits-review-undo).
- **CI lanes** - Version, Quality, Unit and coverage, Extension host, Webview end-to-end and Runtime dependency audit, then Package VSIX. See [release page](Features-release-ship-ci).
- **CI watch** - wait for the checks of one exact commit and start bounded fix runs when they fail; off by default (`clawAI.ciWatch.enabled`), never merges. See [CI watch](Features-ci-watch).
- **ClawAI** - the AI platform this extension belongs to: a web app and backend services for accounts, plans, models, routing and history. See [PRODUCT](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/PRODUCT.md).
- **ClawAI Coding Agent (the extension)** - this VS Code extension, publisher `clawai`, id `clawai.clawai-coding-agent`. A chat and a coding agent in the editor. See [README](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/README.md) and [PRODUCT](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/PRODUCT.md).
- **`.clawai` folder** - project rules, notes, skills, specs, policy, agents, MCP config and ignore list, shared with a team. See [folder spec](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/CLAWAI_FOLDER_SPEC.md) and [context](Features-context-and-clawai-folder).
- **Cloud session** - a coding session on a chosen runner, repository and branch that you follow from the editor. See [scheduler](Features-scheduler-routines-cloud-runners).
- **`code.gates`** - run the project's checks with a short structured answer; `detect` and `report` only read. See [command tools](Features-tool-command-shell-process).
- **Code map** - a clickable map of steps that answers a question such as "how does sign-in work", with links checked against your files (**Draw a Code Map**). See [explain a symbol and code map](Features-explain-symbol-and-code-map).
- **Code review** - ask for a review of a selection or a whole change, with findings from several independent reviewer agents and a security review. See [code review](Features-code-review).
- **Compaction** - summarize a long conversation and continue in a new one; the original stays. See [long sessions](Features-long-sessions-recovery).
- **Compare** - send one prompt to two to five models and read the answers side by side. See [models](Features-models-routing-compare).
- **Connection (ClawAI connection)** - a platform you already connected on the ClawAI website, used by the agent through the ClawAI server with no token on this computer; every call still asks. Off by default (`clawAI.connections.useClawAiAccount`). Not the same as a **Platform** added in the editor. See [ClawAI connections](Features-clawai-connections).
- **Connection gateway** - the only screen shown before sign-in. See [UX guidelines](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/UX_GUIDELINES.md).
- **Context meter** - the line above the message box that shows how full the selected model's context window is, what fills it, and offers to summarize; no bar with AUTO routing. See [context meter](Features-context-meter).
- **Context mode** - which files go with a request: file, none, selection, smart or workspace. See [context](Features-context-and-clawai-folder).
- **Cost marks** - `$` to `$$$$`, or `0` for free, beside each model in the picker. A hint only; the send path stays the gate. See [billing](Features-billing-usage-receipts).
- **Credit (PAYG)** - the prepaid dollar allowance for paid cloud models. The platform owns it; the extension only recognizes its error codes. See [billing](Features-billing-usage-receipts).

## D

- **Daily report** - a local page of your own commits and conversations for one day; an AI summary only if you ask. See [daily report](Features-daily-report).
- **Debug mode** - describe a bug; the agent adds temporary tagged log lines, you reproduce it, it reads the evidence and fixes the proven cause; the extension removes every temporary line afterwards (**Start Debug Mode**). See [debug mode](Features-debug-mode).
- **Delivery minor** - every push to `main` is a release that bumps the second version number (1.90.0 to 1.91.0). See [RULES](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/RULES.md).
- **Desktop control** - built but not reachable yet: the agent operates an app inside a separate container with its own screen, never your own desktop; every action asks. See [desktop control](Features-desktop-screen).
- **Diagram file** - a draw.io, Excalidraw, Mermaid, PlantUML, Graphviz, D2, SVG or Structurizr file made on your computer. See [diagram files](Features-diagram-files); drawn-in-answer diagrams are in [diagrams and math](Features-diagrams-and-math).
- **Done check** - a real command, such as `tests=npm test`, that must pass before the agent may finish. See [headless CLI](Features-headless-cli).
- **Durable run journal** - the encrypted local record that lets a run resume after a restart. See [runs](Features-runtime-v2-runs).

## E

- **Effort mode** - LOW, MEDIUM, HIGH, MAX, XHIGH or ULTRA (default). Each sets a budget of model turns, tool calls, time and output for one run; ULTRA allows up to 100 model turns and 250 tool calls. See [runs](Features-runtime-v2-runs).
- **Entitlement** - what the user's plan allows. The backend decides it; the extension only shows it. See [billing](Features-billing-usage-receipts).

## F

- **Failure report** - an opt-in report of a failed run as codes, tool names, versions and counts, never code, prompts or file names; you can preview, view and delete them (`clawAI.diagnosticReports`). See [failure reports](Features-failure-reports).
- **Fallback model** - a model in `clawAI.fallbackModels` that takes over on a stubborn rate limit, spent credit or a busy provider. See [models](Features-models-routing-compare).
- **File creation** - turn text into a finished PDF, Word, Excel, PowerPoint or other document in the workspace (`clawAI.tools.createFilesEnabled`, off by default). See [file creation](Features-file-creation).
- **Fix with ClawAI** - start an agent run from a problem, a failed test, the last terminal failure or selected output, with the message, file and lines filled in. See [fix with ClawAI](Features-fix-with-clawai).
- **Flagship (delivery)** - `runtime.flagship`: a feature delivery that walks named stages (default ten, from discover to report) and resumes after interruption. See [plans and goals](Features-task-plan-goals-flagship).
- **Flagship (product)** - in the ClawAI monorepo, a numbered headline feature of the platform. The coding agent is flagship 11. See [business](Business).
- **Focus view** - a layout that shows only the conversation and the message box (`clawAI.viewDensity`, Ctrl+Alt+F). See [panel and commands](Features-webview-views-commands).
- **Follow the agent** - off by default: the editor opens each file the agent reads or changes; **keep the computer awake** is its twin. See [follow the agent](Features-follow-agent-and-keep-awake).
- **Front door** - the command **What Can I Do Here?**, which lists what ClawAI does in eight groups (Ask, Change, Review, Undo, Connect, Create, Automate, Settings) and runs the one you pick. See [front door](Features-show-features).

## G

- **Gap marker** - the exact line `_Unknown - ask the owner and record the answer._`. It marks a fact nobody knows yet. See [wiki index](Home).
- **Getting Started view and walkthrough** - a four-step setup checklist (sign in, open a folder, trust it, load models) and a nine-step first-run tour. See [UX](Ux).
- **Goal** - a statement with up to 12 checks (`runtime.goal`). The run cannot finish while a check is open; a waiver needs a reason. See [plans and goals](Features-task-plan-goals-flagship).
- **Goal mode** - state a goal, the checks that prove it, and three limits (turns 1 to 100, minutes 1 to 120, dollars 0.01 to 100); the agent works until the checks pass or a limit is reached (**Work Until My Checks Pass (Goal Mode)**). See [goal mode](Features-goal-mode).
- **Grant (approval)** - a remembered yes for one trusted workspace. It never weakens trust or secret exclusions. See [permission modes](Features-permission-modes-approvals).
- **Grant (output folder)** - an explicit permission to create or update files in a folder outside the workspace. See [workspaces](Features-workspace-worktrees).
- **Grant (tool)** - a switch that offers a tool to a run (`--allow-tools read,write,command,...`). The default is `read,git`. See [TOOLS](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/TOOLS.md).

## H

- **Headless CLI** - `clawai -p "task"`: one run with no editor. Exit codes: 0 done, 1 failed, 2 usage, 3 sign-in, 4 denied, 5 budget, 6 password change required, 130 cancelled. See [headless CLI](Features-headless-cli) and [HEADLESS](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/HEADLESS.md).
- **Hook (git)** - a repository script such as `.githooks/pre-commit`. Never skipped with `--no-verify`. See [release page](Features-release-ship-ci).
- **Hook (lifecycle)** - a command of yours that runs at set points of a run (run start and end, before and after a tool, an approval request, an interrupt, compaction, sub-agent start and end, a model switch), after policy has allowed the call. Read from your user settings only; a blocking hook that fails or times out refuses the action. See [plugins](Features-plugins-hooks).
- **`http.request`** - call your own API on allowlisted hosts. See [HTTP tool](Features-tool-http).

## I

- **Import from other coding agents** - find what Claude Code or Gemini CLI left in your project, tick what you want, import it into `.clawai`, and undo it later. See [import](Features-import-from-other-agents).
- **Inline completion** - experimental, off by default: code suggested at the cursor with the model you pick, on your plan allowance (`clawAI.inlineCompletion.enabled`). See [inline completion](Features-inline-completion).

## J

- **Judge (Compare + Judge)** - one more model ranks the compared answers with a winner, ranks and scores from 0 to 10. See [models](Features-models-routing-compare).

## K

- **`knowledge.context`** - the tool that indexes, reads and searches rules and docs, and returns the ones governing a task. See [knowledge](Features-knowledge-notes-memory).

## L

- **Lab** - release-readiness evidence and a weighted score under `docs/labs/`. See [baseline](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/labs/CURRENT_BASELINE.md).
- **Live agent check** - `npm run check:live`: the lane that proves the agent really codes. See [testing lanes](Features-testing-lanes-live-rounds).
- **Live round** - one scenario run against one model on a real backend, in a fresh workspace; assertions read the workspace. See [testing lanes](Features-testing-lanes-live-rounds).
- **Local, Cloud, Custom** - the three backend choices: `https://claw.local`, `https://claw-ai.co`, or your own `https` address. Backend and frontend are chosen separately. See [accounts](Features-accounts-and-sign-in).
- **Locale bundle** - a translated string file: `l10n/bundle.l10n.*.json` and `package.nls.*.json`. 13 locales: English plus 12 translations. See [localization](Features-localization-accessibility).
- **Local model** - a model served by Ollama or llama.cpp through the backend. See [models](Features-models-routing-compare).

## M

- **Marketplace (plugins)** - a signed catalog of plugins, listed in `clawAI.pluginMarketplaces`. See [plugins](Features-plugins-hooks).
- **Marketplace (Visual Studio)** - the Visual Studio Marketplace, publisher `clawai`. Open VSX is optional. See [PUBLISHING](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/PUBLISHING.md).
- **MCP** - Model Context Protocol servers. The agent calls their tools, with an approval for every call. See [MCP](Features-mcp); a server that needs a token is in [MCP tokens](Features-mcp-tokens).
- **Media creation** - make an image, an audio clip or a short video with a model of your account; every file uses your plan and asks first (`clawAI.tools.mediaCreationEnabled`, off by default). See [media creation](Features-media-creation).
- **Merge conflict resolution** - **Resolve Merge Conflicts** proposes a resolution for each Git conflict with its reason and applies it only after you review it. See [merge conflicts](Features-merge-conflicts).
- **Model team** - one or two other models review what the agent changed; your own model accepts, rejects or defers each remark, and you open the decision log. Off by default (`clawAI.modelTeam.enabled`, **Set Up Second-Opinion Models**). See [model team](Features-model-team).
- **Monorepo** - the parent ClawAI repository. This repository is mounted in it as the `apps/claw-coding-agent` submodule. It ships on its own; the monorepo only records a pointer. See [release page](Features-release-ship-ci).

## N

- **Needs You** - the sidebar view that lists waiting approvals and questions, and failed, slow or queued runs. See [panel and commands](Features-webview-views-commands).
- **Next message (suggested)** - one optional grey suggestion after an answer, accepted with Tab; off by default (`clawAI.suggestNextPrompt`). See [next prompt and side question](Features-next-prompt-and-side-question).
- **Notebook tools** - the agent can edit one cell of a Jupyter notebook without rewriting the file, and can run cells through the Jupyter extension. See [notebooks](Features-notebooks).
- **Notes (`workspace.notes`)** - the agent's own working notes, kept outside the workspace. See [knowledge](Features-knowledge-notes-memory).

## O

- **Orchestrate plan** - a JSON plan of staged agents run by `clawai orchestrate`; each stage ends in a gate the orchestrator runs. See [ORCHESTRATION](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/ORCHESTRATION.md).
- **Organization ceiling** - a limit set by an organization admin. Members can choose stricter modes, never looser. See [ADR 0003](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/adr/0003-permission-modes-under-an-organization-ceiling.md).
- **Output style** - how answers are written: default, concise, explanatory, learning, or your own file in `.clawai/output-styles/`. See [knowledge](Features-knowledge-notes-memory).

## P

- **Pairing** - linking the editor to a phone with a QR code. Pairing alone starts nothing; no mobile app uses it yet. See [channels](Features-channels-mobile-pairing).
- **Panel (webview)** - the ClawAI chat view: composer, timeline, compare cards. Plain HTML and CSS with a strict content policy. See [panel and commands](Features-webview-views-commands).
- **Parity program and parity row** - the register of 108 numbered features (F001 to F108) audited against real code. See [HANDOVER](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/parity/HANDOVER.md).
- **PKCE sign-in** - browser sign-in with a one-time loopback callback on `127.0.0.1`. The password never enters VS Code. See [accounts](Features-accounts-and-sign-in).
- **Plan comments** - open the plan as a document, comment on lines or edit them, and nothing runs until you approve (**Open the Plan to Comment and Approve**). See [plan comments](Features-plan-comments).
- **Plan mode** - read-only: the agent plans and changes nothing. Not the same as the Plan approval level, although both refuse writes. See [permission modes](Features-permission-modes-approvals).
- **Platform** - a ready-made entry (GitHub, Jira, Notion, AWS, PostgreSQL and more than 200 others) added with **Connect a Platform**. ClawAI shows the exact address or command, the publisher and the sign-in before it saves anything into your `clawAI.mcpServers` setting, and every use still asks. Not the same as a **Connection**. See [connect a platform](Features-connect-a-platform) and the groups [data](Features-platforms-data), [design](Features-platforms-design), [cloud](Features-platforms-cloud), [documents](Features-platforms-documents), [quality](Features-platforms-quality), [work](Features-platforms-work).
- **Platform workflow** - a ready-made job (26 of them) such as "Plan and code a ticket": pick the job and the platforms and an ordinary agent run opens (**Start a Platform Workflow**). See [platform workflows](Features-platform-workflows).
- **Plugin** - a bundle of skills, commands, hooks, MCP servers and agents installed from a marketplace, under approval and signature rules. See [plugins](Features-plugins-hooks).
- **`policy.json`** - project rules in `.clawai/policies/`. Rules can ask or deny, never allow; a deny beats an ask. See [context](Features-context-and-clawai-folder).
- **Private files** - files listed in `.clawai/ignore`, `.cursorignore`, `.aiexclude`, `.codeiumignore`, `.clineignore`, `.geminiignore` or `clawAI.exclude`: never opened, searched, listed, changed or sent by the agent's own file tools. A terminal command can still read them. See [private files](Features-private-files).
- **Project note** - a short fact about your project the agent may suggest after a run; saved only when you accept the exact text, in the editor's own storage, at most 50 notes of 500 characters (`clawAI.projectMemorySuggestions`). See [knowledge](Features-knowledge-notes-memory).
- **Prompt improver** - a button that rewrites a rough draft into a clearer request; you check it, can undo it and send it yourself. See [prompt improver](Features-prompt-improver).
- **Protected paths** - files that can run code later or change what the agent may do (editor tasks, git hooks, CI files, package scripts, the `.clawai` folder and the ignore files): a write always asks, in every mode, and you can add your own (`clawAI.protectedPaths`). See [protected paths](Features-protected-paths).
- **Provider outage** - what the agent does when a model provider is down or overloaded: it waits, retries and resumes. See [provider outages](Features-provider-outages).
- **Pull request review (automatic)** - off by default: ClawAI notices pull requests that wait for your review and shows findings that match real changed lines; it never merges. See [pull request review](Features-pull-request-review).

## Q

- **Quota and plan limit** - the allowance of a plan in a day, week or month. Hitting it stops a request at once with a plan-limit message. See [billing](Features-billing-usage-receipts).

## R

- **Receipt (context)** - the list of files included, left out or shortened for a request. See [context](Features-context-and-clawai-folder).
- **Receipt (token)** - the tokens a turn used, including cached reads and cache writes. An estimate, not billing truth. See [billing](Features-billing-usage-receipts).
- **Receipt (tool)** - tool dispatch keeps idempotency keys and receipts, so a repeated tool result is safe to replay. See [runs](Features-runtime-v2-runs).
- **Redaction** - tokens, passwords and keys replaced with `[REDACTED]` in logs, output and reports. See [sandbox and secrets](Features-sandbox-redaction-secrets).
- **Remote control** - send a command to this editor from ClawAI. Most commands ask locally; no answer in two minutes is a refusal. See [scheduler](Features-scheduler-routines-cloud-runners).
- **Resume** - continue a run or conversation after a break, or from another surface such as the web app. See [sessions guide](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/guide/sessions-and-history.md).
- **Review all changes** - **Show What ClawAI Changed**: one tab of every file the agent edited with its file tools, most important first, and undo one file or all; files changed by commands may be missing. See [review all changes](Features-review-all-changes).
- **Reviewed auto mode** - a second model you choose answers ordinary approvals (file edits, test runs); deletes, pushes, protected files and anything unclear still come to you, and you can see who approved what. Off by default (`clawAI.reviewedAutoMode.enabled`). See [reviewed auto mode](Features-reviewed-auto-mode).
- **Review my changes** - **Find Problems in My Git Changes**: read-only reviewers check uncommitted work or the whole branch before a push, with size and cost class shown first. See [review my changes](Features-review-my-changes).
- **Rewind** - delete every later message of a conversation and continue from one point (**Go Back to an Earlier Message…**). See [runs](Features-runtime-v2-runs).
- **Risk class (R0 to R4)** - the class policy gives each operation. For example MCP calls and flagship runs are R3. See [PERMISSION_MATRIX](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/PERMISSION_MATRIX.md).
- **Routine** - a cloud schedule that runs an agent prompt on a runner, or a shell command on a paired device. See [scheduler](Features-scheduler-routines-cloud-runners).
- **Routing mode** - AUTO, a manual model, or a goal: local models only, privacy first, fastest, strongest or lowest cost. See [models](Features-models-routing-compare).
- **Rules for some files (scoped rules)** - rule files in `.clawai/rules/` (and those other agents keep) that name the files they are for, loaded only when a matching file is in play (`clawAI.scopedRules`). See [scoped rules](Features-scoped-rules).
- **Run** - one agent job from start to a stated end: finished, failed or stopped. See [runs](Features-runtime-v2-runs).
- **Runner** - a machine you own and register to take jobs. ClawAI provides no hosted runners today. See [scheduler](Features-scheduler-routines-cloud-runners).
- **Runtime V2** - the current agent protocol: ordered events, tool results and resume. V1 is the older fallback used when the backend lacks V2. See [runs](Features-runtime-v2-runs).

## S

- **Sandbox** - optional confinement of agent commands (`bubblewrap`, `seatbelt` or `docker`), on by default in the editor where the computer has one, network off. See [sandbox and secrets](Features-sandbox-redaction-secrets).
- **Scheduled task** - a prompt that runs later or on a repeat, only while VS Code is open and the folder is trusted. Cron is supported since 1.87.0. See [scheduler](Features-scheduler-routines-cloud-runners).
- **SDK** - `dist/sdk.mjs`, with `createAgent` and `runAgent`, to drive the agent from other programs. See [SDK](Features-sdk).
- **Secret-file exclusion** - files like `.env` and `id_rsa` are never read, mentioned or attached. See [security](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/SECURITY.md).
- **SecretStorage** - VS Code's secure store. Sign-in tokens live there, keyed by a digest of the backend origin, never in settings or logs. See [AUTHENTICATION](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/AUTHENTICATION.md).
- **Ship** - `npm run ship`: the only way to `main`. It proves the commit on Linux, pushes, then watches CI. See [ADR 0008](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/adr/0008-ship-gate-ci-parity.md).
- **Show Usage** - the command that opens the usage dialog: day, week and month windows, per-session split, 30-day account breakdown, and organization usage for admins. See [telemetry page](Features-telemetry-diagnostics-feedback).
- **Side question** - a quick question answered outside the conversation. See [chat page](Features-chat-and-streaming) and [next prompt and side question](Features-next-prompt-and-side-question).
- **Skill (slash command)** - a markdown file in `.clawai/skills/` that becomes a `/command`; a repository cannot replace a built-in command (its skill shows as `repo-<name>`). See [knowledge](Features-knowledge-notes-memory) and [slash commands](Features-slash-commands).
- **Spec** - requirements, design and tasks written one file at a time in `.clawai/specs/<name>/`; you approve each, then tasks run one by one and are ticked only after their check passed (**New Spec**). See [specs](Features-specs).
- **Speed mode** - 1X, 1.5X or 2X. Sets how many file lookups run at once while context is gathered. It changes nothing else. See [chat guide](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/guide/chat-and-agent.md).
- **`ssh.read`** - read-only looks (uptime, disk, memory, processes, ports, containers, service status and logs) at servers you list in `~/.clawai/ssh-hosts.json`; off by default, every connection asks. See [ssh tool](Features-tool-ssh).
- **Steering** - a message sent while a run is active; it is queued and confirmed or refused with the reason. See [runs](Features-runtime-v2-runs).
- **Strict** - the label for `ENTERPRISE_LOCKED`. Asks about every action every time, reads included, and refuses elevation, production and destructive actions. See [ADR 0003](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/adr/0003-permission-modes-under-an-organization-ceiling.md).
- **Stuck run (repetition guard)** - the 3rd identical tool call is refused and the 8th ends the run as stuck. See [long sessions](Features-long-sessions-recovery).
- **Sub-agent and `agent.team`** - helper agents that run in parallel with less power than the lead: spawn, message, wait, result, cancel. A file `.clawai/agents/<name>.md` can narrow one. See [team page](Features-agent-team-orchestration).
- **Surface inventory** - the generated ledger with one row per command, setting, view, keybinding and tool. See [SURFACE_INVENTORY](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/parity/SURFACE_INVENTORY.md).

## T

- **`task.plan`** - the tool that keeps a step list with checks; a step with a check can be marked done only when the check passes. See [plans and goals](Features-task-plan-goals-flagship).
- **Telemetry (OTLP)** - opt-in export of run traces and metrics to your own collector. Off by default. See [telemetry page](Features-telemetry-diagnostics-feedback).
- **Thin client** - the design rule that the extension owns the experience and local execution, and the backend owns money and access. See [billing status](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/BILLING_ENTITLEMENT_INTEGRATION_STATUS.md).
- **Tool** - an action the agent can take. [TOOLS](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/TOOLS.md) lists 18 tools, each off until granted except read and git.
- **Turn (conversation)** - one message in the transcript, the unit that Alt+Up and Alt+Down step between. See [localization and accessibility](Features-localization-accessibility).
- **Turn (model)** - one model round trip inside a run. Effort budgets count them. See [runs](Features-runtime-v2-runs).

## U

- **Undo (last edit)** - **Undo ClawAI's Last Edit (One Step)** (Ctrl+Alt+Z) undoes one agent edit, up to 20 steps back. See [edits](Features-edits-review-undo).
- **Untrusted data** - text from the repository, web, pull requests, MCP or channels is quoted as data. It grants no tool or approval. See [threat model](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/THREAT_MODEL_RUNTIME_V2.md).

## V

- **`vision.describe`** - ask a vision model about an image. See [vision](Features-vision-attachments-media).
- **Voice dictation** - a microphone button in the composer turns speech into text; when it cannot, it says what will work instead. See [voice dictation](Features-voice-dictation).
- **VSIX** - the packaged extension file. CI builds it only after every gate is green, with checksums and software bills of materials. See [PUBLISHING](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/PUBLISHING.md).

## W

- **Wiki** - this folder, `docs/wiki/`, mirrored to the GitHub wiki. One home per fact. See [wiki index](Home).
- **Wolverine** - the self-healing loop from opt-in failure reports to tested fixes and releases. A program in progress on 2026-11-28, planned in the ClawAI monorepo. See [drift](Drift).
- **`workspace.command`, `process.watch` and `code.gates`** - run one program, keep a server or slow job running, and run checks with a short structured answer. See [command tools](Features-tool-command-shell-process).
- **`workspace.contract`** - check an API against an OpenAPI 3 or Postman v2 file with GET and HEAD only; off by default (`clawAI.tools.contractChecksEnabled`). See [contract tool](Features-tool-contract).
- **`workspace.files` and `workspace.file`** - one tool for reading, searching, creating, changing, deleting and moving files. The changelog says `files`; the generated catalog says `file`. See [file tool](Features-tool-file).
- **`workspace.git` and `workspace.pr`** - git reads and (with `git-write`) commits; view, review and merge pull requests with your approval. See [git tool](Features-tool-git) and [PR tool](Features-tool-pull-requests).
- **Workspace Trust** - VS Code's per-folder trust. In an untrusted folder the agent cannot collect context, change files or run commands. See [workspaces](Features-workspace-worktrees).
- **`workspace.web`** - web search, page read and crawl through the ClawAI research service. See [research tool](Features-tool-web-research).
- **Worktree** - a separate git checkout the agent or a sub-agent works in, so edits do not collide; a new one can get the git-ignored files named in `.worktreeinclude` and run your set-up command (**Manage Agent Worktrees** cleans up). See [workspaces](Features-workspace-worktrees) and [worktrees ready to run](Features-worktrees-ready-to-run).
- **Write scope** - a fence for where a headless agent may write (`--write-scope`, `--write-deny`). See [file tool](Features-tool-file).

## Z

- **Zero retention** - `clawAI.zeroDataRetention`: history stays in memory, and uploads, sharing, publishing, compare and file or media creation are refused locally. Editor only. See [zero retention](Features-zero-retention-privacy).

## Open questions

Which terms do users see in the interface that this glossary does not yet cover?
_Unknown - ask the owner and record the answer._

## Review when

- A feature page is added, renamed or removed in [features](Features), or a term in this list changes its meaning, default or link.
- A release adds a user-facing word to the interface or the changelog.

Last verified: 2026-12-24 against version 1.148.0.
