# The Sierp/Sierp-T Language Principles

**Specification, section 00.** This document defines what Sierp and
Sierp-T are, what their paradigm is, which boundaries they do not cross,
and how they are separated from their tooling.

This document describes the **language**: what a program means, which
types exist, how syntax and semantics are structured. It does not describe
compilers, architectures, or the state of their implementations. It may
touch on these only where needed for a precise description of the language.

Specification versions: see [CHANGELOG](../CHANGELOG.md). Backwards
compatibility is not a goal (see [Known limitations](#5-known-limitations)).

---

## Table of contents

1. [What Sierp and Sierp-T are](#1-what-sierp-and-sierp-t-are)
2. [The paradigm](#2-the-paradigm)
3. [The goals of the languages](#3-the-goals-of-the-languages)
4. [What the languages deliberately do not have](#4-what-the-languages-deliberately-do-not-have)
5. [Known limitations](#5-known-limitations)
6. [The language contract](#6-the-language-contract)
7. [Positioning](#7-positioning)
8. [The language and its tools](#8-the-language-and-its-tools)
9. [Error classes](#9-error-classes)

---

## 1. What Sierp and Sierp-T are

**Sierp** is a systems programming language for binary hardware.
**Sierp-T** is a systems programming language for ternary hardware.

Sierp/Sierp-T's syntax is Rust-like: `let`, `mut`, `impl`, `trait`, `match`, `dyn`,
curly braces, `snake_case`/`PascalCase`. This is not Rust compatibility:
the differences are fundamental — no borrow checker, no exceptions, no
`bool` (`bit`/`trit`), `if` is a statement, not an expression (three-armed
in Sierp-T), no default values.

Sierp and Sierp-T these are two distinct languages sharing one syntax, one philosophy, and
one tooling ecosystem. They are **not versions of each other**:

- different number systems;
- different sets of primitive types (`bit`/`byte`/`int`/`long` versus
  `trit`/`tryte`/`nyte`/`word`);
- different target architectures and instruction sets;
- different condition semantics: the result of a comparison is a `bit`
  (Sierp) or a `trit` (Sierp-T).

The positioning is that of equals: neither primary nor secondary. Each
language has its own niche. Shared philosophy, shared syntax, distinct
cores.

## 2. The paradigm

The paradigm of Sierp/Sierp-T is **systems-oriented, procedural, modular,
and data-oriented**, with interfaces through composition and lambdas. It is
neither "OOP" nor "functional".

Three principles:

- **Freedom.** The language does not coerce. The programmer decides. The
  compiler translates; it does not judge.
- **Trust.** The programmer owns correctness. The language does not
  guarantee correctness. A working program is the practical evidence of
  correctness.
- **Transparency.** What you write is what runs. No hidden actions, no
  magic.

The compiler warns only about errors — not about style, not about beauty.
Style is the programmer's responsibility.

### Consequences of the paradigm

1. **No `bool`.** The result of comparisons and logical operations is a
   `bit` (Sierp) or a `trit` (Sierp-T). A separate boolean type would be a
   wrapper over a number that adds nothing.
2. **No borrow checker**, no forced ownership checks.
3. **No garbage collector.** Memory is released explicitly; arenas are
   available. RAII as implicit destructors does not exist.
4. **No metaprogramming**: no macros, no derive, no reflection.
5. **No dynamic typing.** Static typing is mandatory.
6. **No class inheritance.** Only interfaces (`trait`) and composition.
7. **Attributes do not affect program semantics.** A program with
   attributes and without them is the same program.
8. **Backwards compatibility is not a goal.** The language is young and
   evolving; changes are recorded in the specification (see CHANGELOG).

### What the paradigm does not include

- correctness guarantees — a working program is the evidence;
- forced checks — everything is optional, via tool options;
- magic — no hidden actions;
- architecture coupling — the language is one thing, the architecture
  another;
- competition with Rust or C — its own niche, coexistence.

### What this means in practice

- The compiler is simple: no elaborate checks beyond what is necessary.
- The execution environment is simple: registers and memory, no magic.
- The programmer is responsible: whatever happens is their decision.
- Extensions are optional: the compiler's safe mode is a tool option,
  not a property of the language and not an imposed mechanism.
- There is one program: with or without attributes, with or without a
  tool's safe mode — it is the same program.

## 3. The goals of the languages

1. **High-level hardware programming.** Code expresses intent; the
   compiler turns it into machine instructions.
2. **Systems programming.** Operating systems, drivers, embedded systems:
   hardware control like in C, but without C's traps.
3. **Neural networks.**
4. **Modularity.** Ready-made modules for common tasks: finance, units of
   measurement, calendars, strings, mathematics.

The preferred implementation path is **native compilation for the target
hardware**: systems tasks require direct control over registers, the stack,
entry points, and memory layout. Other paths (transpiling to C, running on
a VM) are possible — there can be many compilers, for different purposes.
The native path is neither the only one nor "the main one" — it is the more
appropriate one for what these languages are for. There are no hard
constraints.

## 4. What the languages deliberately do not have

- **No garbage collector.** GC pauses are unpredictable, metadata overhead
  is significant, and a GC manages only memory (files, sockets, locks are
  outside its scope). Instead: the stack, explicit allocators, arenas,
  attributes.
- **No borrow checker.** In systems code (drivers, kernels, DMA) control
  matters more than static analysis. Correctness is the programmer's
  responsibility; hazardous places are marked with attributes.
- **No `usize`/`isize`.** In Sierp, `int` is 32 bits and `long` is 64 bits,
  with explicit widths; in Sierp-T, `word` is 27 trits. A `usize` type is
  unnecessary: indexing works with any integer.
- **No dynamic typing.** Static typing is mandatory.
- **No class inheritance.** Only interfaces (`trait`) and composition.
- **No reflection or metaprogramming.** They make code opaque.

## 5. Known limitations

Sierp/Sierp-T deliberately refrain from a number of things. These are not
"unfinished features" or "gaps that will be closed someday" — they are
boundaries the language does not cross by its very nature: they follow
from the paradigm (section 2), the goals (section 3), and the list of
omissions (section 4). A limitation is not a "flaw" — it is the price of a
choice: freedom is paid for by the language not protecting against errors;
trust by checks remaining with the programmer; transparency by nothing
happening "on its own".

1. **The language does not guarantee program correctness.** There is no
   proof of correctness, no invariant checking, no automatic detection of
   logical errors beyond syntax and types. A program that compiles can be
   logically wrong. If guarantees are needed, another language is chosen;
   Sierp coexists, it does not compete.
2. **The language does not protect against memory management errors.** No
   GC, no borrow checker, no lifetime checks, no double-free or
   use-after-free detection. All of this is the programmer's
   responsibility; memory bugs are caught by tests, external tools, and
   review — not by the language.
3. **The language does not protect against data races and concurrency
   issues.** There is no ownership model for threads and no
   thread-safety checking. Synchronization is the programmer's
   responsibility — the norm in systems code.
4. **The language does not protect against undefined behavior** in the
   general case (null dereference, overflow breaking program logic,
   initialization). Exception: the language inserts **cheap checks by
   default** — division by zero, array bounds (opt-out via an attribute),
   null-pointer dereference — producing an error of class `R`. The line is
   drawn by the cost of the check, not by the severity of the error;
   details are in the section on runtime errors.
5. **The language does not guarantee determinism for all numeric formats.**
   `f32`/`f64` follow IEEE 754 with all of its properties: NaN, −0.0,
   dependence on operation order and architecture. For determinism there
   are `fixed<N>`, `decimal`, `posit`, `takum` (and `tekum` in Sierp-T),
   but the choice of format belongs to the programmer. The language does
   not "fix" IEEE 754 and does not impose a deterministic format by
   default.
6. **The language does not guarantee portability across architectures.**
   A program written for one target architecture is not required to run on
   another: number systems, types, instructions, available formats, and
   attributes differ. What the language promises is not portability but
   something else: **the rules of the language are the same** regardless
   of the architecture.
7. **The language does not guarantee compatibility between versions.**
   Syntax, semantics, and the standard library may change; changes are
   recorded in the specification and the CHANGELOG. Compilers written
   against an older specification are not a reference — they implement an
   older version of the language.
8. **The language does not guarantee performance.** It promises control:
   code close to the hardware, attributes (`#[inline]`, `#[register]`,
   `#[stack]`), format choices, direct pointer work. Optimization quality
   is a property of a particular compiler, not a guarantee of the
   language.
9. **The language is not "safe by default"** in the sense of Rust, Swift,
   or Go. The safe mode is a tool option, not a property of the language.
   If safety by default is needed, another language is chosen.
10. **The language is not "the most expressive" or "the most convenient".**
    Without macros, metaprogramming, and "it just works", some things take
    several lines instead of one, or explicit actions instead of automatic
    ones. This is a boundary of the niche, not a defect.
11. **The language does not promise "everything out of the box".** Standard
    library modules are part of the language, but their presence in a
    particular compiler is the state of that compiler. An incomplete
    compiler is a legitimate Sierp compiler.
12. **The language does not guarantee acceptance by the community or the
    industry.** The language is young, without decades of ecosystem or
    production code at scale. This is a stage of life, not a technical
    property; it is fixed by time and work.

## 6. The language contract

The two lists below are not "good" and "bad" — they are a contract: what
the language takes upon itself and what it leaves to the programmer.

**The language does not guarantee:** program correctness; memory safety;
freedom from data races; defined behavior beyond cheap checks; `f32`/`f64`
determinism; portability across architectures; compatibility between
versions; performance; safety by default; maximum expressiveness;
"everything out of the box"; ecosystem maturity.

**The language guarantees:** syntax and semantics (what you write is what
runs); control over memory and hardware through explicit mechanisms;
transparency (no hidden actions); freedom (the programmer decides — the
compiler translates); trust (the programmer owns correctness, the language
does not judge); plus cheap checks by default (division by zero, bounds,
null pointer — class `R`), stated explicitly in the section on runtime
errors.

A programmer choosing Sierp reads both lists and decides whether such a
contract suits them.

## 7. Positioning

Sierp and Sierp-T are equal systems languages for different number systems.

Sierp is **not a competitor to Rust and not a competitor to C**. Rust
offers control and guarantees — those who need them choose Rust. C offers
compatibility and maturity. Sierp offers freedom with modern tooling,
without coercion. Sierp does not compete — Sierp coexists.

Responsibility rests with the programmer. The language offers no
correctness guarantees; a working program is the only practical evidence
of correctness. Everything else is assistance, not verdicts.

## 8. The language and its tools

The language is a contract: what a program means, which types exist, how
syntax and semantics are structured. Everything around the language —
compilers, IDEs, linters, formatters, debuggers, build systems — is **not
part of the language but tooling that works with it**. Every tool is
optional: with or without it, the program is the same program.

From this follows the essential point: **the language knows nothing about
tools.** The language specification contains no compiler descriptions, no
diagnostic codes, no IDE settings, no object file formats. All of this
lives in separate documents, each about its own tool.

- **A compiler** translates the program into machine code, bytecode, or
  another language. There can be many compilers — for different
  architectures, purposes, and in different implementation languages; none
  is "the main one". An incomplete compiler (one that has not implemented
  some construct of the language) is a legitimate implementation of a
  subset of the language. How a compiler reports what it has not
  implemented is its own business.
- **Diagnostics** (codes, messages, severity levels) belong to the
  compiler, not the language. The language says: "a duplicate `let` in the
  same scope is an error"; what to call it is the compiler's decision. The
  language specification contains only error classes (section 9).
- **IDEs, linters, formatters** are options. A linter suggests; the
  language permits. A formatter imposes a style; the language does not
  require one.
- **The safe mode** is a tool option that adds restrictions on potentially
  hazardous actions. It is an add-on, not a "language mode": the language
  has no "safe" and "unsafe" constructs. The safe mode does not guarantee
  the absence of errors — it helps one work more carefully.
- **Debuggers and build systems** depend on the compiler and architecture
  and are described in their own documents.

The separation of kinds is fundamental: the language here, the tools in
separate documents. They must not be mixed.

## 9. Error classes

Errors are marked not with codes but with classes — Latin letters shared
by all compilers:

| Class | Meaning |
|---|---|
| `N` | not supported by the compiler |
| `S` | semantic error in the program |
| `P` | syntactic error in the program |
| `L` | lexical error in the program |
| `A` | not applicable on this architecture |
| `R` | runtime error |

Diagnostic codes (of any kind) belong to the diagnostics document of a
particular compiler, not to the language. The language specification
contains no codes — only classes. If the coding system changes tomorrow,
the specification does not budge: there are no codes in it.

The distinction between classes is a matter of the language, because it
concerns the program's relation to the rules of the language and to
execution: "the program violates a rule" (`S`, `P`, `L`), "the compiler
cannot do this" (`N`), "the wrong architecture" (`A`), "a runtime event"
(`R`). **How** a compiler marks the classes — with letters, words, colors,
codes — is a matter of the compiler.
