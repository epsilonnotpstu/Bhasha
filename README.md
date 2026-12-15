# Bhasha compiler

A readable, hand-written teaching compiler for a small statically typed language with romanised and Unicode Bangla keywords. It has a scanner, LL-style recursive-descent parser, scoped type checker, inspectable TAC listing, and portable reference VM.

![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![Tests: pytest](https://img.shields.io/badge/tests-pytest-0A9EDC?logo=pytest&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

```mermaid
flowchart LR
  S[.bh source] --> L[Lexer]
  L --> P[Parser / AST]
  P --> M[Semantic analysis]
  M --> I[TAC + CFG + optimizer]
  I --> V[Reference VM]
  I --> N[Native ELF via GCC]
  I --> W[Minimal WAT]
```

## Table of Contents

- [Features](#features)
- [The Bhasha Language](#the-bhasha-language)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [Backends](#backends)
- [Browser Playground](#browser-playground)
- [Project Structure](#project-structure)
- [Documentation](#documentation)
- [Status and Roadmap](#status-and-roadmap)
- [License](#license)
- [Author](#author)

## Features

- **Lexer:** a hand-written deterministic character scanner that records the line and column of every token. It accepts romanised and Unicode Bangla keywords.
- **Parser:** recursive descent with precedence climbing for expressions, producing an inspectable AST.
- **Semantic analysis:** scoped symbol tables (one dictionary per lexical scope) and type checking. The only implicit conversion is `int -> float` widening.
- **Intermediate representation:** three-address code (TAC), a control-flow graph built with the leaders algorithm, and an optimiser. The optimiser does constant and copy propagation, constant folding, algebraic identities, local common-subexpression elimination and liveness-based dead-code elimination.
- **Reference VM:** the AST VM is the reference execution path. The other backends are tested against it.
- **Additional backends:** native ELF through GCC-generated C, experimental hand-written x86-64 backends, an experimental TAC interpreter, and WebAssembly text (WAT) output.
- **Diagnostics:** lexical, syntax, semantic and type errors, each with a fixture in `examples/`.
- **Browser playground:** tabs for Output, Tokens, AST, TAC, Optimized TAC, the CFG and Diagnostics.

## The Bhasha Language

Every keyword has a romanised form, and most also have a Unicode Bangla form:

| Romanised | Bangla | Meaning |
|---|---|---|
| `dhoro` | `ধরো` | declare a variable |
| `purno` / `doshomik` / `huen` | `পূর্ণ` / `দশমিক` / — | `int` / `float` / `bool` types |
| `shotto` / `mittha` | `সত্য` / `মিথ্যা` | `true` / `false` |
| `jodi` / `nahole` | `যদি` / `নাহলে` | `if` / `else` |
| `jotokkhon` | `যতক্ষণ` | `while` |
| `cholo … theke …` | `চলো` | counted `for` loop |
| `thamo` / `choluk` | `থামো` / `চলুক` | `break` / `continue` |
| `kaj` / `ferot` | `কাজ` / `ফেরত` | function definition / `return` |
| `dekhao` / `poro` | `দেখাও` / `পড়ো` | print / read input |
| `ebong` / `ba` / `na` | — | `and` / `or` / `not` |

Example (`examples/factorial.bh`):

```text
kaj fact(purno n): purno {
  jodi n <= 1 { ferot 1; }
  ferot n * fact(n - 1);
}
dekhao fact(5);
```

The complete EBNF grammar and the operator precedence table are in [`docs/grammar.md`](docs/grammar.md).

## Getting Started

### Prerequisites

- Python **3.11+**
- GCC, for the native ELF output (`-o`) and `--asm`
- Optional: Graphviz to render the DFA diagram, and Wasmtime (installed through pip, see below) for the WebAssembly execution tests

### Setup

```sh
git clone https://github.com/epsilonnotpstu/Bhasha.git
cd Bhasha
make setup
.venv/bin/bhasha examples/factorial.bh --tokens --ast --tac --run
```

`make setup` creates `.venv` and installs the package in editable mode with the development extras (`pytest`, `pytest-cov`). After setup, `make test`, `make coverage`, `make demo` and `make playground` use the project virtual environment automatically.

### Make targets

| Target | What it does |
|---|---|
| `make setup` | Create `.venv` and install `bhasha` with the dev extras |
| `make test` | Run the test suite (`pytest -q`) |
| `make coverage` | Run the tests with a coverage report |
| `make demo` | Run `examples/factorial.bh` on the reference VM |
| `make native-demo` | Compile the factorial example to a native ELF in `build/` and run it |
| `make playground` | Start the browser playground |
| `make optimization-report` | Run `tools/optimization_report.py` |
| `make live-demo` | VM run, TAC and optimisation stats, native build, then the test suite |
| `make clean` | Remove `.venv`, caches, `build/` and packaging artefacts |

## Usage

```sh
.venv/bin/bhasha <file.bh> [options]
```

| Option | Description |
|---|---|
| `--tokens`, `--ast`, `--symtab` | Print the token stream, AST or symbol tables |
| `--tac`, `--opt-tac`, `--cfg`, `--stats` | Print TAC, optimised TAC, the CFG or optimisation statistics |
| `--run` | Execute on the AST reference VM |
| `--run-tac` | Execute the TAC on the experimental TAC interpreter |
| `-O0`, `-O1`, `-O2` | Select the optimisation level (see below) |
| `-o FILE` | Build a native ELF (via GCC by default) |
| `--asm` | Show the GCC-generated System V x86-64 assembly |
| `--direct-x86` | With `-o`: use the experimental hand-written x86-64 backend |
| `--tac-x86` | With `-o`: use the experimental direct TAC-to-x86 backend |
| `--wat`, `--wat-host` | Emit WebAssembly text (final-value or host-I/O mode) |
| `--emit-all OUTDIR` | Export tokens, AST, TAC, optimised TAC and the CFG (and WAT when supported) |

Use `make test` for the test suite. The AST VM is the reference execution path; native and WebAssembly backends support the subsets described below.

The `examples/` folder contains eleven valid programs, each with an `.expected` output file: hello, arithmetic, recursive factorial, loops, GCD, conditionals, iterative and recursive Fibonacci, arrays, multi-function calls and an optimisation demo. It also contains lexical, syntax, semantic and type error inputs.

Export tokens, AST, TAC, optimised TAC, and CFG together with `.venv/bin/bhasha examples/factorial.bh --emit-all build/factorial`.

## Backends

### Native ELF (GCC)

Native ELF for the supported language subset: `.venv/bin/bhasha examples/factorial.bh -o fact && ./fact`.

Inspect the corresponding GCC-generated System V x86-64 assembly with `.venv/bin/bhasha examples/factorial.bh --asm`.

### Experimental hand-written x86-64

The experimental hand-written x86-64 backend can be selected with `.venv/bin/bhasha examples/factorial.bh --direct-x86 -o fact`; this also creates `fact.s`. It supports integer and floating-point arithmetic, scalar input, strings, fixed arrays and functions including recursion and mixed numeric arguments. It lowers the AST directly and does not yet provide complete language or numeric edge-case equivalence.

### Experimental direct TAC-to-x86

`.venv/bin/bhasha examples/factorial.bh --tac-x86 -O0 -o fact` selects an experimental **direct TAC-to-x86** backend and writes `fact.s` plus an ELF. Its current subset supports signed 64-bit integer scalars, arithmetic, control flow, globals, recursion, integer input/output and integer parameters passed in registers or on the stack. It explicitly rejects arrays, floating point and non-integer output. `-O1`/`-O2` select optimized TAC; `-O0` selects original TAC. Arithmetic overflow and the signed minimum divided by -1 are not yet equivalent to the Python VM.

### TAC interpreter and optimisation levels

`.venv/bin/bhasha examples/factorial.bh --run-tac -O2` executes the optimized inspection TAC. The experimental TAC interpreter supports recursion, arrays and scalar input; it reports unsupported instructions instead of silently skipping them.

For `--run-tac`, `-O0` executes the original TAC and `-O1`/`-O2` use the current optimizer (both currently select the same passes). For GCC-native `-o` and `--asm`, these flags select GCC's corresponding optimization level. The AST `--run` and experimental direct x86 backend do not execute optimized TAC.

### WebAssembly text (WAT)

`--emit-all` additionally writes `program.wat` when the program fits the default WAT subset. `.venv/bin/bhasha program.bh --wat` emits a module whose `run()` returns the final numeric output; it rejects input, printing inside functions and mixed output types.

`.venv/bin/bhasha program.bh --wat-host` emits a module with host I/O, including multiple outputs, string literals, and input. It exports `memory` and `run() -> i32` (which returns zero). The host must provide imports under `host`: `print_i32(i32)`, `print_bool(i32)`, `print_f64(f64)`, `print_string(i32, i32)` (UTF-8 pointer and byte length in exported memory), `read_i32() -> i32`, and `read_f64() -> f64`. The host is responsible for rendering values, reading and validating input, and handling traps. Fixed-size integer, Boolean and float arrays are supported at top level and in local scopes, including recursive functions. Dynamic array sizes and full language parity remain unfinished. A host callback must not re-enter the same instance's `run` while it is active.

WAT integers use 32-bit WebAssembly arithmetic; integer overflow and input range therefore do not have the same semantics as the reference VM's integers.

To run optional WebAssembly execution tests, install `.venv/bin/pip install -e '.[wasm-test]'` and run `make test`; without Wasmtime those tests are skipped.

## Browser Playground

Start the browser playground with `make playground` (or `PYTHONPATH=src python3 -m bhasha.playground`), then visit `http://localhost:8000`. The server listens on `127.0.0.1` only.

The playground presents Output, Tokens, AST, TAC, Optimized TAC, an inline SVG CFG plus DOT, optimisation stats, and Diagnostics in tabs.

Playground runs are limited to 100,000 VM steps so an accidental infinite loop returns a diagnostic. The command-line VM has no step limit by default.

![Bhasha playground](docs/screenshots/playground.png)

## Project Structure

```text
Bhasha/
├── src/bhasha/
│   ├── lexer.py, parser.py, ast_nodes.py   # front end
│   ├── semantic.py, diagnostics.py         # scopes, types, error reporting
│   ├── irgen.py, cfg_new.py, optimizer.py  # TAC, CFG, optimiser
│   ├── backend/                            # VM, TAC VM, GCC/x86 backends, WAT
│   ├── cli.py                              # `bhasha` command
│   └── playground.py                       # playground HTTP server
├── tools/
│   ├── playground/index.html               # playground UI
│   ├── first_follow.py, dfa_demo.py        # grammar and DFA tooling
│   └── optimization_report.py
├── examples/                               # .bh programs + .expected outputs
├── tests/                                  # pytest suite
├── docs/                                   # grammar, design, report, slides, DFA
├── Makefile
└── pyproject.toml
```

## Documentation

| Document | Contents |
|---|---|
| [`docs/grammar.md`](docs/grammar.md) | EBNF grammar, precedence, FIRST/FOLLOW and DFA tooling |
| [`docs/first_follow.md`](docs/first_follow.md) | Generated FIRST/FOLLOW table |
| [`docs/design.md`](docs/design.md) | Design notes: scanner, scopes, CFG, optimiser, arrays, WAT memory |
| [`docs/report.md`](docs/report.md) | Project report |
| [`docs/dfa.svg`](docs/dfa.svg) | Lexer DFA diagram (generated by `tools/dfa_demo.py`) |
| [`docs/slides_outline.md`](docs/slides_outline.md), [`docs/demo_script.md`](docs/demo_script.md), [`docs/viva_qa.md`](docs/viva_qa.md) | Presentation and viva material |

## Status and Roadmap

Detailed phase checkpoints and the latest test results are in [`PROGRESS.md`](PROGRESS.md). The implementation plan is in [`PLAN.md`](PLAN.md), and the remaining hardening items are in [`FINAL_PHASE.md`](FINAL_PHASE.md). In summary:

- **Complete:** lexer, parser, semantic analysis, TAC, CFG, optimiser, reference VM, CLI, playground, golden examples and error fixtures.
- **Partial:** GCC-native ELF, `--asm`, the hand-written and TAC-native x86-64 backends, and the WAT backend.
- **Open:** complete parity across the backends, and dynamic arrays in WAT.

## Contributing

This is a course project, but issues and pull requests are welcome. Please run `make test` before you open a pull request. When you add a feature to a backend, add tests that check it against the reference VM.

## License

This project is licensed under the [MIT License](LICENSE).

## Author

**Md. Afridi Alom Pranto** — Patuakhali Science and Technology University (PSTU), Bangladesh
GitHub: [@epsilonnotpstu](https://github.com/epsilonnotpstu)
