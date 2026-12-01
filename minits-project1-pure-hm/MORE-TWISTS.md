# More HOPE twists (K–R): step-by-step recipes (pure-hm)

These continue recipes A–J in `HOPE-TWISTS.md`. **They are written from the code but were not compiled or run** (unlike A–J, which have tested folders in `../minits-hope-twists/`). Follow them, then check with `debug.kl` and the full tests, and fix what the compiler names.

Line numbers are for the unmodified files. After your first edit they shift, so search for the function name given next to each one.

General reminders (see `HOPE-TWISTS.md` sections 2–3):
- A new constructor in `BinOp`, `UnOp`, `Expr` or `Stmt` makes every `match` on it non-exhaustive. The compiler names each place; usually `binOpText` / `unOpText` / `showExpr` / `showStmt`. The debug printers in `parser.kl` Part 9 do **not** need changes; they fall back automatically.
- A new keyword goes in `reservedWords` (`parser.kl:553`) and is parsed with `keywordP "..."`.
- MiniTS numbers are `Float`: use `+. -. *. /. <. <=. >. >=.`.
- Tests: use the template at the end of `HOPE-TWISTS.md` section 4 (`` `andC` ``, not `&&`).

| | Twist | Kind | Files |
|---|---|---|---|
| K | `**` power (right-associative, tighter than `*`) | new operator + new precedence level | syntax, parser, checker, eval |
| L | `++x` `--x` `x++` `x--` | sugar | parser (+ delete one old test) |
| M | `"text".length` | new rule for an existing form | checker, eval |
| N | `typeof e` | new unary operator + keyword | syntax, parser, checker, eval |
| O | `==` and `!=` as aliases of `===` / `!==` | sugar | parser |
| P | `var x = e;` as an alias of `let` | sugar + keyword | parser |
| Q | `unless (c) {..} else {..}` and `until (c) {..}` | sugar + keywords | parser |
| R | `repeat (n) { .. }` | sugar + keyword | parser |

---

### K. Power `**` (right-associative, binds tighter than `*` `/`)

`2 ** 3 ** 2` is `2 ** (3 ** 2)` = 512, and `2 * 3 ** 2` = 18.

1. `syntax.kl:31`, `type BinOp`: add `OpPow`:
   ```
     = OpAdd | OpSub | OpMul | OpDiv | OpPow
   ```
2. `syntax.kl:75`, `binOpText`: after `OpDiv => "/";` add
   ```
       OpPow => "**";
   ```
3. `parser.kl:538`, `operatorP`: `*` must not match the start of `**`. Add a branch after the `"="` line:
   ```
       if text == "=" then ["=", ">"]
       else if text == "*" then ["*"]
   ```
4. `parser.kl:950`, just above `# Multiplication ::= ...`, add a new level, and make `multiplicationP` use it instead of `unaryP`:
   ```
   # Power ::= Unary ("**" Power)?      right-associative
   # powerP :: Parser Expr -> Parser Expr
   let powerP expr =
     chainr1 (unaryP expr) (binOpP "**" OpPow);

   # Multiplication ::= Power (("*" | "/") Power)*
   # multiplicationP :: Parser Expr -> Parser Expr
   let multiplicationP expr =
     chainl1 (powerP expr) (orP (binOpP "*" OpMul) (binOpP "/" OpDiv));
   ```
   `chainr1` is already in `parser.kl` (Part 2).
5. `checker.kl:328`, `binaryResultType`: after the `OpDiv` line add
   ```
         OpPow => if bothNumbers then Ok TNumber else bad;
   ```
6. `eval.kl:253`, `delta2`: after the `OpDiv` line add
   ```
       OpPow => numbers errMsg a b (fn x y => Ok (VNum (powFloat x y)));
   ```
   `powFloat` is in `util.kl`. It handles whole-number exponents, including negative ones (`2 ** -1` = 0.5), but drops a fractional exponent (`powFloat 2.0 0.5` = 1). If fractional exponents are required, say so in your README as an assumption.

Check in `debug.kl`: `debugParse showExpr exprP "2 ** 3 ** 2"` → `(** 2 (** 3 2))`, and `debugRun "let a = 2 * 3 ** 2;"` → `a = 18`. Tests: `2 ** 10` → 1024, `"a" ** 2` → InvalidOperands, `2 * * 3` → parse error.

---

### L. Increment and decrement: `++x` `--x` `x++` `x--` (sugar, parser only)

Desugared into assignment, so the checker and evaluator need no changes:

| Source | Becomes | Value |
|---|---|---|
| `++x` | `x = x + 1` | the new `x` |
| `--x` | `x = x - 1` | the new `x` |
| `x++` | `(x = x + 1) - 1` | the old `x` (exact for whole numbers) |
| `x--` | `(x = x - 1) + 1` | the old `x` (exact for whole numbers) |

1. `parser.kl:538`, `operatorP`: `+` must not match the start of `++`, and `-` must not match the start of `--`. Add branches after the `"="` line:
   ```
       else if text == "+" then ["+"]
       else if text == "-" then ["-"]
   ```
2. `parser.kl:937`, above `unaryP`, add:
   ```
   # incDecP : ++x, --x, x++, x--   (only a variable can be incremented)
   # incDecP :: Parser Expr
   let incDecP =
     let one = ENum 1.0 in
     let step name op = EAssign name (EBinary op (EVar name) one) in
     choiceP [
       do (bindP) { operatorP "++"; let! x = identifierP; pureP (step x OpAdd) },
       do (bindP) { operatorP "--"; let! x = identifierP; pureP (step x OpSub) },
       do (bindP) { let! x = identifierP; operatorP "++"; pureP (EBinary OpSub (step x OpAdd) one) },
       do (bindP) { let! x = identifierP; operatorP "--"; pureP (EBinary OpAdd (step x OpSub) one) }
     ];
   ```
   If the one-line `do` blocks give a parse error, write each on several lines like the other `do (bindP)` blocks.
3. `parser.kl:937`, in `unaryP`, try `incDecP` first:
   ```
   letrec unaryP expr =
     orP incDecP
       (orP
         (do (bindP) {
            let! op = orP (mapP (fn _ => OpNeg) (operatorP "-")) (mapP (fn _ => OpNot) (operatorP "!"));
            let! inner = unaryP expr;
            pureP (EUnary op inner)
          })
         (postfixP expr));
   ```
4. `tests.kl:497`: **delete** the test `"double minus is two negations"` (`--a` is now a decrement). `- -a` with a space is still two negations.

Tests: `let x = 5; let y = x++;` → x = 6, y = 5. `let x = 5; let y = ++x;` → x = 6, y = 6. `let x = 5; let y = x--;` → x = 4, y = 5. `let a = 1 - -1;` → 2. `"s"++` style on a string → InvalidOperands (from the `+`). `5++` → parse error.

---

### M. String length: `"text".length` (checker and eval only)

The parser already accepts `.length` after any expression (`EField`). Only the rules change.

1. `checker.kl:492`, `checkExpr`, case `EField`: before `_ => Err (NotARecord tt);` add
   ```
               TString => if name == "length" then Ok TNumber else Err (MissingField name tt);
   ```
2. `eval.kl:470`, `evalExpr`, case `EField`: before `_ => invalidOp "field access on a non-record value";` add
   ```
               VStr s =>
                 if name == "length" then Ok (Pair (VNum (int_to_float (str_len s))) store1)
                 else invalidOp (str_concat "missing field " name);
   ```

Tests: `let n = "hello".length;` → 5. `let s = ""; let n = s.length;` → 0. `let n = "ab".length + 1;` → 3. `let x = "a".foo;` → MissingField. `let n = 1; let m = n.length;` → NotARecord.

---

### N. `typeof e` (new unary operator, keyword)

Results follow JavaScript: `"number"`, `"boolean"`, `"string"`, `"object"` (for `null` and records), `"function"`.

1. `syntax.kl:27`, `type UnOp`: add `| OpTypeof`:
   ```
     = OpNeg
     | OpNot
     | OpTypeof;
   ```
   (Move the `;` from `OpNot` to the new last line.)
2. `syntax.kl:68`, `unOpText`: add `    OpTypeof => "typeof";`
3. `parser.kl:553`, `reservedWords`: add `"typeof"`.
4. `parser.kl:937`, `unaryP`: add `typeof` to the prefix operators:
   ```
          let! op = choiceP [
            mapP (fn _ => OpNeg) (operatorP "-"),
            mapP (fn _ => OpNot) (operatorP "!"),
            mapP (fn _ => OpTypeof) (keywordP "typeof")
          ];
   ```
5. `checker.kl:425`, `checkExpr`, case `EUnary`: add to the inner `match op`:
   ```
               OpTypeof => Ok TString;
   ```
6. `eval.kl:203`, `delta1`: add
   ```
       OpTypeof =>
         Ok (VStr (match v {
                     VNum _ => "number";
                     VBool _ => "boolean";
                     VStr _ => "string";
                     VNull => "object";
                     VRecord _ => "object";
                     VClosure _ _ _ => "function";
                   }));
   ```

Tests: `typeof 1` → "number", `typeof null` → "object", `typeof { a: 1 }` → "object", `typeof f` for an arrow → "function", `typeof 1 + "!"` → "number!" (unary binds tighter), `let typeof = 1;` → parse error.

---

### O. `==` and `!=` as aliases of `===` and `!==` (sugar, parser only)

1. `parser.kl:538`, `operatorP`: `==` must not be the start of `===`, and `!=` not the start of `!==`. Extend the `["="]` branch:
   ```
       else if (text == "<") || (text == ">") || (text == "===") || (text == "!==") || (text == "!")
               || (text == "==") || (text == "!=") then ["="]
   ```
2. `parser.kl:968`, `equalityP`:
   ```
   let equalityP expr =
     chainl1 (comparisonP expr)
       (choiceP [binOpP "===" OpEq, binOpP "!==" OpNeq, binOpP "==" OpEq, binOpP "!=" OpNeq]);
   ```
3. Run the tests. Any old test that expects `==` or `!=` to be rejected now fails: delete it.

Both spellings build the same AST, so `a == b` prints as `(=== a b)`. Tests: `1 == 1` → true, `1 != 2` → true, `"a" == "a"` → true, `1 == "a"` → InvalidOperands, `x = = 1` → parse error.

---

### P. `var x = e;` as an alias of `let` (sugar, keyword)

1. `parser.kl:553`, `reservedWords`: add `"var"`.
2. `parser.kl:1041`, `letStmtP`: replace `keywordP "let";` with
   ```
       orP (keywordP "let") (keywordP "var");
   ```

Tests: `var x = 1; var y: number = x + 1;` → x = 1, y = 2. `let var = 1;` → parse error. `let variable = 1;` → still fine (keyword boundary).

---

### Q. `unless (c) {..} else {..}` and `until (c) {..}` (sugar, keywords)

`unless (c) A else B` is `if (c) B else A`, so the checker still reports a non-boolean condition as `NonBooleanCondition`. `until (c) body` is `while (!c) body`, so a non-boolean condition there is reported as `InvalidOperand "!"` instead. Mention that in your README.

1. `parser.kl:553`, `reservedWords`: add `"unless"` and `"until"`.
2. `parser.kl:1071`, after `whileStmtP`, add:
   ```
   # UnlessStmt ::= "unless" "(" Expr ")" Block ("else" Block)?
   # unlessStmtP :: Parser Stmt -> Parser Stmt
   let unlessStmtP stmt =
     do (bindP) {
       keywordP "unless";
       symbolP "(";
       let! cond = exprP;
       symbolP ")";
       let! body = blockP stmt;
       let! elseOpt = optionP (keywordP "else" `thenP` (blockP stmt));
       pureP
         (match elseOpt {
            None => SIf cond (SBlock []) body;
            Some elseBlock => SIf cond elseBlock body;
          })
     };

   # UntilStmt ::= "until" "(" Expr ")" Block
   # untilStmtP :: Parser Stmt -> Parser Stmt
   let untilStmtP stmt =
     do (bindP) {
       keywordP "until";
       symbolP "(";
       let! cond = exprP;
       symbolP ")";
       let! body = blockP stmt;
       pureP (SWhile (EUnary OpNot cond) body)
     };
   ```
3. `parser.kl:1094`, `statementP`: add `unlessStmtP stmt,` and `untilStmtP stmt,` to the list, before `blockP stmt`.

Tests: `let x = 0; unless (x > 0) { x = 5; }` → 5. `let i = 0; until (i === 3) { i = i + 1; }` → 3. `unless (1) {}` → NonBooleanCondition. `let until = 1;` → parse error.

---

### R. `repeat (n) { body }` (sugar, keyword)

Runs the body `n` times, with `n` evaluated once. Desugared to a block with a hidden counter:

```
{ let __repeat = n; while (__repeat > 0) { { body } __repeat = __repeat - 1; } }
```

The body is its own block, so the body cannot see or change the counter, unless it uses the name `__repeat` itself. Nested `repeat`s each get their own counter, because each one is in its own block.

1. `parser.kl:553`, `reservedWords`: add `"repeat"`.
2. `parser.kl:1071`, after `whileStmtP`, add:
   ```
   # RepeatStmt ::= "repeat" "(" Expr ")" Block
   # repeatStmtP :: Parser Stmt -> Parser Stmt
   let repeatStmtP stmt =
     do (bindP) {
       keywordP "repeat";
       symbolP "(";
       let! count = exprP;
       symbolP ")";
       let! body = blockP stmt;
       pureP
         (let c = "__repeat" in
          SBlock [
            SLet c None count,
            SWhile (EBinary OpGt (EVar c) (ENum 0.0))
              (SBlock [body, SExpr (EAssign c (EBinary OpSub (EVar c) (ENum 1.0)))])
          ])
     };
   ```
3. `parser.kl:1094`, `statementP`: add `repeatStmtP stmt,` before `blockP stmt`.

Tests: `let s = 0; repeat (3) { s = s + 2; }` → 6. `repeat (0) { x = 1; }` → the body never runs. Nested: `let s = 0; repeat (2) { repeat (3) { s = s + 1; } }` → 6. `repeat ("a") {}` → InvalidOperands (from the hidden `>`). `__repeat` is not a global afterwards (`notGlobal`).
