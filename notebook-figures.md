Convert figures in notebooks

**Before:** `.. figure::` stays in the generated notebooks as raw reST, so neither the image nor the caption is shown. Only `.. image::` is converted.

**After:** a figure becomes an image, followed by its caption and legend as normal text. As with `image`, the `notebook_images` setting decides where the image comes from.

Two problems with the options of `image` are fixed along the way, since both directives share the code:

- Quotes in the alt text are escaped. Before, `:alt: The "raw" data` ended the attribute too early.
- An option can continue on the next line, as long alt texts often do. Before, the rest was shown as text.

With `notebook_images=True`, a figure whose file is missing now stops the build, as it already does for `image`.

This only concerns the built-in converter, not `pypandoc`. The new test fails without the change.

Assisted by Claude Code
