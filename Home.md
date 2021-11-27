Personal fork of [denolehov/obsidian-url-into-selection](https://github.com/denolehov/obsidian-url-into-selection) for stuff I wanted to do with the plugin (code linting, optimization, minor changes, behavior changes, fixing things with the url parsing, more settings), and I didn't want to bother the original author with a lot of issues

I'll probably make a PR when I'm satisfied with my changes, but don't expect one soon as I'm working on other projects at the moment

## Todo

Notably not comprehensive of my plans, but will add things here whenever I notice or remember them

- [ ] Improve ctrl+v hotkey behavior (issues [#22](https://github.com/denolehov/obsidian-url-into-selection/issues/22#issue-892074128) and [#25](https://github.com/denolehov/obsidian-url-into-selection/issues/25))
- [ ] Add settings toggles for the core functionality: pasting links on text & addding text to links
- [ ] [Don't run link generation when pasting over existing links](https://github.com/denolehov/obsidian-url-into-selection/issues/22#issuecomment-873312703)
- [ ] Improve url parsing & fallback regular expression
  - Note the [default fallback](https://github.com/06000208/obsidian-url-into-selection/blob/bced5469fa99afcad31b2501ea089f682a36ddbd/src/setting.ts#L18) mentioned [here](https://github.com/denolehov/obsidian-url-into-selection/issues/22#issuecomment-841871441) may be the source of issues with url parsing

The following is a list of non-urls that should fail parsing when pasted on text, but don't

- `<% tp.file.cursor() %>`
- `test test.test`
- `test:test`
- `date:gggg-[W]ww`

## Resources

- https://regexr.com/
- https://eslint.org/
- https://www.typescriptlang.org
- https://github.com/obsidianmd/obsidian-sample-plugin
- https://forum.obsidian.md/t/plugins-mini-faq/7737

Credit to [Markdown All In One](https://marketplace.visualstudio.com/items?itemName=yzhang.markdown-all-in-one):

- [paste()](https://github.com/yzhang-gh/vscode-markdown/blob/908d7ba5465a203e4299f346c179211d992ef468/src/formatting.ts#L242)
- [URL Validation](https://github.com/yzhang-gh/vscode-markdown/blob/908d7ba5465a203e4299f346c179211d992ef468/src/formatting.ts#L259-L305)