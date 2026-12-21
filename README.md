# first-examples

Example programs for the [First programming language](https://github.com/akkeshavan/first) — a functional-first language with a built-in proof system.

Each example is a self-contained project with a `main.first` source file and a `fir.json` manifest. All examples compile and run on macOS (Apple Silicon) and Linux x86_64.

## Applications

Real programs that demonstrate First's functional programming features.

| # | Example | Demonstrates |
|---|---------|-------------|
| 01 | [fizzbuzz](applications/01-fizzbuzz/) | if-else expressions, string formatting, for loops |
| 02 | [factorial-fibonacci](applications/02-factorial-fibonacci/) | recursion, pattern matching on Int |
| 03 | [safe-sorted-array](applications/03-safe-sorted-array/) | refinement types (`{{ n: Int where n >= 0 && n <= 100 }}`), insertion sort, compile-time bound checking |
| 04 | [expression-evaluator](applications/04-expression-evaluator/) | ADTs, recursive evaluation, match expressions |
| 05 | [json-parser](applications/05-json-parser/) | string parsing, nested ADTs, Option |
| 06 | [cli-todo](applications/06-cli-todo/) | mutable state via functional update, Array operations |
| 07 | [rest-crud-api](applications/07-rest-crud-api/) | interaction blocks, HTTP simulation |
| 08 | [matrix-library](applications/08-matrix-library/) | Float arithmetic, 2D array indexing |
| 09 | [parser-combinators](applications/09-parser-combinators/) | higher-order functions, Result type |
| 10 | [red-black-tree](applications/10-red-black-tree/) | balanced BST, complex ADT with invariants |
| 11 | [state-machine](applications/11-state-machine/) | algebraic state, transition functions |
| 12 | [chat-server](applications/12-chat-server/) | simulation loop, Array as message queue |
| 13 | [multi-file-app](applications/13-multi-file-app/) | multi-file project with `src/` subfolders; `module src/X;` declarations |
| 14 | [first-library](applications/14-first-library/) | reusable `mathlib/` library with sub-modules and a `module.first` entry point |
| 15 | [refinement-loan](applications/15-refinement-loan/) | refinement types for financial invariants: `Principal`, `AnnualRate`, `LoanTerm` with Z3-verified bounds |
| 16 | [vec-recommendation](applications/16-vec-recommendation/) | `Vec<Int, n>` dependent types: dot product enforces same-dimension vectors at compile time |
| 17 | [result-pipeline](applications/17-result-pipeline/) | `Result<T,E>` railway pattern: `andThen` monadic bind, validator chaining, `isErr`/`unwrapOrResult` |
| 18 | [interaction-fizzbuzz](applications/18-interaction-fizzbuzz/) | `Interaction<T>` as first-class value: deferred I/O, `>>=` composition, `Array<Interaction<Unit>>` run on demand *(requires fir ≥ 0.6.0)* |

## Theorems

Formal specifications and proofs using First's built-in `axiom` and `theorem` constructs.

| # | Example | Demonstrates |
|---|---------|-------------|
| 01 | [peano-arithmetic](theorems/01-peano-arithmetic/) | Peano Nat ADT, add/mul axioms, ring homomorphism |
| 02 | [list-properties](theorems/02-list-properties/) | List ADT, append associativity, map length |
| 03 | [fizzbuzz-spec](theorems/03-fizzbuzz-spec/) | formal spec of a program, divisibility axioms |
| 04 | [insertion-sort](theorems/04-insertion-sort/) | SortedList invariant, insert preserves sorting |
| 05 | [option-monad-laws](theorems/05-option-monad-laws/) | monad left/right identity, associativity |
| 06 | [functor-laws](theorems/06-functor-laws/) | functor identity and composition laws as axioms for concrete types Option and List (not higher-kinded) |
| 07 | [binary-search-correctness](theorems/07-binary-search-correctness/) | correctness and completeness of binary search |
| 08 | [pigeonhole](theorems/08-pigeonhole/) | pigeonhole principle via counting |
| 09 | [vec-operations](theorems/09-vec-operations/) | `Vec<T,n>` dependent type: length tracked in type, axioms for `vecConcat`, `vzip`, `replicate`, `head` |
| 10 | [cantors-theorem](theorems/10-cantors-theorem/) | set predicates, Cantor diagonal argument |
| 11 | [matrix-associativity](theorems/11-matrix-associativity/) | 2x2 matrix ring laws, associativity, distributivity |
| 12 | [parser-roundtrip](theorems/12-parser-roundtrip/) | parse/format roundtrip property, format injectivity |

## Building and running

Install the First compiler: https://github.com/akkeshavan/first#installation

```sh
# compile an example
firstc applications/01-fizzbuzz/main.first -o fizzbuzz

# run it
./fizzbuzz
```

Multi-file examples (13, 14) need an extra `--lib-path` pointing at the project root so the compiler can find subfolder modules:

```sh
# single-file examples
firstc applications/01-fizzbuzz/main.first -o fizzbuzz

# multi-file examples — pass the project directory as an extra lib-path
cd applications/13-multi-file-app
firstc main.first --lib-path <stdlib> --lib-path . -o report

cd applications/14-first-library
firstc main.first --lib-path <stdlib> --lib-path . -o demo
```

## License

MIT
