# MiniTS interpreter (CS 150 Project 1): HOPE prep guide

This repo holds our MiniTS interpreter written in KLang, plus what we need for the HOPE (Hands-On Programming Exam): step-by-step twist recipes, tested reference implementations of ten likely twists, and the KLang compiler so everything runs offline.

**We submit the `pure-hm` version** (see `dialect.txt`). Per the spec, a pure-hm submission is scored out of 100%; func-hm and func-dynamic are scaled to 80%. The other two folders are kept as references.

---

## 1. What is where

| Path | What it is | When you need it |
|---|---|---|
| [`minits-project1-pure-hm/`](minits-project1-pure-hm/) | **The interpreter we submit.** `util` → `syntax` → `parser` → `checker` → `eval` → `minits` → `tests` (each `.kl` includes the one before it) | always |
| [`minits-project1-pure-hm/READING-GUIDE.md`](minits-project1-pure-hm/READING-GUIDE.md) | How to read the code: follows `let x = 1 + 2;` through all three stages | first, before the HOPE |
| [`minits-project1-pure-hm/HOPE-TWISTS.md`](minits-project1-pure-hm/HOPE-TWISTS.md) | The playbook: KLang gotchas, a checklist for any twist, and recipes A–J with `file:line` edit points | during the HOPE |
| [`minits-project1-pure-hm/MORE-TWISTS.md`](minits-project1-pure-hm/MORE-TWISTS.md) | Recipes K–R: `**`, `++`/`--`, `.length`, `typeof`, `==`/`!=`, `var`, `unless`/`until`, `repeat` (steps only, not compiled) | if the twist is not one of A–J |
| [`minits-project1-pure-hm/debug.kl`](minits-project1-pure-hm/debug.kl) | Scratch file: print the parse tree, types, or Env/Store for any snippet (about 10 s) | while making an edit |
| [`minits-hope-twists/`](minits-hope-twists/README.md) | Ten twists × three dialects, each a complete, tested copy of the interpreter with one twist added (edits marked `# TWIST`) | to check your edit against a working version |
| [`minits-project1-func-hm/`](minits-project1-func-hm/), [`minits-project1-func-dynamic/`](minits-project1-func-dynamic/) | The same interpreter in the other two dialects, each with its own `HOPE-TWISTS.md` | only if we switch dialects |
| [`tools/klang/`](tools/klang/README.md) | The official KLang 12.0.0 compiler (`klang-browser.py`), with where it came from and its hash | to run anything |
| [`tools/klang-vscode/`](tools/klang-vscode/README.md) | The KLang Tools VS Code extension (`.vsix`): highlighting, hovers, go-to-definition | editor setup |

---

## 2. Setup (once)

1. **Python 3.12 or newer** (`python --version`). Nothing else to install.
2. **Run the tests** from the pure-hm folder:
   ```
   cd minits-project1-pure-hm
   python -I ../tools/klang/klang-browser.py --run -d pure-hm tests.kl
   ```
   It takes about 60 s and should end with `256 passed, 0 failed, 256 total`.
3. **Editor (optional):** install `tools/klang-vscode/klang-tools-0.4.1.vsix` (VS Code → Command Palette → *Extensions: Install from VSIX...*). `.vscode/settings.json` already sets the dialect to pure-hm.

Do not use **KLang: Run Current File** or `klangb --run` for `tests.kl`. The compiled program is over the browser bridge's 1 MiB limit, so it prints nothing. Use the command above, or the KLang Web IDE (`klang.upd-dcs.work`, dialect pure-hm).

---

## 3. Before the HOPE

- [ ] Read `READING-GUIDE.md` once, top to bottom, with the code open next to it.
- [ ] Read `HOPE-TWISTS.md` sections 1–3: the layout, the KLang rules, and the twist checklist.
- [ ] Practice at least three recipes on a scratch copy of `minits-project1-pure-hm/`, without looking at the reference folder until you are done. Pick one of each kind:
  - sugar, parser only: **B** `else if` or **F** `for`
  - a new operator: **A** `%`
  - a new statement with a type rule: **E** `const` or **J** `break`/`continue`
- [ ] Time yourself, then diff your copy against `minits-hope-twists/pure-hm/<twist>/`.
- [ ] Try `debug.kl` on a few snippets so you know what its output looks like.
- [ ] Check that the test command works on the machine you will use in the exam.

---

## 4. During the HOPE

1. **Classify the twist** with the table in `HOPE-TWISTS.md` section 3: is it sugar, a new operator, a new expression, or a new statement? That tells you which files to touch.
2. **If it is one of A–J**, follow that recipe. If it is one of K–R, follow `MORE-TWISTS.md`. Otherwise use the closest one and section 5 ("Smaller twists").
3. **Edit in pipeline order:** `syntax.kl` (AST) → `parser.kl` → `checker.kl` → `eval.kl` → `tests.kl`. The compiler reports every `match` that misses your new constructor (`non-exhaustive match; missing case: X`). Fix each place it names.
4. **Check the parse first, in `debug.kl`** (about 10 s): `debugParse showAST exprP "..."` or `debugParse showStmt stmtP "..."`. Then `debugCheck` for types, and `traceEval` / `debugRun` for running.
5. **Add 4–8 tests** using the template at the end of `HOPE-TWISTS.md` section 4, then run the full suite. A failing test prints `expected:` and `got:` under its name.
6. If an **old** test now fails, the twist most likely changed the parser: a new reserved word, or an operator character that now means something else.

| | Twist | Recipe | Reference folder |
|---|---|---|---|
| A | `%` | [HOPE-TWISTS.md §4 A](minits-project1-pure-hm/HOPE-TWISTS.md#4-twist-recipes) | [modop](minits-hope-twists/pure-hm/modop/TWIST.md) |
| B | `else if` | §4 B | [elseif](minits-hope-twists/pure-hm/elseif/TWIST.md) |
| C | `c ? a : b` | §4 C | [ternary](minits-hope-twists/pure-hm/ternary/TWIST.md) |
| D | `+= -= *= /=` | §4 D | [compound](minits-hope-twists/pure-hm/compound/TWIST.md) |
| E | `const` | §4 E | [const](minits-hope-twists/pure-hm/const/TWIST.md) |
| F | `for (;;)` | §4 F | [forloop](minits-hope-twists/pure-hm/forloop/TWIST.md) |
| G | `do { } while ();` | §4 G | [dowhile](minits-hope-twists/pure-hm/dowhile/TWIST.md) |
| H | `/* */` | §4 H | [blockcomment](minits-hope-twists/pure-hm/blockcomment/TWIST.md) |
| I | string `< <= > >=` | §4 I | [strcompare](minits-hope-twists/pure-hm/strcompare/TWIST.md) |
| J | `break` / `continue` | §4 J | [breakcontinue](minits-hope-twists/pure-hm/breakcontinue/TWIST.md) |

---

## 5. KLang mistakes that cost the most time

| Mistake | What happens | Fix |
|---|---|---|
| `x < y` or `x + y` on MiniTS numbers | type error: they are `Float`, and plain operators are Int-only | `<. <=. >. >=. +. -. *. /.` |
| a recursive top-level function written with `let` | "unbound name" | `letrec` |
| `a && f x` expecting a short-circuit | KLang evaluates both sides | `if a then f x else false` |
| declaring `type Option` | duplicate type declaration | it is built in: `None` / `Some x` |
| a new `TypeError` constructor | `tests.kl` stops compiling | add it to `typeErrorKind` in `tests.kl` |
| `&&` or `== false` between test checks | `expected Check, found Bool` | `` `andC` `` and `notC (...)`; wrap plain Bools in `boolC (...)` |
| uncommenting the sample `main` in `parser.kl`, `checker.kl` or `eval.kl` | two `main`s once `tests.kl` includes it | put debug code in `debug.kl` instead |
| following a line number after an earlier edit | lines have shifted | search for the function name given next to each number |
| writing your own list, string or float helper | wasted time | check `util.kl` first: `listFilter`, `listNth`, `strIndexOf`, `strStartsWith`, `trunc`, `floor`, `floatMod`, `powFloat`, ... |

---

## 6. Working on this repo

- Branch and open a pull request; do not push to `main` directly.
- Run `tests.kl` in `minits-project1-pure-hm/` (and in any twist folder you touched) before opening the PR, and put the pass count in the description.
- Every top-level definition has a `# name :: Type` comment above it. Keep them, and add one for anything new.
- If your change moves lines in a `.kl` file, the `file:line` references in that folder's `HOPE-TWISTS.md` go stale. Update them in the same PR.
- The twist folders are independent copies. A change to the base folder does not reach them unless you copy it.
