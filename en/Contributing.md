[简体中文](参与贡献) | **English**

Contributions are welcome! You can help without writing code.

## Ways to help

| How | Where |
|---|---|
| Report a problem | Use **Copy summary** in **Service status → Show details** or `/wincu doctor` (**Connection diagnostics**), use **Copy diagnostics** under **Environment check** in `wcu-settings web`, or prepare the diagnostics file per [Reporting Issues](Reporting-Issues), then [open an issue](https://github.com/Yu-tao-Li/dsh-computer-use-win/issues/new) |
| Suggest an idea | [Ideas discussions](https://github.com/Yu-tao-Li/dsh-computer-use-win/discussions/categories/ideas) |
| Share how you use it and how it compares | [Show and tell](https://github.com/Yu-tao-Li/dsh-computer-use-win/discussions/categories/show-and-tell), or [the comparison with the official Computer Use](https://github.com/Yu-tao-Li/dsh-computer-use-win/discussions/175) |
| Answer other people's questions | [Q&A discussions](https://github.com/Yu-tao-Li/dsh-computer-use-win/discussions/categories/q-a) |
| Help test experimental features | For example remote Windows (WinRM, [#101](https://github.com/Yu-tao-Li/dsh-computer-use-win/issues/101)), headless Firefox BiDi, or standalone AI harnesses: report real-environment findings in the matching issue or discussion |
| Improve the documentation and wiki | See [Editing the wiki](#editing-the-wiki) below |
| Contribute code | See [Contributing code](#contributing-code) below |

## Contributing code

1. For larger changes, open an issue or a discussion first to describe the idea and avoid duplicate work.
2. Fork the repository and create a branch from `main`.
3. Set up the environment as described in the [Development Guide](Development-Guide) and make your changes.
4. Before committing, check:
   - run the relevant tests (`WCU_TEST_SUITES` or `WCU_TEST_SHARD` for faster runs), ideally the full `npm test` plus `npm run check:pack`;
   - after changing `client/src`, run `npm run build:client` and commit `mcp/client.js`;
   - after changing tool descriptions or schemas, run `node test/measure-tool-context.mjs --write` to update `docs/tool-context-sizes.json`;
   - keep Chinese and English UI strings (`client/strings/zh.json` and `en.json`, currently 1,294 keys each) and bilingual docs in strict parity;
   - follow the [Glossary](Glossary) and use **Computer Use Win** as the brand name in prose (**Computer Use Win Browser Connector** for the browser extension; reserve **CUWin Plugin** strictly for the DSH Desktop UI toggle and engine label; zero legacy mixed-case spellings; keep `/wincu`, `mcp__wincu__`, `desktopEngine: "wincu"`, and `WCU_*` strictly for commands, protocol names, and config keys);
   - confirm no local machine paths, personal profiles, or credentials leak into code, tests, fixtures, or docs.
5. Open a pull request that says what changed, why, and how you verified it. Reference related issues with `#number`.

Keep the runtime free of dependencies, and don't bypass safety checks in `mcp/policy.mjs`, `hardGate`, stopping, or read-only states. The project is released under the [MIT license](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/main/LICENSE); third-party components are listed in [THIRD_PARTY.md](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/main/THIRD_PARTY.md).

## Editing the wiki

If you can't edit the wiki directly, suggest changes in an issue or discussion.

### Structure

- Chinese pages live in `zh/` and English pages in `en/`, one to one. When you change one language, please update the other too.
- Each folder has its own `_Sidebar.md` and `_Footer.md`; `Home.md` at the root is the bilingual home page.
- The page name is the file name. Chinese pages use Chinese names (such as `快速开始`), and English pages use hyphenated English names (such as `Quick-Start`).
- To edit locally:

  ```powershell
  git clone https://github.com/Yu-tao-Li/dsh-computer-use-win.wiki.git
  ```

### Writing conventions

- **The first line switches language**: Chinese pages start with `**简体中文** | [English](English-page-name)`, English pages with `[简体中文](Chinese page name) | **English**`.
- **No level-1 headings**: GitHub shows the page name as the title, so the body starts at `##`.
- **Links**: inside the wiki link only to existing page slugs `[text](Page-Name)`, and for anchors `[text](Page-Name#heading)`. To turn a heading into an anchor, lower-case it, remove punctuation and replace spaces with `-`.
- **Notes**: use a block quote starting with `> **Note**:` (`> **注意**：` in Chinese).
- **Images**: reference images from the main repository, with addresses like `https://raw.githubusercontent.com/Yu-tao-Li/dsh-computer-use-win/main/assets/…`.
- **UI text and branding**: write button and option names in **bold**, matching the [Glossary](Glossary) and UI verbatim (such as **CUWin Plugin**, **Service status**, **Connection diagnostics**, **Environment check**, **Keep PC awake during tasks**, **Trusted sites**, **Task notes**, **Export Replay Report**); use `code format` for code, setting keys, error codes and commands.
- **Only released behavior**: content follows the current release, and every statement must be traceable to code, documents or issues. Mark anything uncertain as "experimental" or "not yet confirmed", and leave no placeholder text or local paths.
- **Write for users**: say how to do something first, then why; link technical details to the main repository's documents instead of repeating them in the wiki.
- **Version**: the footer states which plugin version the wiki covers; please update it together with each new release.

## Related pages

[Development Guide](Development-Guide) · [Architecture](Architecture) · [Glossary](Glossary)
