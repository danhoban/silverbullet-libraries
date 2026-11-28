---
name: Library/danhoban/Editor/FrontmatterCollapse
tags: meta/library
description: "Collapses the frontmatter form to a one-line bar that opens on hover, and stays open while you edit a field."
---
**Frontmatter Collapse** shrinks the frontmatter form at the top of a page to a one-line "frontmatter" bar, so pages open straight on their content.

* **Hover** over the bar to open it and see the fields.
* **Click into a field** and it stays open while you edit, so it doesn't snap shut mid-edit.
* It uses your theme's colors, so it works with any light or dark theme.

Nothing to configure: install it and it applies. Remove the library to go back to the full form.

> **note** Note
> This styles `.sb-object-preview-label` and `.sb-object-preview-item`, which are not on SilverBullet's list of stable selectors. A future SilverBullet release may need an update to this library.

```space-style
/* Show the built-in label as the collapsed bar */
#sb-main .cm-editor .sb-frontmatter-preview > .sb-object-preview-label {
  display: flex;
  align-items: center;
  gap: 0.4em;
  box-sizing: border-box;
  height: auto;
  min-height: 0;
  line-height: 1.4;
  position: static;
  padding: 0.35em 0.8em;
  font-size: 0.8em;
  color: var(--subtle-color);
  background-color: var(--subtle-background-color);
  border: 1px solid var(--ui-surface-border-color);
  border-radius: 6px;
  cursor: pointer;
  user-select: none;
}

#sb-main .cm-editor .sb-frontmatter-preview > .sb-object-preview-label::before {
  content: "▸";
  display: inline-block;
  width: 0.8em;
  text-align: center;
}

/* Hide the fields until opened */
#sb-main .cm-editor .sb-frontmatter-preview > .sb-object-preview-item {
  display: none;
}

/* Open on hover, and keep open while editing a field */
#sb-main .cm-editor .sb-frontmatter-preview:hover > .sb-object-preview-item,
#sb-main .cm-editor .sb-frontmatter-preview:focus-within > .sb-object-preview-item {
  display: block;
  margin-top: 0.3em;
}

#sb-main .cm-editor .sb-frontmatter-preview:hover > .sb-object-preview-label::before,
#sb-main .cm-editor .sb-frontmatter-preview:focus-within > .sb-object-preview-label::before {
  content: "▾";
}
```
