Drop the options of math directives in notebooks

**Before:** the options of a `.. math::` directive become part of the equation in the generated notebook:

```rst
.. math::
   :label: euler

   e^{i\pi} + 1 = 0
```

turns into `\begin{align}:label: euler ...`, so the notebook shows ":label: euler" in front of the equation.

**After:** the options are left out, as #1692 does for code blocks.

With `:nowrap:` (or `:no-wrap:`), the equation already brings its own environment, such as `gather`. It's now copied as it is, since LaTeX doesn't allow it inside `align`.

This only concerns the built-in converter, not `pypandoc`. I extended `test_latex_conversion`; the new assertions fail without the change.

Assisted by Claude Code
