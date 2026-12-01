# Twist H: Block comments `/* */` (func-dynamic)

Added to wsP; unterminated comments are rejected.

- Base: `../../../minits-project1-func-dynamic` (dialect **func-dynamic**). The same twist for the other dialects: `../../pure-hm/blockcomment/`, `../../func-hm/blockcomment/`.
- Files changed from the base: `parser.kl`, `tests.kl`. Every changed spot is marked with a `# TWIST` comment, so Ctrl+F `TWIST` finds them all.
- Tests: `267 passed, 0 failed` with the real KLang 12.0.0 compiler. From this folder: `python -I ../../../tools/klang/klang-browser.py --run -d func-dynamic tests.kl`. The twist's own tests are in `twistTests`, just above `# Running` in `tests.kl`.
- Step-by-step guide with line numbers: recipe **H** in `../../../minits-project1-func-dynamic/HOPE-TWISTS.md`.

To see exactly what changed: `git diff --no-index ../../../minits-project1-func-dynamic .`, or open both files side by side in VS Code (*Select for Compare*).

Inherited from baseline commit `93668d6`: correctly rounded finite number literals and subnormals, CR/LF/CRLF comment handling and positions, and assignment store-cell validation before the RHS. The suite includes all 14 shared compliance regressions. The block-comment variant also has three additional line-position regressions.

Locate edit points by function name when using the recipe; line numbers shift after these inherited fixes. Existing `# TWIST` markers identify the language extension.
