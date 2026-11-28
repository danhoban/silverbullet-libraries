---
name: Library/danhoban/Themes/TokyoNight
tags: meta/library
description: Tokyo Night for SilverBullet, in four variants (Night, Storm, Moon and Day), with rainbow headings.
files:
- TokyoNight/Night.md
- TokyoNight/Storm.md
- TokyoNight/Moon.md
- TokyoNight/Day.md
---
**Tokyo Night** brings the [Tokyo Night](https://github.com/folke/tokyonight.nvim) colors to SilverBullet, in the style of the [Obsidian Tokyo Night theme](https://github.com/tcmmichaelb139/obsidian-tokyonight).

| Theme | Scheme | Look |
|-------|--------|------|
| [[Library/danhoban/Themes/TokyoNight/Night\|Tokyo Night]] | dark | The original: deep blue-black |
| [[Library/danhoban/Themes/TokyoNight/Storm\|Tokyo Night Storm]] | dark | A lighter slate background |
| [[Library/danhoban/Themes/TokyoNight/Moon\|Tokyo Night Moon]] | dark | Softer, brighter accents |
| [[Library/danhoban/Themes/TokyoNight/Day\|Tokyo Night Day]] | light | The light variant |

Pick one in Configuration → Appearance → Theme, or with ${widgets.commandButton("Theme: Select")}. ${widgets.commandButton("Theme: Toggle Light/Dark")} switches between a dark variant and Day.

What it colors:
* **Headings** in a rainbow: red, yellow, green, cyan, blue and magenta for levels 1 to 6, each a clear step smaller than the one above, with space above and a fading rule under levels 1 and 2.
* **Lists** slightly indented, with larger orange bullets and more room between bullet and text.
* **Italic** text in cyan; ==highlights== in a soft yellow.
* **Links** in magenta, missing pages in orange, URLs in cyan.
* **Hashtags** as soft magenta pills.
* **Code** in the Tokyo Night syntax colors on a darker panel.
* **Quotes, tables, frontmatter, panels and pickers** on the darker Tokyo Night background.
* Alerts, notifications and admonitions use the palette's green, yellow, red and blue.

# Credits
* The Tokyo Night color palettes (Night, Storm, Moon and Day) come from [tokyonight.nvim](https://github.com/folke/tokyonight.nvim) by [folke](https://github.com/folke), based on the original [Tokyo Night VS Code theme](https://github.com/enkia/tokyo-night-vscode-theme) by [enkia](https://github.com/enkia). Both are MIT licensed.
* Which colors go on headings, links, tags, bold and italic follows [obsidian-tokyonight](https://github.com/tcmmichaelb139/obsidian-tokyonight) by [tcmmichaelb139](https://github.com/tcmmichaelb139).

# How it works
Each variant page only sets the `--tokyonight-*` palette. The styles below map that palette onto SilverBullet, and apply only while one of the Tokyo Night themes is active.

```space-style
/* Map the Tokyo Night palette onto SilverBullet's variables.
   Applies only while a Tokyo Night variant is the active theme. */
html[data-sb-theme*="/danhoban/Themes/TokyoNight/"] {
  /* Surfaces and text */
  --root-background-color: var(--tokyonight-bg);
  --root-color: var(--tokyonight-fg);
  --subtle-color: var(--tokyonight-fg-dark);
  --subtle-background-color: color-mix(in srgb, var(--tokyonight-bg-highlight) 55%, transparent);
  --ui-surface-border-color: var(--tokyonight-bg-highlight);

  /* Accent: Tokyo Night blue */
  --ui-accent-color: var(--tokyonight-blue);
  --ui-accent-contrast-color: var(--tokyonight-on-accent);
  --ui-accent-strong-color: var(--tokyonight-blue);
  --ui-accent-strong-contrast-color: var(--tokyonight-on-accent);
  --primary-button-color: var(--tokyonight-on-accent);

  /* Links and meta */
  --link-color: var(--tokyonight-magenta);
  --link-missing-color: var(--tokyonight-orange);
  --link-invalid-color: var(--tokyonight-red);
  --meta-color: var(--tokyonight-dark5);
  --meta-subtle-color: var(--tokyonight-comment);
  --highlight-color: color-mix(in srgb, var(--tokyonight-yellow) 28%, transparent);

  /* Tones: alerts, notifications, admonitions, widgets */
  --tone-success: var(--tokyonight-green);
  --tone-success-soft: color-mix(in srgb, var(--tokyonight-green) 14%, var(--tokyonight-bg));
  --tone-warning: var(--tokyonight-yellow);
  --tone-warning-soft: color-mix(in srgb, var(--tokyonight-yellow) 14%, var(--tokyonight-bg));
  --tone-danger: var(--tokyonight-red);
  --tone-danger-soft: color-mix(in srgb, var(--tokyonight-red) 14%, var(--tokyonight-bg));
  --tone-info: var(--tokyonight-blue);
  --tone-info-soft: color-mix(in srgb, var(--tokyonight-blue) 14%, var(--tokyonight-bg));
  --tone-accent: var(--tokyonight-blue);
  --tone-accent-soft: color-mix(in srgb, var(--tokyonight-blue) 14%, var(--tokyonight-bg));
  --tone-neutral: var(--tokyonight-fg-dark);
  --tone-neutral-soft: var(--tokyonight-bg-highlight);

  /* Code: Tokyo Night syntax colors */
  --editor-code-color: var(--tokyonight-fg);
  --editor-code-background-color: var(--tokyonight-bg-dark);
  --editor-code-variable-color: var(--tokyonight-blue);
  --editor-code-typename-color: var(--tokyonight-blue1);
  --editor-code-string-color: var(--tokyonight-green);
  --editor-code-number-color: var(--tokyonight-orange);
  --editor-code-operator-color: var(--tokyonight-blue5);
  --editor-code-atom-color: var(--tokyonight-orange);
  --editor-code-comment-color: var(--tokyonight-comment);

  /* Editor elements */
  --editor-caret-color: var(--tokyonight-fg);
  --editor-selection-background-color: var(--tokyonight-bg-visual);
  --editor-heading-color: var(--tokyonight-fg);
  --editor-heading-meta-color: var(--tokyonight-comment);
  --editor-ruler-color: var(--tokyonight-fg-gutter);
  --editor-list-bullet-color: var(--tokyonight-orange);
  --editor-task-marker-color: var(--tokyonight-comment);
  --editor-naked-url-color: var(--tokyonight-cyan);
  --editor-link-url-color: var(--tokyonight-cyan);
  --editor-blockquote-background-color: var(--tokyonight-bg-dark);
  --editor-blockquote-border-color: var(--tokyonight-blue0);
  --editor-blockquote-color: var(--tokyonight-fg-dark);
  --editor-frontmatter-background-color: var(--tokyonight-bg-dark);
  --editor-frontmatter-color: var(--tokyonight-fg-dark);
  --editor-table-head-background-color: var(--tokyonight-bg-dark);
  --editor-table-head-color: var(--tokyonight-blue);
  --editor-table-even-background-color: color-mix(in srgb, var(--tokyonight-bg-highlight) 35%, var(--tokyonight-bg));
  --editor-hashtag-background-color: color-mix(in srgb, var(--tokyonight-magenta) 15%, transparent);
  --editor-hashtag-color: var(--tokyonight-magenta);
  --editor-hashtag-border-color: transparent;

  /* Side panels and pickers on the darker background */
  --panel-background-color: var(--tokyonight-bg-dark);
  --panel-border-color: var(--tokyonight-bg-highlight);
  --modal-background-color: var(--tokyonight-bg-dark);
  --modal-border-color: var(--tokyonight-bg-highlight);
}

/* Rainbow headings, as in the Obsidian theme */
html[data-sb-theme*="/danhoban/Themes/TokyoNight/"] #sb-main .cm-editor .sb-line-h1 { --editor-heading-color: var(--tokyonight-red); }
html[data-sb-theme*="/danhoban/Themes/TokyoNight/"] #sb-main .cm-editor .sb-line-h2 { --editor-heading-color: var(--tokyonight-yellow); }
html[data-sb-theme*="/danhoban/Themes/TokyoNight/"] #sb-main .cm-editor .sb-line-h3 { --editor-heading-color: var(--tokyonight-green); }
html[data-sb-theme*="/danhoban/Themes/TokyoNight/"] #sb-main .cm-editor .sb-line-h4 { --editor-heading-color: var(--tokyonight-cyan); }
html[data-sb-theme*="/danhoban/Themes/TokyoNight/"] #sb-main .cm-editor .sb-line-h5 { --editor-heading-color: var(--tokyonight-blue); }
html[data-sb-theme*="/danhoban/Themes/TokyoNight/"] #sb-main .cm-editor .sb-line-h6 { --editor-heading-color: var(--tokyonight-magenta); }

/* A clear size scale, space above each heading, and a fading rule under
   h1 and h2, so heading levels are easy to tell apart. Spacing is padding,
   not margin: margins on editor lines break click positions. */
html[data-sb-theme*="/danhoban/Themes/TokyoNight/"] #sb-main .cm-editor {
  .sb-line-h1, .sb-line-h2, .sb-line-h3, .sb-line-h4, .sb-line-h5, .sb-line-h6 {
    line-height: 1.3;
    padding-bottom: 0.15em;
  }
  .sb-line-h1 { font-size: 2em;    padding-top: 0.8em; }
  .sb-line-h2 { font-size: 1.6em;  padding-top: 0.75em; }
  .sb-line-h3 { font-size: 1.3em;  padding-top: 0.6em; }
  .sb-line-h4 { font-size: 1.15em; padding-top: 0.5em; }
  .sb-line-h5 { font-size: 1.05em; padding-top: 0.4em; }
  .sb-line-h6 { font-size: 1em;    padding-top: 0.4em; }
  .sb-line-h1, .sb-line-h2 {
    background: linear-gradient(to right, color-mix(in srgb, var(--editor-heading-color) 55%, transparent), transparent 85%) left bottom / 100% 1px no-repeat;
  }
}

/* Lists: a slightly indented list, wider bullet/number columns (which
   widens the gap to the text and each nesting step), and a larger bullet,
   scaled in place so it doesn't move the text. .cm-list-bullet is not a
   stable selector. */
html[data-sb-theme*="/danhoban/Themes/TokyoNight/"] #sb-main .cm-editor {
  .sb-line-li {
    --editor-column: 1.05ch;
    margin-left: 0.5em;
  }
  .cm-list-bullet {
    display: inline-block;
    transform: scale(1.6);
    transform-origin: center;
  }
}

/* Italic in cyan. Bold keeps the text color, so a bold line can't be
   mistaken for a (cyan) h4. .sb-emphasis is not on SilverBullet's list of
   stable selectors, so this may need updating. */
html[data-sb-theme*="/danhoban/Themes/TokyoNight/"] #sb-main .cm-editor .sb-emphasis {
  color: var(--tokyonight-cyan);
}

/* Code keywords in purple italic, as in Tokyo Night. There is no variable
   for keywords, and .sb-keyword is not a stable selector either. */
html[data-sb-theme*="/danhoban/Themes/TokyoNight/"] #sb-main .cm-editor .sb-keyword {
  color: var(--tokyonight-purple);
  font-style: italic;
}
```
