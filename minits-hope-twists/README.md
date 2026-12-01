# Possible HOPE twists: reference implementations

Layout: `minits-hope-twists/<dialect>/<twist>/`. Each folder is a self-contained implementation with one independent twist. All 30 (10 twists x 3 dialects) were compiled and run with the bundled KLang 12.0.0 compiler (`../tools/klang/klang-browser.py`): **7,917 passed, 0 failed** across the complete matrix.

Every variant includes the 14 compliance regressions inherited from baseline commit `93668d6`: Float literal conversion, line endings and error positions, and defensive assignment store-cell checks. Block-comment variants include three further position regressions. Existing twist-specific expectations are retained.

| Recipe | Twist | Folders | Files changed (besides tests) | Tests (each dialect) |
|---|---|---|---|---|
| A | Modulo `%` | [pure-hm](pure-hm/modop/TWIST.md) · [func-hm](func-hm/modop/TWIST.md) · [func-dynamic](func-dynamic/modop/TWIST.md) | syntax, parser, checker, eval | 263 |
| B | `else if` | [pure-hm](pure-hm/elseif/TWIST.md) · [func-hm](func-hm/elseif/TWIST.md) · [func-dynamic](func-dynamic/elseif/TWIST.md) | parser | 261 |
| C | Conditional `c ? a : b` | [pure-hm](pure-hm/ternary/TWIST.md) · [func-hm](func-hm/ternary/TWIST.md) · [func-dynamic](func-dynamic/ternary/TWIST.md) | syntax, parser, checker, eval | 266 |
| D | Compound assignment `+= -= *= /=` | [pure-hm](pure-hm/compound/TWIST.md) · [func-hm](func-hm/compound/TWIST.md) · [func-dynamic](func-dynamic/compound/TWIST.md) | parser | 265 |
| E | `const` declarations | [pure-hm](pure-hm/const/TWIST.md) · [func-hm](func-hm/const/TWIST.md) · [func-dynamic](func-dynamic/const/TWIST.md) | syntax, parser, checker, eval | 265 |
| F | `for (init; cond; update) {..}` | [pure-hm](pure-hm/forloop/TWIST.md) · [func-hm](func-hm/forloop/TWIST.md) · [func-dynamic](func-dynamic/forloop/TWIST.md) | parser | 264 |
| G | `do {..} while (c);` | [pure-hm](pure-hm/dowhile/TWIST.md) · [func-hm](func-hm/dowhile/TWIST.md) · [func-dynamic](func-dynamic/dowhile/TWIST.md) | parser | 262 |
| H | Block comments `/* */` | [pure-hm](pure-hm/blockcomment/TWIST.md) · [func-hm](func-hm/blockcomment/TWIST.md) · [func-dynamic](func-dynamic/blockcomment/TWIST.md) | parser | 267 |
| I | String `< <= > >=` | [pure-hm](pure-hm/strcompare/TWIST.md) · [func-hm](func-hm/strcompare/TWIST.md) · [func-dynamic](func-dynamic/strcompare/TWIST.md) | checker, eval | 261 |
| J | `break;` / `continue;` | [pure-hm](pure-hm/breakcontinue/TWIST.md) · [func-hm](func-hm/breakcontinue/TWIST.md) · [func-dynamic](func-dynamic/breakcontinue/TWIST.md) | syntax, parser, checker, eval | 265 |

The dialect versions preserve the same inherited compliance behavior and each twist's semantics, with their existing syntax and reporting conventions:
- pure-hm parsers use `do (bindP)` blocks where already present; func-hm retains its infix combinator style.
- HM dialects use `letrec`; func-dynamic uses `let` for recursion and `[]` for unit.
- pure-hm reports through `IO`; the other dialects retain their existing output harnesses.

How to use these during the HOPE:

1. Read recipe *X* in `../minits-project1-<your dialect>/HOPE-TWISTS.md`. It gives `file:line` edit points for your own folder, with the code already in your dialect.
2. Compare against `<your dialect>/<twist>/` here to check your edit. Every change is marked `# TWIST`.
3. Add the twist's tests from that folder's `tests.kl` (`twistTests`) and rerun. In pure-hm, the base folder's tests now hold a `Check` instead of a `Bool`: when you copy a test, change `&&` between checks to `` `andC` `` (see the test template in `../minits-project1-pure-hm/HOPE-TWISTS.md`).

The twists are independent. Each one starts from the unmodified base, so doing two twists means applying both sets of edits. Recipe F (`for`) notes one interaction, with `continue`.
