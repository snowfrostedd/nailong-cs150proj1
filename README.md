<<<<<<< HEAD
# MiniTS Interpreter

An interpreter for MiniTS, a small statically typed imperative language, written in KLang
(`func-dynamic` dialect, declared in `dialect.txt`). It covers the full pipeline: a text-based
parser, a static type checker, and an evaluator with mutable variables, closures, and records.
=======
# MiniTS Interpreter (KLang, `func-dynamic`)

This project implements a MiniTS interpreter in KLang, supporting
text-based parsing, static type checking, expression evaluation,
statement execution, lexical scoping, and closures.

The `dialect.txt` file contains `func-dynamic`.
>>>>>>> 0daec82 (HAHAHAHAHAH)

## Project layout

| File | Contents | Spec section |
|---|---|---|
<<<<<<< HEAD
| `common.kl` | Shared helpers: `Result`, `assert`, `not`, list helpers, scope (environment) helpers | helper file |
| `syntax.kl` | AST definitions (types, expressions, statements) | 2 |
| `parser.kl` | Text-based parser combinators and the MiniTS grammar | 2 |
| `checker.kl` | Static type checker | 3 |
| `eval.kl` | Values, store, expression and statement evaluation | 4, 5 |
| `minits.kl` | Public interface: `run` and `getGlobal` | 6 |
| `tests.kl` | Test suite (parser, checker, evaluator, end-to-end) | 6 |

Each file `include`s the one before it, forming a chain:
`common <- syntax <- parser <- checker <- eval <- minits <- tests`.
Running `tests.kl` therefore loads the whole project.

## Running the tests

1. Keep all `.kl` files in the same folder.
2. Run `tests.kl` with the `func-dynamic` dialect, either in the KLang IDE or from the
   command line:

   ```
   <klang-command> tests.kl
   ```

The suite has two parts, both run in a single execution.

**Part 1: main suite (201 assertions).** Each test is written `assert "name" (condition);`.
The run stops at the first failure, printing `FAIL: <test name>` and exiting with status 1.
If every assertion passes, it prints:

```
Original test suite: 201/201 PASSED
```

**Part 2: additional suite (79 checks).** Each failing check prints its own
`FAIL: <description>` line and the remaining checks still run. A final assertion exits with
status 1 if any check failed; otherwise it prints:

```
Additional test suite: 79/79 PASSED
```

When both parts pass, the run ends with a summary and the line:

```
ALL TESTS PASSED SUCCESSFULLY
```

The counts in the summary are fixed text, printed only after every assertion has passed.

**Runtime limit.** The full suite is large (about 280 tests, each parsing and often type-checking
and executing a whole program). If the IDE's runtime limit is reached, raise the limit or comment
out part of `tests.kl` and run it in sections (parser, checker, evaluator).

## What the tests check

### Parser (Phase 1)
- Empty program, empty blocks, empty records, zero-parameter functions
- Leading and trailing whitespace, and `//` comments between grammar elements and at end of input
- Keyword boundaries (`letter` is an identifier, not `let` followed by `ter`) and reserved words
  rejected as identifiers, parameter names, and field names
- Operator precedence, left-associative binary operators, right-associative assignment,
  chained postfix calls and field accesses
- Longest-match operators (`===`, `!==`, `=>`, `<=`, `>=`, `&&`, `||`) and rejection of split
  operators such as `= = =`
- Arrow functions versus parenthesized expressions (backtracking), and the rule that a record
  literal arrow body must be parenthesized
- String escapes (`\"`, `\\`, `\n`, `\r`, `\t`), concatenation, and rejection of unknown escapes,
  raw newlines, and unterminated strings
- Number literals, including malformed and non-finite values
- Rejection of invalid characters and trailing non-comment text
- Line and column positions in parse errors

### Type checker (Phase 1)
- Every typing rule: literals, variables, assignment, unary and binary operators, functions,
  calls, records, field access, `let` (with and without annotations), blocks, `if`, `while`,
  and whole programs
- Record type equality independent of field order; function type equality ignoring parameter names
- Well-formed annotations: duplicate record fields and duplicate parameter names are rejected
- Scoping: shadowing in nested scopes is allowed, duplicates in one scope are rejected, a block
  restores the incoming environment, and `let x = x + 1` refers to an outer `x` or is an
  unbound-variable error
- Both operands of `&&` and `||`, both branches of `if`, and every loop body are checked
- Rejected programs: type mismatches, non-boolean conditions, wrong arity, non-function calls,
  missing fields, unbound variables, annotation mismatches

### Evaluator (Phase 2)
- All examples from the specification (factorial, counters, `makeAdder`, escaping closures,
  lexical scope and shadowing, higher-order functions, composition, functions stored in records)
- Environment/store behavior: closures capture locations, parameters get fresh locations,
  parameter assignment does not affect the caller's variable, blocks discard bindings but keep
  store updates
- Short-circuit `&&` and `||` (skipped operands have no effects)
- Left-to-right evaluation of call arguments and record fields, and callee-before-arguments
- Effects in a false loop condition, and fresh locations for each loop iteration
- Every operator, including Float comparisons, signed zero, and division by zero (reached and skipped)
- Recursion through assignment to a declared function variable
- Defensive runtime errors on hand-built, unchecked ASTs (invalid operand shapes, unbound names,
  wrong arity, missing fields, duplicate declarations), including the required check order

### End to end
- `run` performs parse, then type check, then execution, stopping at the first failing stage
- Parse, type, and runtime errors are distinguishable
- `getGlobal` reads current store values and returns `None` for absent or block-local names

## Public interface
=======
| `common.kl` | `Result`, `assert`, list helpers, and scope (environment) helpers | Helper file |
| `syntax.kl` | Abstract syntax tree (types, expressions, and statements) | 2 |
| `parser.kl` | Text-based parser combinators and grammar implementation | 2 |
| `checker.kl` | Static type checker | 3 |
| `eval.kl` | Runtime values, store, expression and statement evaluation | 4, 5 |
| `minits.kl` | Public interface: `run` and `getGlobal` | 6 |
| `tests.kl` | Parser, type checker, and evaluator tests | 6 |

Each file includes the preceding file in the dependency chain:
>>>>>>> 0daec82 (HAHAHAHAHAH)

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

<<<<<<< HEAD
Pairs such as `(Value, Store)` are represented as records (`{ value = ..., store = ... }`).
`Result` is `Ok a | Err e` and is defined in `common.kl`; `Option` (`Some a | None`) is KLang's
built-in type.

## Implementation notes

- **Numbers are Floats.** Arithmetic uses KLang's dotted Float operators (`+.`, `-.`, `*.`, `/.`)
  and comparisons use `<.`, `<=.`, `>.`, `>=.`. Float equality uses `==` and `!=`.
- **Parser state** is a record holding the source, offset, line, and column. Backtracking works
  by keeping the earlier state, since parsers never mutate it.
- **Record arrow bodies.** `arrowBody` rejects an unparenthesized `{` as an arrow body, so
  `(): {} => {}` is an error and `(): {} => ({})` is accepted.
- **Environment and store.** Environments map names to integer locations; the store maps
  locations to values and tracks the next free location, so locations are never reused.
- **Includes.** `tests.kl` includes `minits.kl` again at the start of the additional suite;
  KLang accepts the repeated include.
=======
Pairs such as `(Value, Store)` are represented as records
(`{ value = ..., store = ... }`), as permitted by the
project specification.

`Result` is defined in `common.kl` using the constructors
`Ok a | Err e`.

The built-in KLang `Option` type uses the constructors
`Some a | None`.
>>>>>>> 0daec82 (HAHAHAHAHAH)
