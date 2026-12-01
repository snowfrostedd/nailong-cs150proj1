# MiniTS Interpreter (KLang, `func-dynamic`)

This project implements a MiniTS interpreter in KLang, supporting
text-based parsing, static type checking, expression evaluation,
statement execution, lexical scoping, and closures.

The `dialect.txt` file contains `func-dynamic`.

## Files

| File | What it holds | Spec section |
|---|---|---|
| `common.kl` | `Result`, `assert`, list helpers, and scope (environment) helpers | Helper file |
| `syntax.kl` | Abstract syntax tree (types, expressions, and statements) | 2 |
| `parser.kl` | Text-based parser combinators and grammar implementation | 2 |
| `checker.kl` | Static type checker | 3 |
| `eval.kl` | Runtime values, store, expression and statement evaluation | 4, 5 |
| `minits.kl` | Public interface: `run` and `getGlobal` | 6 |
| `tests.kl` | Parser, type checker, and evaluator tests | 6 |

Each file includes the preceding file in the dependency chain:

```text
common <- syntax <- parser <- checker <- eval <- minits <- tests
```

This ensures that no file is included twice.

## How to Run the Tests

1. Open the project files in the KLang IDE.
2. Select the `func-dynamic` dialect.
3. Set the execution time limit to `150`.
4. Open and run `tests.kl`.
5. Check the output for the test results.

If a test fails, the program prints `FAIL: <test name>`
and exits with status 1.

If all tests pass, the program displays a successful test
completion message.

Phase 1 covers parsing and static type checking, while
Phase 2 covers expression evaluation, statement execution,
and the public interpreter interface.

If the IDE still reaches its execution time limit, the
test suite may be divided into smaller groups and run separately.

## Public Interface

```text
parse        : String -> Result Program ParseError
checkExpr    : Expr -> TypeEnv -> Result Type TypeError
checkStmt    : Stmt -> TypeEnv -> Result TypeEnv TypeError
checkProgram : Program -> Result Unit TypeError

evalExpr     : Expr -> Env -> Store -> Result {value, store} RuntimeError
execStmt     : Stmt -> Env -> Store -> Result {env, store} RuntimeError
execProgram  : Program -> Result Execution RuntimeError

run          : String -> Result Execution Error
getGlobal    : Execution -> String -> Option Value
```

Pairs such as `(Value, Store)` are represented as records
(`{ value = ..., store = ... }`), as permitted by the
project specification.

`Result` is defined in `common.kl` using the constructors
`Ok a | Err e`.

The built-in KLang `Option` type uses the constructors
`Some a | None`.