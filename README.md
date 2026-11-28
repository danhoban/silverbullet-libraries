# SilverBullet libraries

Themes and extensions for [SilverBullet](https://silverbullet.md) v3.

## Installation

Open **Workbench → Libraries** (or run `Library: Add Repository`) and add this repository:

```
github:danhoban/silverbullet-libraries@main/Library/Repository/danhoban.md
```

Then install any library below from the list. To install a single library without adding the repository, run `Library: Install` with its URI.

## Available libraries

| Library | What it is | URI |
|---------|------------|-----|
| [Tokyo Night](Library/danhoban/Themes/TokyoNight.md) | Tokyo Night themes: Night, Storm, Moon (dark) and Day (light) | `github:danhoban/silverbullet-libraries@main/Library/danhoban/Themes/TokyoNight.md` |
| [Frontmatter Collapse](Library/danhoban/Editor/FrontmatterCollapse.md) | Collapses the frontmatter form to a one-line bar that opens on hover | `github:danhoban/silverbullet-libraries@main/Library/danhoban/Editor/FrontmatterCollapse.md` |

## Layout

The repository mirrors a SilverBullet space, so every file lands at the same path when installed:

```
Library/
  Repository/
    danhoban.md                 # repository index (#meta/repository), lists every library
  danhoban/                     # namespace: everything installs under Library/danhoban/
    Editor/
      FrontmatterCollapse.md    # single-page library: docs + space-style
    Themes/
      TokyoNight.md             # library page (meta/library): docs + shared space-style
      TokyoNight/
        Night.md  Storm.md      # theme pages (meta/theme): palette only
        Moon.md   Day.md
```

## Adding a library

1. Create `Library/danhoban/<Area>/<Name>.md` with frontmatter:
   ```yaml
   ---
   name: Library/danhoban/<Area>/<Name>   # must equal the page path
   tags: meta/library
   description: One sentence.
   files:                                 # optional: extra pages/assets, relative to this page's folder
   - <Name>/Other.md
   requires:                              # optional: other libraries, relative or full URI
   - ../Fonts/Something.md
   ---
   ```
   Code goes in `space-lua` blocks, CSS in `space-style` blocks. Both only run from pages under `Library/`. A `space-lua` block that calls `tag.define`, `config.set` or `config.define` needs a `-- boot: true` line.
2. Add a `#meta/library/remote` entry for it to `Library/Repository/danhoban.md` (`name`, `author`, `description`, `website`, `uri`, and `requires` if any).
3. Add it to the table above.
4. Quote YAML values that contain `: `, such as descriptions.

### Themes

* A theme page is tagged `meta/theme` and needs `scheme: light` or `scheme: dark`, or it is ignored. `displayName`, `description` and a quoted `counterpart: "[[…]]"` link to its light or dark sibling are optional.
* Set SilverBullet's base variables on a plain `html { … }` rule (`--root-background-color`, `--root-color`, `--subtle-color`, `--ui-accent-color`, `--link-color`, the `--tone-*` and `--editor-code-*` colors…). Everything else derives from them.
* Prefix your own variables with the theme name (`--tokyonight-*`).
* Style elements only with SilverBullet's stable selectors (`.sb-line-h1`…`.sb-line-h6`, `.sb-hashtag`, `.sb-wiki-link`, `.sb-line-blockquote`, `.sb-admonition`, `#sb-main .cm-editor`…), and mark any other selector as unstable in a comment.
* Fonts belong in the theme's `fonts:` frontmatter as suggestions, not in CSS.

## Testing a change

* **Before pushing:** copy the pages into a space under the same `Library/danhoban/…` path, then switch theme with `Theme: Select`. Delete them before installing from GitHub, or the install will see a conflict.
* **From a branch:** push to a branch and install with `github:danhoban/silverbullet-libraries@<branch>/Library/danhoban/…`.
* **Releases:** with a GitHub release you can pin a version with `ghr:danhoban/silverbullet-libraries@<version>/Library/danhoban/…`.

Installed libraries track `share.hash`, so pushing to `main` is a release: users get the change with **Library: Update**.

## Credits

* **Tokyo Night palettes:** [tokyonight.nvim](https://github.com/folke/tokyonight.nvim) by [folke](https://github.com/folke), the source of the Night, Storm, Moon and Day colors. It is based on the original [Tokyo Night VS Code theme](https://github.com/enkia/tokyo-night-vscode-theme) by [enkia](https://github.com/enkia). Both are MIT licensed.
* **Element styling:** [obsidian-tokyonight](https://github.com/tcmmichaelb139/obsidian-tokyonight) by [tcmmichaelb139](https://github.com/tcmmichaelb139). Its choice of colors for headings, links, tags, bold and italic was the model for this theme.
