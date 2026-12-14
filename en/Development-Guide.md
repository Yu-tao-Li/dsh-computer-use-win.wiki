[简体中文](开发指南) | **English**

How to set up a development environment, run tests and builds, and how CI and releases work. Components and code structure are in [Architecture](Architecture).

## Setup

- Windows 10 or 11 (the desktop backend and most tests run only on Windows)
- Node.js 22 or newer (CI uses Node.js 24)
- Git

```powershell
git clone https://github.com/Yu-tao-Li/dsh-computer-use-win.git
cd dsh-computer-use-win
npm ci
```

The plugin has no third-party runtime dependencies. `npm ci` installs test dependencies: resolving the DSH bundle and starting real Node and Electron child processes through the official SDK.

## Common commands

| Command | What it does |
|---|---|
| `npm run selftest` | Runs `node mcp/server.mjs --self-test`, which checks `health` and takes one snapshot |
| `npm test` | Runs the full regression suite (`test/run-tests.mjs`) |
| `npm run mcp-test` | MCP protocol tests |
| `npm run e2e` | Notepad end-to-end test |
| `npm run build:client` | Builds `client/src` into `mcp/client.js` |
| `npm run check:client` | Checks that `mcp/client.js` matches the source |
| `npm run check:build` | Checks generated files |
| `npm run check:pack` | Checks the package contents |
| `npm run build:native` | Builds native components (`scripts/build-native.ps1`) |
| `node test/measure-tool-context.mjs --write` | Measures tool definition sizes again and writes `docs/tool-context-sizes.json` |
| `node assets/diagrams/render.mjs` | Regenerates the diagrams under `assets/diagrams/` |
| `node test/browser-bidi.mjs --live` | Live Firefox BiDi check |

## Tests

- `npm test` runs each test suite in its own process and its own temporary folder. v0.6.11 has 134 suites.
- Tests send no real mouse or keyboard input; suites that need a real UI only open and close their own fixture windows. The one check that sends real input, `test/input-hold-live.mjs`, runs separately.
- To run only some suites, list their names, separated by commas, in `WCU_TEST_SUITES`:

  ```powershell
  $env:WCU_TEST_SUITES = 'data-paths,observation-budget'; npm test
  ```

- `WCU_TEST_OUTPUT` sets the root folder for test output; the default is the system temp folder.
- Don't touch the mouse and keyboard while tests run, and don't use the fixture windows during tests.

## CI

GitHub Actions runs on `windows-latest`, see [`.github/workflows/ci.yml`](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/main/.github/workflows/ci.yml).

**The selftest job** runs once with Windows PowerShell 5.1 (`powershell.exe`) and once with PowerShell 7 (`pwsh.exe`):

1. `npm ci`, then download the Electron test runtime;
2. the isolated regression suite `npm test` (25-minute limit);
3. `npm run check:pack` to check the generated client and native artifacts;
4. a live Firefox BiDi check;
5. a real-input hold test for Low disruption mode;
6. a test of the legacy settings page transport.

**The host-integration job** checks compatibility and the approval flow on several DSH versions:

`0.1.0-rc.6`, `0.1.0-rc.7`, `0.2.1-rc.2`, `0.2.2-rc.1`, `0.2.2-rc.3`, `0.2.2-rc.5`, `0.3.0-alpha.1`

## Releasing

1. Update the version number and make sure `package.json`, `package-lock.json` and the version shown on the settings page agree.
2. Run `node test/measure-tool-context.mjs --write` to update the tool definition sizes.
3. Check with `npm pack --dry-run --json --ignore-scripts` that the package contains only the allowlisted runtime files.
4. Push a `vX.Y.Z` tag. The release workflow first runs full CI on that commit; when it passes, it publishes to npm with npm trusted publishing (OIDC, with provenance) and attaches the npm tgz to the GitHub Release.

The full checklist and the plugin market listing process are in [PUBLISH.md](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/main/PUBLISH.md).

## Development conventions

- **No runtime dependencies**: don't add npm dependencies to runtime code.
- **Rebuild after changing `client/src`**: run `npm run build:client` and commit the generated `mcp/client.js`.
- **Measure again after changing tool definitions**: after changing tool descriptions or parameters, update `docs/tool-context-sizes.json`.
- **Keep Chinese and English in sync**: UI strings live in `client/strings/zh.json` and `en.json`, and most documents are bilingual; change both languages together.
- **Safety first**: new actions go through the approval and policy checks in `mcp/policy.mjs` and must not bypass the stopped, read-only or disabled states.
- **Let evidence speak**: an action can only report "sent"; confirming its effect takes another observation.

Background, pitfalls and performance data are in [docs/dev-notes.md](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/main/docs/dev-notes.md) (Chinese).

## Related pages

[Architecture](Architecture) · [Contributing](Contributing) · [Releases and Compatibility](Releases-and-Compatibility)
