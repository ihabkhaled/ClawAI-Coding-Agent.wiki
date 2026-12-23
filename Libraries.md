> Mirrored from [`docs/wiki/libraries/README.md`](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/wiki/libraries/README.md). Edit it there; this page is regenerated on every push to main.

# Libraries

<!-- akinator:generated:begin -->
<!-- Rewritten on every run; write outside this block. -->

One page per declared dependency. Each page opens with generated facts -
versions, manifests, the files that import it - followed by curated
sections for why we chose it, how we use it, what it did to us and what an
upgrade needs. A section still holding the gap marker is an open question
for the owner - ask, then record the answer in place of the marker.

## Libraries (22)

| Library                                 | Ecosystem | Version    | Kind    | Used in   | Page                                                                                   |
| --------------------------------------- | --------- | ---------- | ------- | --------- | -------------------------------------------------------------------------------------- |
| @homebridge/node-pty-prebuilt-multiarch | npm       | `^0.14.1`  | runtime | 1 file    | [homebridge-node-pty-prebuilt-multiarch.md](Libraries-homebridge-node-pty-prebuilt-multiarch) |
| @playwright/test                        | npm       | `^1.62.0`  | dev     | 39 files  | [playwright-test.md](Libraries-playwright-test)                                               |
| @types/cross-spawn                      | npm       | `^6.0.6`   | dev     | 0 files   | [types-cross-spawn.md](Libraries-types-cross-spawn)                                           |
| @types/node                             | npm       | `^24.0.0`  | dev     | 0 files   | [types-node.md](Libraries-types-node)                                                         |
| @types/vscode                           | npm       | `^1.106.0` | dev     | 0 files   | [types-vscode.md](Libraries-types-vscode)                                                     |
| @vitest/coverage-v8                     | npm       | `5.1.2`    | dev     | 0 files   | [vitest-coverage-v8.md](Libraries-vitest-coverage-v8)                                         |
| @vscode/test-electron                   | npm       | `^3.1.0`   | dev     | 3 files   | [vscode-test-electron.md](Libraries-vscode-test-electron)                                     |
| @vscode/vsce                            | npm       | `^4.1.1`   | dev     | 0 files   | [vscode-vsce.md](Libraries-vscode-vsce)                                                       |
| chromium-bidi                           | npm       | `0.4.33`   | runtime | 0 files   | [chromium-bidi.md](Libraries-chromium-bidi)                                                   |
| cross-spawn                             | npm       | `^7.1.1`   | runtime | 3 files   | [cross-spawn.md](Libraries-cross-spawn)                                                       |
| esbuild                                 | npm       | `^0.28.1`  | dev     | 8 files   | [esbuild.md](Libraries-esbuild)                                                               |
| eslint                                  | npm       | `^9.39.4`  | dev     | 0 files   | [eslint.md](Libraries-eslint)                                                                 |
| eslint-plugin-import-x                  | npm       | `^4.18.1`  | dev     | 1 file    | [eslint-plugin-import-x.md](Libraries-eslint-plugin-import-x)                                 |
| eslint-plugin-security                  | npm       | `^4.0.1`   | dev     | 1 file    | [eslint-plugin-security.md](Libraries-eslint-plugin-security)                                 |
| jszip                                   | npm       | `^3.10.1`  | runtime | 6 files   | [jszip.md](Libraries-jszip)                                                                   |
| node-pty                                | npm       | `^1.1.0`   | runtime | 1 file    | [node-pty.md](Libraries-node-pty)                                                             |
| playwright-core                         | npm       | `^1.62.0`  | runtime | 12 files  | [playwright-core.md](Libraries-playwright-core)                                               |
| prettier                                | npm       | `^3.9.6`   | dev     | 3 files   | [prettier.md](Libraries-prettier)                                                             |
| typescript                              | npm       | `6.0.3`    | dev     | 2 files   | [typescript.md](Libraries-typescript)                                                         |
| typescript-eslint                       | npm       | `^8.74.0`  | dev     | 2 files   | [typescript-eslint.md](Libraries-typescript-eslint)                                           |
| vitest                                  | npm       | `5.1.2`    | dev     | 749 files | [vitest.md](Libraries-vitest)                                                                 |
| zod                                     | npm       | `^4.6.7`   | runtime | 180 files | [zod.md](Libraries-zod)                                                                       |

Regenerate with: `python skills/akinator/scripts/extract_libraries.py --write` - when a dependency is added, removed
or repinned, or when imports move.
<!-- akinator:generated:end -->

What this answers: one page per dependency - why it was chosen and what it did to us (generated by the libraries extractor, `python skills/akinator/scripts/extract_libraries.py`).

Part of the [project wiki](Home). One canonical home per fact -
link to it, never copy it. Current truth, history and future intent are
kept apart and labelled.

## How to read this page

This page is the curated "why" for the libraries declared in `package.json` (7 runtime, 15 dev). Each
library has its own page in this folder with generated facts and four curated sections (why, how we
use it, pitfalls, upgrade notes). Where the reason for a choice is not written anywhere, the section
holds the gap marker; this page is the overview and keeps the open questions at the end. `package.json`, the lockfile and
`context/stack.md` are authoritative for versions.

## Runtime libraries

These ship in the extension or the CLI. `scripts/package-audit.mjs` keeps the list explicit: adding a
production dependency fails the audit until that list is edited on purpose.

**[zod](Libraries-zod)** `^4.6.7`

- Why: everything that crosses a boundary is parsed, not trusted: backend responses, webview messages,
  config files, saved state, tool arguments.
- Here: `src/backend/contracts.ts` (`.loose()`, so a field the backend adds is not a failure), local
  records and process starts (`.strict()`), the webview message union, plugin and MCP manifests. about 180 files.
- Bit us: 1.116.0 found the deprecated `message` option; it is `error` now. JSON Schemas under
  `schemas/` can drift from the Zod sources, so `tests/unit/clawai-json-schemas.test.ts` compares the
  property sets both ways.

**[playwright-core](Libraries-playwright-core)** `^1.62.0`

- Why: the `browser.page` tool and attach-browser need a real Chromium driver.
- Here: about 7 MB of what was a 10 MB bundle. `esbuild.mjs` turns it into the lazy file
  `dist/playwright-runtime.js`, required on first browser use, so activation parses about 3 MB. The CLI
  and SDK keep it external. Chromium itself is not shipped: users run
  `npx playwright-core install chromium`. `browsers.json` is copied from the package at build.
- Bit us: bundle weight. `tests/unit/sdk-lazy-imports.test.ts` fails if the library becomes an eager import.
  Keep it on the same minor as `@playwright/test` (both `^1.62.0`; installed `1.62.0`).

**[node-pty](Libraries-node-pty)** `^1.1.0` and **[@homebridge/node-pty-prebuilt-multiarch](Libraries-homebridge-node-pty-prebuilt-multiarch)** `^0.14.1`

- Why: `process-supervisor-service.ts` keeps dev servers and long jobs in a pseudo-terminal.
  Linux loads the homebridge package; other systems load `node-pty`. Why two packages and not one:
  `node-pty` ships Windows and macOS prebuilds, the homebridge one carries the Linux multiarch
  fallback ([BASELINE_EVIDENCE](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/parity/BASELINE_EVIDENCE.md)). Why homebridge for Linux: _Unknown - ask the owner and record the answer._
- Here: `esbuild.mjs` copies both `prebuilds` folders into `dist/prebuilds`.
- Bit us:
  1. `npm ci` fails on Windows with Node 24: the homebridge postinstall spawns with `EINVAL` and leaves
     `node_modules` deleted. Use `npm ci --ignore-scripts` (CI does).
  2. If a native `build/Release` `.node` file exists, `npm run build` stops with "No loader is configured for
     .node files". Delete that `build/` folder; never supply a native build
     ([setup-a-fresh-worktree](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/skills/setup-a-fresh-worktree/SKILL.md)).
  3. Windows Smart App Control can block `.node` binaries and stop local test runs. CI is then the gate
     ([TESTING](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/TESTING.md)).

**[jszip](Libraries-jszip)** `^3.10.1`

- Why: pure JavaScript zip read and write, with no native build.
- Here: reads plugin archives (`plugin-archive.ts`: every path must stay inside the plugin, entries are
  inflated as a stream and cut off at the size budget, so a small zip cannot expand into gigabytes);
  writes evidence archives with fixed timestamps and order so equal input gives equal bytes; and the
  release-parity script.
- Bit us: nothing recorded. There is no direct `yazl` or `yauzl`. They arrive only through
  `@vscode/vsce` as dev dependencies (`yazl` 2.5.1, `yauzl` 3.4.0 in the lockfile).

**[cross-spawn](Libraries-cross-spawn)** `^7.1.1` (types: [@types/cross-spawn](Libraries-types-cross-spawn))

- Why: Windows `.cmd` and `.bat` tools do not spawn through plain `child_process` (fix of 2026-08-15, with
  inherited host config folders so `gh`, `npm` and `docker` work).
- Here: bounded command runner, MCP stdio transport, process terminator, SDK command tool. Because it is
  CommonJS and the CLI and SDK are ES modules, `esbuild.mjs` adds a `require` shim banner. Its types
  return the general `ChildProcess`, so the code asserts the narrower stream type.
- Bit us: a new file that calls `spawn` fails `git-hardening.test.ts` until it is listed
  ([CI_FAILURES](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/CI_FAILURES.md), row 15).

**[chromium-bidi](Libraries-chromium-bidi)** `0.4.33` (exact)

- Why: _Unknown - ask the owner and record the answer._ No file in `src` or `scripts` imports it, no
  other package in the lockfile depends on it, and `playwright-core` declares no dependencies. It is on
  the audit's allowed runtime list and in the SBOMs since at least 0.52.0.

## Build, type and lint

**[esbuild](Libraries-esbuild)** `^0.28.1`: builds the extension, CLI, SDK and Playwright files (target `node20`,
no minify, source maps kept out of the VSIX). It has no `.node` loader, which is why the pty incident
above happens. It also runs in `scripts/`.

**[typescript](Libraries-typescript)** `6.0.3` (exact): `tsc --noEmit` only; esbuild does the emit. `strict`,
target ES2022. `tsconfig.sdk-types.json` emits the SDK declarations. Why the exact pin: _Unknown - ask the owner and record the answer._

**Types.** [@types/vscode](Libraries-types-vscode) `^1.106.0` (locked at 1.106.0) equals `engines.vscode`; raise both together. `package:audit` fails when they differ, and the older typings mean a call to an API newer than the floor does not compile.
[@types/node](Libraries-types-node) is `^24.0.0` while `engines.node` is `>=22.13.0` and CI and `ship` use Node 22. An API
that exists only in Node 24 would typecheck and fail at run time. This is a risk, not an incident.

**[eslint](Libraries-eslint)** `^9.39.4` and **[typescript-eslint](Libraries-typescript-eslint)** `^8.74.0`: flat config,
`strictTypeChecked` plus `stylisticTypeChecked`, `--max-warnings=0`, `complexity` 12, `max-lines` 500,
`no-console`. The 2026-11-28 upgrade (1.116.0) found 38 real issues, fixed with no behaviour change:
zod `error` for `message`, DNS `order: 'verbatim'`, real `vscode.Disposable` objects, a real
`ViewColumn`, and Playwright waits that actually wait.

**[eslint-plugin-import-x](Libraries-eslint-plugin-import-x)** `^4.18.1`: used under the alias `import`;
`import/order` (alphabetical, blank lines between groups) and `import/no-cycle`. Import order follows 4.18.

**[eslint-plugin-security](Libraries-eslint-plugin-security)** `^4.0.1`: registered in `eslint.config.mjs`. Nine
`security/*` rules are `error` and two (`detect-object-injection`, `detect-non-literal-fs-filename`) are `off`, with the reason in
[secure-every-change](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/skills/secure-every-change/SKILL.md).

**[prettier](Libraries-prettier)** `^3.9.6`: `format:check` is part of `npm run check`. Config: single quotes,
trailing commas, width 100, LF.

## Test and package

**[vitest](Libraries-vitest)** `5.1.2` and **[@vitest/coverage-v8](Libraries-vitest-coverage-v8)** `5.1.2` (both exact):
unit and integration tests (1009 test files under `tests/unit`, 17 under `tests/integration`, counted 2026-12-24), v8 coverage with an 85 percent floor on listed
the files listed in `vitest.config.ts` (150 on 2026-12-24). `coverage:scope` reads tracked files, so a new file must be staged first.

**[@playwright/test](Libraries-playwright-test)** `^1.62.0`: the webview lane and the real VS Code lane;
needs `npx playwright install chromium`. **[@vscode/test-electron](Libraries-vscode-test-electron)** `^3.1.0`:
`npm run test:host` downloads the declared VS Code and checks activation.

**[@vscode/vsce](Libraries-vscode-vsce)** `^4.1.1`: builds the VSIX (`scripts/package-extension.mjs`) and backs
`vsce ls` in `package:audit`. 1.116.0 pinned patched `glob` and `minimatch` through `overrides`; 1.145.0
keeps only the `minimatch` one, because vsce 4 no longer uses `glob`. The
release job runs `npx --yes @vscode/vsce publish --skip-duplicate` (not version-pinned) and, when `OVSX_PAT` is set, `npx --yes ovsx@1.4.0 publish --skip-duplicate` (pinned).

## Upgrade policy

No written policy was found. What the repository enforces:

- Install with `npm ci --ignore-scripts`. Never fix a failed install by building native code.
- The production dependency list is explicit (`package-audit.mjs`), and
  `tests/unit/runtime-licenses.test.ts` fails on a copyleft-only runtime dependency.
- `ci.yml` runs `npm audit --omit=dev --audit-level=high`. `security-scan.yml` runs
  `npm audit --audit-level=moderate` and OSV-Scanner on every push and weekly.
- Advisories are fixed in one batch: 1.116.0 closed 23 (dev tools only) and `npm audit` reported 0.
  1.145.0 closed the next 8 (dev tools only) by moving vsce to 4.1.1 and `semver` to 7.8.6; 0 again.
- After any upgrade run `npm run preflight` (Linux, unprivileged). The webview and host lanes run only
  on GitHub ([CI_FAILURES](https://github.com/ihabkhaled/ClawAI-Coding-Agent/blob/main/docs/CI_FAILURES.md)).
- Every change on `main` is a new minor version; a published version is immutable.

## Open questions

`.github` has no Dependabot configuration file and no `CODEOWNERS`.

Who triages dependency alerts, and how often is an upgrade batch planned?
_Unknown - ask the owner and record the answer._

Why are `typescript`, `vitest`, `@vitest/coverage-v8` and `chromium-bidi` pinned exactly?
_Unknown - ask the owner and record the answer._

Why is `chromium-bidi` a runtime dependency, and why homebridge for Linux pty?
_Unknown - ask the owner and record the answer._

Should the two disabled `eslint-plugin-security` rules come back?
_Unknown - ask the owner and record the answer._

Review when: `package.json` dependencies or `overrides` change, or a build, lint or release step that uses one changes.
Last verified: 2026-12-24 against version 1.148.0.
