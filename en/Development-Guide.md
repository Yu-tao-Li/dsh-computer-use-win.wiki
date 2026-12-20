[简体中文](开发指南) | **English**

How to set up a development environment, run tests and builds, and how CI and releases work. Component responsibilities and internals are in [Architecture](Architecture).

## Setup

- Windows 10 or 11 (the desktop backend and most tests run only on Windows)
- Node.js 22 or newer (CI uses Node.js 24)
- Git

```powershell
git clone https://github.com/Yu-tao-Li/dsh-computer-use-win.git
cd dsh-computer-use-win
npm ci
```

The plugin has no third-party runtime dependencies. `npm ci` installs test-only dependencies: parsing the DSH bundle and starting real Node and Electron child processes through the official SDK.

## Repository layout

| Folder / module | Contents |
|---|---|
| `mcp/` | Node runtime: MCP server (`server.mjs` / `wcu-mcp`), DSH adapter (`dsh-plugin.mjs`), tool catalog (`catalog.mjs`), plus multi-conversation scheduling (`activity.mjs`), cross-lane artifact bridge (`artifact-bridge.mjs`), lazy-loaded Firefox WebExtension transport (`browser-firefox-extension.mjs`), CaMeL taint (`camel-taint.mjs`), Connection diagnostics (`doctor.mjs`), multi-client extension Broker (`extension-broker.mjs`), human handoffs (`handoff-store.mjs`), OS dialog relay (`os-dialog-relay.mjs`), site recipes (`recipe-store.mjs`), local Web Settings UI and Environment check (`settings-web-ui.mjs` / `wcu-settings`), standalone settings store (`standalone-settings.mjs`), dormant-by-default multi-harness setup CLI (`wcu-install`), BEAP state graph (`state-graph.mjs`), engine mutual exclusion (`session-tools.mjs`), and offline Replay Reports (`turn-report.mjs`) |
| `client/` | DSH settings page and chat UI source (`src/`) plus symmetric **1,294**-key bilingual locale strings (`strings/zh.json`, `strings/en.json`) |
| `extension/`, `extension-firefox/`, `extension-host/` | **Computer Use Win Browser Connector** extensions (Manifest V3) for Chrome/Edge (`extension/`) and Firefox 142+ (`extension-firefox/`, Gecko ID `computer-use-win@computeruse.win`, 3-tab sidebar), plus C# / Node native hosts |
| `recipes/` | Built-in declarative pure-JSON public site recipe manifests |
| `scripts/` | PowerShell UIA desktop backend, takeover helper, C# sources for clipboard/OCR/native DLLs, elevated named pipe ACE helper (`harden-named-pipe.ps1`), Firefox extension verifier (`build-firefox-extension.mjs`), VM scripts, vision worker, and build/pack checks |
| `docs/` | Guides, `docs/tool-context-sizes.json` measurements, and `docs/wiki/` technical docs |
| `test/` | **291** isolated regression suites, DSH host compatibility fixtures, and shard planner `test/ci-shards.mjs` |

## Common commands

| Command | What it does |
|---|---|
| `npm run selftest` | Runs `node mcp/server.mjs --self-test`, checking `health` and taking one snapshot |
| `npm test` | Runs the full isolated regression suite (`test/run-tests.mjs`) |
| `npm run mcp-test` | MCP protocol tests |
| `npm run e2e` | Notepad end-to-end test |
| `npm run build:client` | Builds `client/src` into `mcp/client.js` |
| `npm run check:client` | Checks that `mcp/client.js` matches the source |
| `npm run check:firefox-extension` | Checks shared extension files and `extension-firefox/` sync |
| `npm run check:build` | Checks generated build outputs |
| `npm run check:pack` | Checks the allowlisted package contents, built client, and native artifacts |
| `npm run build:native` | Builds native components (`scripts/build-native.ps1`) |
| `node test/measure-tool-context.mjs --write` | Measures tool definition sizes and writes `docs/tool-context-sizes.json` |
| `node assets/diagrams/render.mjs` | Regenerates diagrams under `assets/diagrams/` |
| `node test/browser-bidi.mjs --live` | Live Firefox BiDi verification |

## Tests

- `npm test` runs each suite in its own process and temporary directory. `v0.7.1` contains **291** isolated suites (including `browser-firefox-extension` and `issue-187-pipe-user-dacl`; run `node test/run-tests.mjs --list` to print all suite names) and checks full parity across all **1,294** locale keys in `client/strings/en.json` and `zh.json`.
- Isolated suites send no real mouse or keyboard input; UI suites open and close only their own fixture windows. The one check that sends real input, `test/input-hold-live.mjs`, runs separately.
- To run specific suites, pass a comma-separated list in `WCU_TEST_SUITES`:

  ```powershell
  $env:WCU_TEST_SUITES = 'data-paths,observation-budget'; npm test
  ```

- To run a single weighted CI shard (scheduled by `test/ci-shards.mjs`), set `WCU_TEST_SHARD`:

  ```powershell
  $env:WCU_TEST_SHARD = '1/8'; npm test
  ```

- `WCU_TEST_OUTPUT` sets the root folder for test output; the default is the system temp folder.
- Don't touch the mouse or keyboard while tests run, and don't interact with fixture windows.

## CI

GitHub Actions runs **25 jobs** on `windows-latest` (9 host-integration jobs + 16 desktop regression shards), defined in [`.github/workflows/ci.yml`](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/v0.7.1/.github/workflows/ci.yml).

**`selftest` desktop shards (16 jobs)**: runs 8 parallel shards (`WCU_TEST_SHARD` `1/8` through `8/8`, planned by `test/ci-shards.mjs`) under both Windows PowerShell 5.1 (`powershell.exe`) and PowerShell 7 (`pwsh.exe`):

1. `npm ci --no-audit --no-fund` and Electron test runtime download;
2. isolated regression shard `npm test` (18-minute limit per shard);
3. shard `1/8` also runs the legacy settings transport contract (`WCU_SETTINGS_TEST_API=legacy`);
4. shard `2/8` also runs live Firefox BiDi verification (`node test/browser-bidi.mjs --live`);
5. shard `3/8` also runs the Low-disruption live input-hold check (`node test/input-hold-live.mjs`);
6. shard `4/8` also runs `npm run check:pack` to verify built client and native artifacts.

**`host-integration` matrix (9 jobs)**: installs real host fixtures and verifies compatibility metadata, real MCP bridge approvals, settings matrices, conversation replay, engine mutual exclusion, task-note recall, and the plugin hub across these 9 DSH versions:

`0.1.0-rc.6`, `0.1.0-rc.7`, `0.2.1-rc.2`, `0.2.2-rc.1`, `0.2.2-rc.3`, `0.2.2-rc.5`, `0.3.0-alpha.1`, `0.3.0-rc.2`, `0.3.0-rc.3`

## Releasing

1. Update version numbers and confirm `package.json`, `package-lock.json`, and the version displayed in Settings agree (single npm package `dsh-computer-use-win`).
2. Run `node test/measure-tool-context.mjs --write` to update `docs/tool-context-sizes.json`, then verify `npm run check:pack`.
3. Run `npm pack --dry-run --json --ignore-scripts` to confirm only allowlisted runtime files are packaged with no test artifacts, credentials, or local machine paths.
4. Push a `vX.Y.Z` tag. The release workflow runs full CI on that commit first, then publishes to npm with npm trusted publishing (OIDC with provenance) and attaches the npm tgz to the GitHub Release.

The full checklist and plugin market listing process are in [PUBLISH.md](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/v0.7.1/PUBLISH.md).

## Development conventions

- **No runtime dependencies**: don't add npm dependencies to runtime code.
- **Keep generated outputs in sync**: run `npm run build:client` after changing `client/src` and commit `mcp/client.js`.
- **Re-measure tool context**: after editing tool descriptions or schemas, update `docs/tool-context-sizes.json` with `node test/measure-tool-context.mjs --write`.
- **Bilingual parity, terminology, and branding**: keep all 1,294 keys in `client/strings/zh.json` and `en.json` and bilingual docs in sync, following the [Glossary](Glossary) across DSH Settings, the local Web Settings UI, and browser extensions (such as **Service status / Connection diagnostics / Environment check**, **Desktop control / Browser control**, **Task notes**, **Workflows & recipes**, **Progress overlay**, and **Privacy curtain**); use **Computer Use Win** (`computeruse.win`) as the product brand and **Computer Use Win Browser Connector** for the browser extension (Firefox Gecko ID is `computer-use-win@computeruse.win`; run `npm run check:firefox-extension` after changing shared extension files). Avoid generic shorthand in prose, keeping **CUWin Plugin** / **CUWin 插件** strictly for the DeepSeek Harness Desktop composer toggle and engine label (never legacy mixed-case spellings), and keeping `/wincu`, `mcp__wincu__`, `desktopEngine: "wincu"`, and `WCU_*` strictly for protocol, command, and config identifiers.
- **Safety first and no local path leaks**: route new actions through `mcp/policy.mjs` (including `hardGate` rules enforced under Full Access) and `mcp/camel-taint.mjs`, never bypass stop, read-only, or disabled states, and never commit personal profiles or local machine paths.
- **Evidence-backed outcomes**: report unified four-state `v7` outcomes (`confirmed`, `unconfirmed`, `pending`, `rejected`); dispatched input alone never proves business completion without observation or assertions.

Background, pitfalls, and performance notes are in [docs/dev-notes.md](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/v0.7.1/docs/dev-notes.md) (Chinese).

## Related pages

[Architecture](Architecture) · [Contributing](Contributing) · [Releases and Compatibility](Releases-and-Compatibility)
