Convert all admonitions in notebooks

**Before:** only `note` and `warning` become alert boxes in the generated notebooks. The others, such as `tip`, `important`, `seealso` or `admonition` with its own title, stay in the text cell as raw reST. Options like `:class: dropdown` are shown as part of a note's text.

**After:** all admonitions of docutils and Sphinx become alert boxes:

- `note`, `important`, `seealso` and `admonition` are blue, `hint` and `tip` green, `attention` and `caution` yellow, and `danger` and `error` red. `note` and `warning` keep their colors.
- `admonition` uses its own title.
- Options are left out.
- An admonition inside another one is converted too.

This only concerns the built-in converter, not `pypandoc`. The new test covers titles, options and nesting, and fails without the change.

Assisted by Claude Code
