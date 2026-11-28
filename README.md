# MiniTS interpreter (KLang, `func-dynamic`)

`dialect.txt` contains `func-dynamic`.

## Files

| File | What it holds | Spec section |
|---|---|---|
| `common.kl` | `Option`, `Result`, `assert`, list helpers, scope (environment) helpers | helper file |
| `syntax.kl` | the AST (types, expressions, statements) | 2 |
| `parser.kl` | text-based parser combinators + the grammar | 2 |
| `checker.kl` | the static type checker | 3 |
| `eval.kl` | values, store, expression and statement evaluation | 4, 5 |
| `minits.kl` | `run` and `getGlobal` | 6 |
| `tests.kl` | all tests | 6 |

Each file `include`s the one before it (`common <- syntax <- parser <- checker <- eval <- minits <- tests`),
so nothing is ever included twice.

## How to run the tests

Run `tests.kl` with the `func-dynamic` dialect, exactly the way you ran your lab files
(in the KLang IDE, or with the KLang command-line tool: `<klang-command> tests.kl`).

* If a test fails, the program prints `FAIL: <test name>` and exits with status 1.
* If every test passes, the last line printed is `ALL TESTS PASSED`.

Phase 1 (parser + checker) is the first two parts of `tests.kl`; Phase 2 adds the evaluation part.
If the IDE hits its runtime limit, comment out part of `tests.kl` and run it in pieces.

## Public interface

```
parse        : String -> Result Program ParseError          (parser.kl)
checkExpr    : Expr -> TypeEnv -> Result Type TypeError     (checker.kl)
checkStmt    : Stmt -> TypeEnv -> Result TypeEnv TypeError
checkProgram : Program -> Result Unit TypeError
evalExpr     : Expr -> Env -> Store -> Result {value, store} RuntimeError   (eval.kl)
execStmt     : Stmt -> Env -> Store -> Result {env, store} RuntimeError
execProgram  : Program -> Result Execution RuntimeError
run          : String -> Result Execution Error             (minits.kl)
getGlobal    : Execution -> String -> Option Value
```

Pairs such as `(Value, Store)` are written as records (`{ value = ..., store = ... }`), which the spec allows.
`Result` is `Ok a | Err e` and `Option` is `Some a | None`, defined in `common.kl`.
