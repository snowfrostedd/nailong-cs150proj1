# MiniTS interpreter (KLang, `func-dynamic`)

`dialect.txt` contains `func-dynamic`.

## Files

| File | What it holds | Spec section |
|---|---|---|
| `common.kl` | `Result`, `assert`, `not`, list helpers, scope (environment) helpers. `Option` is built into KLang, so its definition is commented out here | helper file |
| `syntax.kl` | the AST (types, expressions, statements) | 2 |
| `parser.kl` | text-based parser combinators + the grammar | 2 |
| `checker.kl` | the static type checker | 3 |
| `eval.kl` | values, store, expression and statement evaluation | 4, 5 |
| `minits.kl` | `run` and `getGlobal` | 6 |
| `tests.kl` | the original test suite (201 asserts) followed by an additional suite (79 checks) and a summary | 6 |

Each file `include`s the one before it (`common <- syntax <- parser <- checker <- eval <- minits <- tests`).
`tests.kl` includes `minits.kl` a second time at the start of the additional suite; KLang accepts this.

## How to run the tests

Run `tests.kl` with the `func-dynamic` dialect, the same way you run your lab files
(in the KLang IDE, or with the KLang command-line tool: `<klang-command> tests.kl`).

The file has two parts and runs both in one go.

**Part 1: original suite (201 asserts).** Each test is `assert "name" (condition);`.
* On the first failure it prints `FAIL: <test name>` and exits with status 1, so nothing after it runs.
* If every assert passes it prints `Original test suite: 201/201 PASSED`.

**Part 2: additional suite (79 checks, `extraCheck1` to `extraCheck79`).**
* Each check that fails prints its own `FAIL: <description>` line, and the remaining checks still run.
* After all checks, one final `assert "additional suite"` exits with status 1 if any check failed.
  Otherwise it prints `Additional test suite: 79/79 PASSED`.

If both parts pass, the file ends with a summary banner and the line `ALL TESTS PASSED SUCCESSFULLY`.
The counts in the banner (201, 79, 280) are fixed text. They are only reached when no assert has exited,
so seeing the banner means everything passed.

Phase 1 (parser + checker) is the parser and checker groups in the original suite (and checks 1 to 38 of the
additional suite); Phase 2 adds the evaluation groups. If the IDE hits its runtime limit, comment out part of
`tests.kl` and run it in pieces.

## Changes made to get the tests running in KLang

These are already in the files; they are listed so you can explain them.

| File | Change | Why |
|---|---|---|
| `common.kl` | `type Option t = Some t \| None;` is commented out | `Option` already exists in KLang, so defining it again clashes. `Result` is still defined here |
| `eval.kl` | Float comparisons in `applyBinary` use `<.`, `<=.`, `>.`, `>=.` instead of `<`, `<=`, `>`, `>=` | In KLang the plain comparison operators are for `Int`; numbers in MiniTS are `Float`. Float equality (`==`, `!=`) is unchanged |
| `parser.kl` | New `arrowBody` parser, used as the body of an arrow function in `arrowFunction` | The spec says an arrow body that is a record literal must be parenthesized. `arrowBody` skips whitespace and fails with `Record arrow body must be parenthesized` if the body starts with `{`. So `(): {} => {}` is rejected and `(): {} => ({})` is accepted |
| `tests.kl` | Output line of the original suite changed to `Original test suite: 201/201 PASSED`; additional suite and summary banner added | Extra checks of parser edge cases, type-checker edge cases, evaluation order, closures and the store, stage ordering and runtime errors |

### What the additional suite covers

| Checks | Area |
|---|---|
| 1 to 24 | Parser edge cases: record arrow bodies, keyword-prefix names, reserved words as parameter or field names, split `=>` and `<=`, comment inside an operator, malformed numbers, trailing commas, missing annotations, field assignment, unbraced `if`, comments at end of input and inside strings, tiny and non-finite number literals |
| 25 to 38 | Type checker: later bindings are invisible to earlier closures, shadowing with annotations, duplicates inside nested annotations, function and record type equality, `null` vs record, short-circuit operands still checked, unselected branches |
| 39 to 58 | Evaluation: Float comparisons, signed zero, left-to-right order, callee before arguments, lexical scope, record immutability, effects of false conditions, mutual recursion through assignment, shared closure state |
| 59 to 75 | Which stage fails first (parse, then type, then runtime), division by zero reached or skipped, defensive runtime errors on hand-built ASTs |
| 76 to 79 | Regression smoke tests of the main spec examples |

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
`Result` is `Ok a | Err e`, defined in `common.kl`. `Option` (`Some a | None`) is KLang's built-in type.
