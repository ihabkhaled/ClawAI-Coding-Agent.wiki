> Mirrored from [`docs/wiki/product/README.md`](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/wiki/product/README.md). Edit it there; this page is regenerated on every push to main.

# Product

What this answers: what the ClawAI Coding Agent is, who it is for, what it does and does not do, and where each part of that is written down. Part of the [project wiki](Home).

## The short version

A VS Code extension (id `clawai.clawai-coding-agent`) that puts a chat and a coding agent in the editor and connects to a ClawAI account. By default it asks before it changes anything. The same agent also runs from a terminal (`clawai -p "<task>"`) and as a library (the SDK). Version 1.148.0.

## Where the product is written down

| Question                             | Home                                                              |
| ------------------------------------ | ----------------------------------------------------------------- |
| What it is, users, non-goals         | [docs/PRODUCT.md](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/PRODUCT.md)                               |
| What each feature does and why       | [feature pages](Features), 94 of them                |
| How to use it, step by step          | [user guide](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/guide/README.md), [README](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/README.md) |
| What it promised and where it stands | [requirements register](Requirements)                |
| Who pays for what, plans and limits  | [business](Business)                                 |
| Words used                           | [glossary](Glossary)                                        |
| What was decided, and why            | [decisions](Decisions)                               |
| Where it is going                    | [roadmap](Roadmap)                                   |

## Flagships

The areas the product is known for, each with a page: approvals and undo ([permission modes](Features-permission-modes-approvals)), AUTO routing and compare ([models](Features-models-routing-compare)), plans, goals and specs ([task plan](Features-task-plan-goals-flagship), [specs](Features-specs)), more than 200 connectable platforms ([connect a platform](Features-connect-a-platform)), and the command line and SDK ([headless CLI](Features-headless-cli), [SDK](Features-sdk)).

## Limits

- Public marketing pages for features live on the ClawAI website, not in this repository. _Unknown - ask the owner and record the answer._ (Which features have one.)
- Revenue per feature is not recorded here; see [business](Business).

## Where the code and tests are

`package.json` (manifest), `src/` (code), `tests/unit/` (tests), `docs/parity/SURFACE_INVENTORY.md` (every command, setting and view with its test evidence).

Review when: a release adds or removes a feature area, or a feature changes from off to on by default.

Last verified 2026-12-24.
