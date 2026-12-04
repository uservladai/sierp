# Sierp/Sierp-T

Systems programming languages: Sierp for binary hardware,
Sierp-T for ternary hardware. Two distinct languages sharing one
syntax, one philosophy, and one tooling ecosystem. Neither is a
version of the other: different number systems, different types,
different target architectures.

The names come from the Sierpiński triangle: Sierp is the binary language,
Sierp-T the ternary one ("T" for ternary). The name is written without the
diacritic for ease of typing and searching.

Etymology carries substantive meaning, not just decoration: Sierp is a binary language, Sierp-T is a ternary one. The Sierpiński triangle is a self‑similar figure at the intersection of binary and ternary (constructed by dividing by 3 and discarding the middle; fractal dimension log 3 / log 2). Two languages with the same syntax and different numeral systems — that is precisely self‑similarity. For a ternary language, the origin of the name from the triangle is not an anachronism, but the first aim of the intent.

## Three principles

- **Freedom.** The language does not coerce. The compiler translates,
  it does not judge.
- **Trust.** The programmer owns correctness.
- **Transparency.** What you write is what runs. No hidden magic.

## What it is

- A systems language: procedural + modular + data-oriented, interfaces
  through composition, lambdas, no classes.
- Statically typed with explicit widths: `int` is 32 bits, `long` is
  64 bits; in Sierp-T, `word` is 27 trits.
- No `bool`: comparisons yield `bit` (Sierp) or `trit` (Sierp-T).
- Multiple floating-point formats by choice: IEEE 754, posit, takum,
  decimal, fixed<N>; in Sierp-T, tekum.

## What the languages deliberately do not have

- No garbage collector — pauses and metadata overhead don't fit
  systems code.
- No borrow checker — control matters more than static analysis.
- No macros, no reflection, no metaprogramming — transparency first.
- No class inheritance — interfaces and composition only.
- Backwards compatibility is not a goal. The language is young
  and evolving.

The full list of limitations, with rationale, is in the spec
([spec/00-principles.md](spec/00-principles.md)).

## Positioning

Sierp is not a competitor to Rust or C. Rust offers guarantees;
C offers compatibility and maturity. Sierp offers freedom with modern
tooling, without coercion. Sierp does not compete — it coexists.

## Status

The language is under active development. The spec for levels 1–2
(philosophy, types) is the most stable part. Compilers, the standard
library, and the safe mode are in progress; see the
[roadmap](ROADMAP.md).

## Documents

- [Language specification](spec/) — the language only: types, syntax,
  semantics.
- [A tour of the language](tour/) — short annotated examples.
- [Tooling](tools/) — compilers and ecosystem: separate repositories.

The language and its tools are different kinds of things. A compiler
translates the language; the language spec says nothing about
diagnostic codes or IDE settings.

## How the documentation is organized

The specification develops through levels of elaboration (1–6):

- levels 1–2 — the language as a contract: what is guaranteed to the
  programmer and why it was decided that way;
- levels 3–4 — implementation and verification: code generation,
  diagnostics, tests;
- levels 5–6 — practice and governance: idioms, the decision registry.

A level denotes the depth of elaboration of a section, not a "version" of
the language. Language parts are numbered in Roman numerals (Part I,
Part II…), and the document's lifecycle status (draft, final, standard) is
a separate axis. The full description is in
[docs/meta/spec-levels.md](docs/meta/spec-levels.md) (for contributors).

## License

The code is licensed under the MIT license (see LICENSE). The specification
and documentation are CC-BY-4.0. The text's license does not restrict
implementing the language: the rules described in the spec are not protected
by copyright.
