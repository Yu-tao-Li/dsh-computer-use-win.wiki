[简体中文](参与贡献) | **English**

Contributions are welcome! You can help without writing code.

## Ways to help

| How | Where |
|---|---|
| Report a problem | Prepare the diagnostics file as described in [Reporting Issues](Reporting-Issues), then [open an issue](https://github.com/Yu-tao-Li/dsh-computer-use-win/issues/new) |
| Suggest an idea | [Ideas discussions](https://github.com/Yu-tao-Li/dsh-computer-use-win/discussions/categories/ideas) |
| Share how you use it and how it compares | [Show and tell](https://github.com/Yu-tao-Li/dsh-computer-use-win/discussions/categories/show-and-tell), or [the comparison with the official Computer Use](https://github.com/Yu-tao-Li/dsh-computer-use-win/discussions/175) |
| Answer other people's questions | [Q&A discussions](https://github.com/Yu-tao-Li/dsh-computer-use-win/discussions/categories/q-a) |
| Help test experimental features | For example remote Windows (WinRM): report results from real environments in [#101](https://github.com/Yu-tao-Li/dsh-computer-use-win/issues/101) |
| Improve the documentation and wiki | See [Editing the wiki](#editing-the-wiki) below |
| Contribute code | See [Contributing code](#contributing-code) below |

## Contributing code

1. For larger changes, open an issue or a discussion first to describe the idea and avoid duplicate work.
2. Fork the repository and create a branch from `main`.
3. Set up the environment as described in the [Development Guide](Development-Guide) and make your changes.
4. Before committing:
   - run the relevant tests, ideally the full `npm test`;
   - after changing `client/src`, run `npm run build:client` and commit `mcp/client.js` with it;
   - after changing tool descriptions or parameters, run `node test/measure-tool-context.mjs --write`;
   - change Chinese and English UI strings and documents together.
5. Open a pull request that says what changed, why, and how you verified it. Reference related issues with `#number`.

Keep the runtime free of dependencies, and don't bypass safety checks such as approvals, stopping and read-only states. The project is released under the [MIT license](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/main/LICENSE); third-party components are listed in [THIRD_PARTY.md](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/main/THIRD_PARTY.md).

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
- **Links**: inside the wiki write `[text](Page-Name)`, and for anchors `[text](Page-Name#heading)`. To turn a heading into an anchor, lower-case it, remove punctuation and replace spaces with `-`.
- **Notes**: use a block quote starting with `> **Note**:` (`> **注意**：` in Chinese).
- **Images**: reference images from the main repository, with addresses like `https://raw.githubusercontent.com/Yu-tao-Li/dsh-computer-use-win/main/assets/…`.
- **UI text**: write button and option names in **bold**, exactly as the settings page shows them; use `code format` for code, setting keys, error codes and commands.
- **Only released behavior**: content follows the current release, and every statement must be traceable to code, documents or issues. Mark anything uncertain as "experimental" or "not yet confirmed".
- **Write for users**: say how to do something first, then why; link technical details to the main repository's documents instead of repeating them in the wiki.
- **Version**: the footer states which plugin version the wiki covers; please update it together with each new release.

## Related pages

[Development Guide](Development-Guide) · [Architecture](Architecture) · [Glossary](Glossary)
