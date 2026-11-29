# Twist F: `for (init; cond; update) {..}` (pure-hm)

Sugar: { init while (cond) { body update; } }.

- Base: `../../../minits-project1-pure-hm` (dialect **pure-hm**). The same twist for the other dialects: `../../func-hm/forloop/`, `../../func-dynamic/forloop/`.
- Files changed from the base: `parser.kl`, `tests.kl`. Every changed spot is marked with a `# TWIST` comment, so Ctrl+F `TWIST` finds them all.
- Tests: `264 passed, 0 failed` with the real KLang 12.0.0 compiler. From this folder: `python -I ../../../tools/klang/klang-browser.py --run -d pure-hm tests.kl`. The twist's own tests are in `twistTests`, just above `# Running` in `tests.kl`.
- Step-by-step guide with line numbers: recipe **F** in `../../../minits-project1-pure-hm/HOPE-TWISTS.md`.

To see exactly what changed: `git diff --no-index ../../../minits-project1-pure-hm .`, or open both files side by side in VS Code (*Select for Compare*).

Inherited from baseline commit `93668d6`: correctly rounded finite number literals and subnormals, CR/LF/CRLF comment handling and positions, and assignment store-cell validation before the RHS. The suite includes all 14 shared compliance regressions.

Locate edit points by function name when using the recipe; line numbers shift after these inherited fixes. Existing `# TWIST` markers identify the language extension.
