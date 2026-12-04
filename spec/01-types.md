# Sierp/Sierp-T Types

**Specification, section 01.** This document defines the type system of both
languages: primitives, composite types, flexible forms, floating-point formats,
parameterized types, and the rules shared by all types.

Language principles are in [section 00](00-principles.md). Error classes (`S`,
`R`, `A`, etc.) referenced here are defined there
([section 9](00-principles.md#9-error-classes)). Memory (alloc, arenas, freeing)
is in [section 03](03-memory.md). Runtime errors are in
[section 04](04-errors.md).

---

## Table of contents

1. [Principles of the type system](#1-principles-of-the-type-system)
2. [Primitive types of Sierp](#2-primitive-types-of-sierp)
3. [Primitive types of Sierp-T](#3-primitive-types-of-sierp-t)
4. [Composite types](#4-composite-types)
5. [Flexible forms: values and addresses](#5-flexible-forms-values-and-addresses)
6. [Floating-point formats](#6-floating-point-formats)
7. [Parameterized types and Tensor](#7-parameterized-types-and-tensor)
8. [Unknown dimension notations](#8-unknown-dimension-notations)
9. [Built-in properties](#9-built-in-properties)
10. [Special values](#10-special-values)
11. [Initialization and default values](#11-initialization-and-default-values)
12. [Type invariants](#12-type-invariants)

---

## 1. Principles of the type system

A type is a set of values and a set of operations defined over them. A type
answers three questions: which values are allowed, which operations apply, and
which invariants hold for every value of the type.

The principles are shared by Sierp and Sierp-T; the base sets differ:

- **Sierp (binary):** `bit`, `byte`, `int`, `long`, `u8`–`u64`, and the
  floating-point formats (`f32`, `f64`, `posit`, `takum`, `decimal`, `fixed<N>`).
- **Sierp-T (ternary):** `trit`, `trit3`, `tryte`, `nyte`, `word`, `word2`,
  `word3`, and the floating-point formats (`tekum`, `decimal`, `fixed<N>`).

Composite types (strings, slices, arrays, pointers, parameterized structs) share
one construction; only the element types differ.

**Sizes are fixed by the language, not the architecture.** `int` is 32 bits,
`long` is 64 bits, `word` is 27 trits, `f32` is IEEE 754 binary32 — on any
target architecture. This follows from the separation of language and
architecture ([00, § 2](00-principles.md#2-the-paradigm)): a compiler for a
specific architecture generates the code, but type sizes are the same everywhere.
A compiler that cannot represent `int` in 32 bits (say, on an 8-bit
microcontroller) is an incomplete compiler for that architecture — a state of
the compiler, not of the language.

**The language does not fix byte/trit order.** The order is determined by the
architecture (S-32, S-T-27 — big-endian; x86-64, ARM64 — little-endian for
binary). A programmer who cares about byte order (protocols, files, FFI) states
it explicitly — via `#[repr(C, packed)]` or manual serialization. The language
neither hides byte order nor "fixes" it.

**There is no `bool`.** The result of comparisons and logical operations is a
`bit` (Sierp) or a `trit` (Sierp-T). A separate `bool` would be a wrapper over a
number that adds nothing: `bit` is already the logical type, `trit` is already
the ternary logical type ([00, § 2](00-principles.md#2-the-paradigm)).

Types fall into: primitives (§ 2, § 3), composites (§ 4), flexible forms (§ 5),
floating-point formats (§ 6), parameterized types (§ 7).

## 2. Primitive types of Sierp

### 2.1. Signed integers

| Type | Size | Range | Notes |
|---|---|---|---|
| `bit` | 1 bit | 0…1 | binary value; the logical type; primary |
| `byte` | 8 bits | −128…+127 | signed; primary |
| `int` | 32 bits | −2 147 483 648…+2 147 483 647 | primary |
| `long` | 64 bits | −9.2×10¹⁸…+9.2×10¹⁸ | primary |

`bit` is not signed: a sign makes no sense for one bit; it is the binary value
0/1. A `long` literal carries the suffix `L` or `l`: `42L`, `0x1FL`, `0b101L`.
Without a suffix it is `int`. Both suffixes are allowed.

### 2.2. Unsigned integers

| Type | Size | Range |
|---|---|---|
| `u8` | 8 bits | 0…255 |
| `u16` | 16 bits | 0…65 535 |
| `u32` | 32 bits | 0…4 294 967 295 |
| `u64` | 64 bits | 0…1.8×10¹⁹ |

Four primary signed and four unsigned types — the primitive set of Sierp.

### 2.3. Comparisons yield `bit`

The result of `==`, `!=`, `<`, `>`, `<=`, `>=` is a `bit` (0/1). The result of
logical `and`, `or`, `not` is a `bit` as well.

### 2.4. Invariants

Every value of `bit` is 0 or 1; every value of `byte` lies in −128…+127; and so
on for each type. These are not runtime checks (the language inserts no range
checks) — they are mathematical boundaries: a value of a type is always within
its range, because a type is a set of values. Arithmetic with overflow yields a
value within the range (wrapping — [section 02](02-syntax.md)), but that value
still belongs to the type; the invariant is not violated.

## 3. Primitive types of Sierp-T

### 3.1. Base ternary types

| Type | Size | Range | Notes |
|---|---|---|---|
| `trit` | 1 trit | −1, 0, +1 | the logical type |
| `trit3` | 3 trits | −13…+13 | |
| `tryte` | 6 trits | −364…+364 | |
| `nyte` | 9 trits | −9841…+9841 | minimal addressable unit |
| `word` | 27 trits | ±3.8×10¹² | the primary computational unit of Sierp-T-27 |
| `word2` | 54 trits | ±(3.8×10¹²)² | |
| `word3` | 81 trits | ±1.5×10³⁸ | |

### 3.2. Comparisons yield `trit`

The logical type of Sierp-T is `trit`. The result of comparisons and of ternary
operations (`TMIN`, `TMAX`, `TINV`, `SUM3`, `TSEL`) is a `trit` (−1/0/+1).
There is no separate `bool`.

### 3.3. Invariants

Every value of `trit` is −1, 0, or +1; every value of `trit3` lies in −13…+13;
and so on for each type. Arithmetic with overflow yields a value within the
range (wrapping modulo — [section 02](02-syntax.md)): it is a value of the type,
not an "out of range" event.

The sizes (1, 3, 6, 9, 27, 54, 81 trits) are fixed by the language, on any
target architecture. A compiler that cannot represent `word` in 27 trits (say,
on a binary architecture without emulation) is an incomplete compiler for that
architecture — a state of the compiler, not of the language.

## 4. Composite types

Composite types are built from primitives and from other composites. The
construction is shared by Sierp and Sierp-T; only element types differ.

### 4.1. `str<T>` — string

`str<T>` is a slice of text; a fat pointer `(ptr, len)`. The parameter `T` is
`u8` only; `str<u8>` is a string of unsigned bytes (UTF-8); bare `str` means
`str<u8>`.

`str<byte>`, `str<int>`, `str<long>`, any `T ≠ u8` is a compile error (`S`).
Reason: UTF-8 is a sequence of unsigned bytes 0–255. The signed `byte`
(−128…127) represents the byte 200 as −56 — a mathematically wrong
representation of UTF-8. The element type of a string must reflect the nature
of UTF-8: unsigned bytes.

Consequences:

- `s[i]` → `u8`. The comparison `s[i] == 200` works; the comparison
  `s[i] == −56` is a compile error (`S`): `u8` and signed values do not mix.
- `s.bytes()` → `u8[]` — the same bytes, a view, not a copy.
- `for c in s` iterates over bytes (`u8`). For characters —
  `std::string::chars(s)`.

A string does not own memory (it is a slice). Ownership belongs to whatever
created the string: a literal lives in static memory; `+` builds in the arena
([section 03](03-memory.md)); an explicit `alloc` — on the heap.

`s[a:b]` is a **copy**, not a view. Unlike `T[]` (a view) and Tensor (a view),
a slice of a string copies the data into the arena. This is deliberate: `str`
is small data, a copy is safe (no dangling pointers after `arena_reset`). The
cost of `s[a:b]` is O(len) time and O(len) arena memory. For a byte view of a
string — `s.bytes()[a:b]` (`u8[]`, not `str`).

Invariants. Every value of `str<u8>` is valid UTF-8 (an invariant maintained by
the language: literals are valid; `u8[] as str` checks UTF-8, `R` if invalid).
Length is arbitrary, including 0. The data is not owned. `ptr` may be null only
when `len = 0`; otherwise `ptr` points to valid data alive until the end of the
allocation region (stack — until return, arena — until `arena_reset`, static —
always, heap — until `free`).

### 4.2. `T[]` — slice

`T[]` is a slice of elements of type `T`; a pair `(ptr, len)`; it does not own
memory.

A slice is a view onto an array or a part of an array (on the stack, the heap,
or in an arena). A change through a slice is visible in every slice and in the
original array that look at the same data. The programmer knows this — the
semantics is explicit.

`t[a:b]` on a slice is a view (not a copy). On `str` it is a copy (§ 4.1); on
Tensor it is a view (§ 7.5). Different behavior under one syntax is a
deliberate choice: `T[]` is shared access to data without ownership (a copy
would be expensive for large data); `str` is small data, a copy is safe; Tensor
is large data, a view is efficient.

Invariants. Every value of `T[]` is a pair `(ptr, len)`, where `len` is a
non-negative integer (Sierp) or a non-negative ternary value (Sierp-T). `ptr`
may be null only when `len = 0`; otherwise `ptr` points to `len` elements of
type `T`, alive until the end of the allocation region.

### 4.3. `T[N]` — array

`T[N]` is a fixed-size array: `N` elements of type `T`; it owns memory.

`N` is an integer constant expression known at compile time (a literal, a
constant, arithmetic over them). `N = 0` is a valid type (0 elements).

An array is a value: on assignment it is copied in full (all `N` elements); on
passing to a function it is copied in full (unless passed as `&T[]` or
`&T[N]`). This is expensive for large arrays; for large data use a slice `T[]`
or a pointer `&T`.

Invariants. Every value of `T[N]` is exactly `N` elements of type `T`, each
within its own invariant (§ 12).

### 4.4. Compatibility `T[N]` ↔ `T[]`

- `T[N]` → `T[]` — automatic (array to slice, lossless: the slice sees the same
  data). This is a safe widening: the array owns memory, the slice does not;
  moving from ownership to non-ownership loses nothing.
- `T[]` → `T[N]` — only through an explicit cast `x as T[N]` with a length
  check. If the slice length is not `N`, a runtime error (`R`) occurs. An
  implicit narrowing could lose data (if the slice is longer) or create an
  illusion (if shorter) — hence explicit only, with a check.
- `T[] as T[0]` is allowed if the slice length is 0; otherwise `R`. `T[0]` is a
  valid type (0 elements).

### 4.5. Pointers `&T` and `&mut T`

`&T` is a pointer to `T`; `&mut T` is a mutable pointer and requires the
variable to be declared `let mut`:

```
let mut x: int = 0
let p: &mut int = &mut x
```

A pointer does not own memory. Its lifetime runs until the end of the
allocation region (stack — until return, heap — until `free`, arena — until
`arena_reset`, static — always). The programmer is responsible for not
dereferencing past the end of life (there is no borrow checker —
[00, § 2](00-principles.md#2-the-paradigm)).

`&T` and `&mut T` may be null. Dereferencing a null pointer is a runtime error
(`R`). The check before dereferencing is the programmer's choice; the language
inserts a check only at dereferencing.

**The single-`&mut` rule.** While a `&mut T` to an object exists, there must be
no other `&T` or `&mut T` to the same object. This is a programmer's rule, not
a compiler rule: there is no borrow checker. A violation is a data race,
tearing, UB; the programmer's responsibility ([section 04](04-errors.md)).

`&dyn I` is a pointer to an interface (a fat pointer: `ptr` to data + `ptr` to
the vtable). It may be null; calling a method through null is `R`.

## 5. Flexible forms: values and addresses

Flexible forms extend the principle "type = width". For values — the width of
the value (everywhere). For addresses — the width of the address (only on
architectures with variable-width addresses). These are different things; do
not confuse them.

### 5.1. Flexible value forms

- Binary: `bitN` = N bits; `byteN` = N×8 bits; `intN` = N×32 bits; `longN` =
  N×64 bits; `uN` = N unsigned bits.
- Ternary: `tritN` = N trits; `tryteN` = N×6 trits; `nyteN` = N×9 trits;
  `wordN` = N×27 trits.

Composition via `+`: `int+byte` = 40 bits; `nyte+trit3` = 12 trits. Composition
is the sum of widths; Sema computes it at compile time.

Flexible value forms are part of the language, on a par with `bit`, `byte`,
`int`, `long`, `u8`–`u64`, `trit`–`word3`. A particular compiler may not
implement them — a state of the compiler, not of the language.

Applicability: on any architecture the value width is either present in
registers, or composed, or held in memory. Applicable everywhere — unlike
`addrN`.

Invariants. Every value of `intN` lies in the range of an N×32-bit signed
integer; `tritN` is N trits in the range ±(3^N − 1)/2. Concrete ranges follow
from the arithmetic over the base types (§ 2, § 3).

### 5.2. Flexible address forms (`addrN`)

`addrN` is an address N bits wide (in Sierp) or N trits wide (in Sierp-T).
Composition via `+`: `addr3+addr6` = 9.

**Applicability.** `addrN` applies only to architectures with variable-width
addresses (S-32 VM, S-T-27). On architectures with a fixed address width
(x86_64, ARM64, RISC-V — 64 bits), the flexible address form has no subject
matter. An attempt to use `addrN` is a compile error (`A`) with the note
"addrN is not supported on this architecture". The language declares `addrN`
as a construct, but it applies only where the architecture supports
variable-width addresses.

**The limit.** An address in an architecture ranges from a single trit/bit up
to the word size, inclusive, and may be composite. In a 9-trit architecture
the address is ≥ 9 trits; in a 27-trit one — ≥ 27 trits. Beyond the limit an
address cannot physically exist. Below — freely: in a 27-trit architecture the
address may be a `trit` (1), a `tryte` (6), a `nyte` (9), a `word` (27),
composite (`addr3+addr6` = 9, `addr9+addr9` = 18) — up to 27 inclusive. Below
the word size is physically allowed if the program fits in the smaller range.

**How `addrN` differs from `intN`.** `intN` is an integer N bits (or trits)
wide: for any N it is either a register (8/16/32/64), a combination
(128 = two 64s), or memory (arbitrary width); applicable everywhere. `addrN`
is the address width; the address width is fixed by the architecture (x86_64 —
64, S-32 VM — 32 bits, S-T-27 — 27 trits). A flexible address width exists only
where the architecture supports it.

**The general rule.** The language declares the construct; whether the
construct applies on a given architecture is a matter of the implementation
for that architecture, not of the language. The language is general; the
architecture is concrete. What does not apply on an architecture is not
introduced into the implementation for it, even if declared in the language.

## 6. Floating-point formats

### 6.1. The general principle

The language has no built-in default "float". Instead of one `float`, there are
several formats for different purposes, so that precision, determinism, and
range are not mixed. IEEE 754 (`f32` = binary32, `f64` = binary64) is one
format among equals: neither "primary" nor "second-class". The language
provides formats; the programmer chooses.

### 6.2. Formats of Sierp (binary)

- **`f32`** — IEEE 754 binary32. Fast on x86_64 (SSE); nondeterminism, NaN,
  −0.0. The literal `0.0` defaults to `f32`.
- **`f64`** — IEEE 754 binary64. The same, more precision. Suffix literal
  `0.0f64`.
- **`posit`** — general-purpose arithmetic. A wider dynamic range, higher
  precision near 1, bit-identical results across systems, simpler exceptions
  (NaR only).
- **`takum`** — logarithmic precision, better for large widths. At 64 bits
  `takum64` surpasses IEEE 754 by about half an order and `posit64` by two
  orders in the largest consecutive integer; at 32 bits `takum32` and `float32`
  are equivalent, `posit32` trails.
- **`decimal`** — decimal floating point for finance: `0.1 + 0.2 = 0.3`
  exactly, without binary representation errors.
- **`fixed<N>`** — fixed point with N fractional digits. Determinism; for
  money, units of measurement, protocols, embedded systems without an FPU.

### 6.3. Formats of Sierp-T (ternary)

- **`tekum`** — ternary tapered precision. Truncation = rounding, no carries —
  this removes the main problem of binary floats (double rounding, cascading
  carries). Negation = trit inversion (the sign is built in). Supports ∞ and
  NaR — unlike posit/takum.
- **`decimal`** — for finance, the same `finance::Decimal`.
- **`fixed<N>`** — fixed point, as in Sierp.

### 6.4. Operation semantics: `f32` and `f64`

`f32`/`f64` follow IEEE 754 fully, without exceptions or "simplifications":

- addition, subtraction, multiplication, division — per IEEE 754;
- default rounding — round-to-nearest, ties-to-even;
- NaN — the result of operations with NaN, 0/0, ∞−∞, ∞×0, sqrt(−1); comparisons
  with NaN are false (except `!=`, which is true); NaN ≠ NaN;
- −0.0 exists, compares equal to `0.0`, but yields −∞ for `1.0/−0.0`;
- ∞ — the result of overflow or division by `0.0` (with a nonzero numerator);
  −∞ — likewise;
- subnormal numbers are supported, not "flushed to zero";
- the order of operations is not fixed by the language (`a + b + c` may be
  `(a+b)+c` or `a+(b+c)` depending on the backend) — this is precisely the
  nondeterminism of `f32`/`f64`.

The exact semantics is the IEEE 754 standard. The language does not redefine
it. A programmer who chooses `f32`/`f64` chooses IEEE 754 with all of its
properties.

### 6.5. Operation semantics: `posit`

`posit` follows the Posit standard:

- determinism — bit-identical results across systems;
- NaR (Not a Result) — the only exception; comparisons with NaR are false
  (except `!=`); NaR ≠ NaR; an analog of NaN, but a single one;
- rounding — round-to-nearest, deterministic;
- a wider dynamic range than IEEE 754 of the same width, due to the variable
  exponent; higher precision near 1;
- overflow/underflow is not "∞/0" but saturation at maxpos/minpos (or NaR for
  certain operations).

The exact semantics is the Posit standard. The language provides the format;
the implementation (emulation or hardware) follows the standard.

### 6.6. Operation semantics: `takum`

`takum` follows the Takum standard (the continuation of posit): determinism
(bit-identical results), the single exception NaR, logarithmic precision
(better for large widths), deterministic rounding, saturation on overflow.
Operation semantics — per the Takum standard; the language does not redefine
it.

### 6.7. Operation semantics: `decimal`

`decimal` is decimal floating point:

- decimal representation: `0.1` is stored as `0.1`, not as the nearest binary
  value;
- `0.1 + 0.2 = 0.3` exactly;
- default rounding — round-half-to-even (banker's rounding), as in finance;
- fixed precision (the number of significant decimal digits), set by a
  parameter or format;
- overflow/underflow — saturation or an error (per format).

The exact semantics is the IEEE 754-2008 decimal standard (or an equivalent).

### 6.8. Operation semantics: `fixed<N>`

`fixed<N>` is fixed point: the value is stored as an integer scaled by 2^N (by
default; 10^N is under consideration by implementations; the default is 2^N
for speed).

- addition and subtraction — as integers (the same shift);
- multiplication — integer multiplication, then a right shift by N (rounding
  to nearest, ties-to-even);
- division — a left shift by N, then integer division;
- overflow — wrapping (as with integers) by default; saturation — only with an
  explicit `float → fixed` cast.

### 6.9. Operation semantics: `tekum`

`tekum` (Sierp-T) is ternary tapered precision:

- truncation = rounding, no carries;
- determinism — bit-identical results;
- overflow/underflow — saturation at ∞ or zero (per the tekum standard);
- ∞ and NaR are supported.

The exact semantics is the tekum standard. The implementation (emulation over
ternary arithmetic) follows the standard.

### 6.10. Mixing formats

**Within a kind — allowed.** `f32 + f64` → `f64` (both binary); `decimal +
decimal` → `decimal`; `fixed<N> + fixed<N>` → `fixed<N>` (with the same shift).
Within a kind the difference is only precision; mixing hides no semantics.

**Across kinds — forbidden.** `f32 + posit` is an error (different semantics:
IEEE is nondeterministic, posit is deterministic); `f32 + decimal` is an error
(binary versus decimal); `f32 + fixed<2>` is an error (floating versus fixed);
`fixed<2> + fixed<3>` is an error (different shifts). An explicit cast is
required: `(x as f64) + y`, `(x as decimal) + y`.

Why: across kinds the semantics differ — silently mixing them hides the
difference. The rule agrees with integers: mixing signed and unsigned of the
same size is likewise an error, with an explicit cast required.

### 6.11. Literals

`0.0` defaults to `f32`. Other formats take suffixes: `0.0f64`, `0.0posit`,
`0.0takum`, `0.0dec`, `0.0fixed<2>`, `0.0tekum` (Sierp-T). Explicitness: the
programmer sees which format is in play.

### 6.12. Casts between formats

- `f32 → f64` — implicit (a safe widening, lossless).
- `f64 → f32` — only `as` (may lose precision).
- `f32`/`f64` ↔ `posit`/`takum`/`decimal`/`fixed<N>` — only `as`.
- `tekum` ↔ `trit`…`word` — only `as` (Sierp-T).
- `posit`/`takum` ↔ `tekum` — forbidden: different number systems (binary and
  ternary). Only through an intermediate integer, if needed.
- `float → int` (`as`): truncation toward zero; NaN → 0 (not an error;
  consistent with C; the alternative — a runtime error — was rejected for
  simplicity and compatibility); ∞ → max/min (saturation). `int → f32`:
  round-to-nearest, precision loss possible for large values.
- `float → fixed<N>` (`as`): multiplication by 2^N and rounding; range loss —
  saturation (to max/min); NaN → 0; ∞ → max/min.

### 6.13. Format summary

| Format | Determinism | NaN/NaR | Literal |
|---|---|---|---|
| `f32` | no (operation order) | NaN; −0.0 | `0.0` |
| `f64` | no | NaN; −0.0 | `0.0f64` |
| `posit` | yes | NaR (one); no −0.0 | `0.0posit` |
| `takum` | yes | NaR | `0.0takum` |
| `decimal` | yes | no NaN/NaR | `0.0dec` |
| `fixed<N>` | yes | no NaN/NaR | `0.0fixed<N>` |
| `tekum` | yes | ∞ and NaR | `0.0tekum` |

**Status.** `fixed<N>` and `decimal` are introduced immediately; `posit`,
`takum`, and `tekum` — gradually. The language declares all formats;
emulation and implementation are the compilers' business.

## 7. Parameterized types and Tensor

### 7.1. Declaration

Parameterized types are a language construct:

```
struct Tensor<T, N: int, M: int> {
    data: &T,
    shape: (int, int),
}
```

`T` is a type parameter (`f32`, `f64`, `fixed<N>`, `decimal`, a user type).
`N`, `M` are dimension parameters: integer constants known at compile time, or
unknown-dimension notations (`?`, `s?`, `i?`, `c?` — § 8). Constant expressions
over the parameters are allowed: `N * M`, `N + 1`, `2 * N`, `N − M`. Sema (the
semantic-analysis phase) computes them at compile time; if a parameter is
unknown (`?`/`s?`/`i?`/`c?`), the result is unknown.

Tensor is **not a built-in type but a parameterized struct**: `T` is the
element type, `N`, `M` are dimensions. Shorthand: `Tensor[N, M]` =
`Tensor[f32, N, M]` (the default element type is `f32`; always `f32`; for
`f64`, write `Tensor[f64, N, M]` explicitly). `Tensor` without parameters is
an error.

Other parameterized structs use the same construction:
`Matrix<T, N: int, M: int>`, `Vector<T, N: int>`.

### 7.2. Passing and ownership

Tensor is a struct with a pointer to data (`data: &T`) and a shape
`shape: (N, M)`. It is passed by value — a copy of the descriptor (`ptr` +
`shape`), not of the data. For neural networks (where tensors are large) this
is efficient: passing a tensor copies two or three words, not an array.

Ownership. The Tensor owns its data (through the pointer); freeing is
`tensor_free` / `mem_free` (GPU) ([section 03](03-memory.md)). A copy of a
Tensor is a copy of the descriptor, not of the data: two Tensors point to the
same data. The programmer knows: a change through one is visible in the other.
Explicitly.

Alignment. Tensor data is aligned to the size of `T` (`f32` — 4 bytes, `f64` —
8 bytes, `fixed<N>` — by the base integer size, `decimal` — by its own
representation). Sema checks that casting `&T` to a pointer to a tensor element
does not break alignment.

### 7.3. `#[repr(C)]` for Tensor

`#[repr(C)]` is placed on a concrete instance (`Tensor[f32, 2, 3]`) or on the
declaration `Tensor<T, N, M>` (applying to all instances). Both forms are
allowed.

- On an instance: only that instance is laid out per the C ABI (fields in
  declaration order, C alignment). Other instances use the default layout
  (not guaranteed).
- On the declaration: all instances follow the C ABI. Useful when all instances
  pass through FFI.
- A conflict (the attribute on both the declaration and an instance) is a
  compile error (`S`): ambiguity; the programmer picks one place.

Without `#[repr(C)]` the default layout of a Tensor is not guaranteed — as for
any struct.

### 7.4. Interaction with language constructs

- **`let` / `let mut`.** `let a: Tensor[2, 3] = ...`; `let mut a: Tensor[2, 3]`
  is mutable (`a[0, 0] = 5` is allowed).
- **Functions.** Parameters and return values may be Tensors:
  `func f(a: Tensor[2, 3], b: Tensor[3, 4]) -> Tensor[2, 4]`. Parameterized
  functions: `func f<T>(x: T) -> T`; parameter constraints: `func f<T: Add>(x: T)`;
  inference: `f(5)` — `T` is inferred from the argument.
- **Structs.** Nested parameterized structs:
  `struct Layer<T, N: int> { w: Tensor<T, N, N>, b: Tensor<T, N, 1> }` — the
  parameters of `Layer` flow into `Tensor`; Sema checks that `T`, `N` are
  parameters of `Layer`.
- **`impl`.** Methods on Tensor: `impl Tensor<T, N: int, M: int> { ... }` — for
  all instances; `impl Tensor[f32, 2, 3]` — for that instance only. Both are
  allowed. A conflict between a general `impl` and an instance `impl` is an
  error (`S`).
- **Operator overloading.** `impl Add` / `Sub` / `Mul` / `Div` for Tensor — the
  elementwise `+`, `−`, `*`, `/`; `impl MatMul` — `@`; `impl PartialEq` —
  `==`, `!=`; `impl Index` — indexing.

### 7.5. Slices, indexing, shapes

- `t[a:b]` is a slice of a Tensor (a **view**); `t.copy(a:b)` is a **copy**.
  For `T[N]` and `str` — a copy. One syntax `x[a:b]`, semantics by type (a
  deliberate choice; see § 4.1, § 4.2).
- `t[i, j]` is an element (type `T`); `t[i, j] = 5` is an assignment (requires
  `let mut`).
- `t[i]` is a slice along the first axis (a view, like `t[i:i+1]`); for a
  one-dimensional `Tensor[N]` — an element.
- Result shapes: for `Tensor[2, 3]` — `t[i]` yields `Tensor[3]` (the dimension
  is dropped), `t[i:i+1]` yields `Tensor[1, 3]` (the dimension is kept) — as in
  NumPy/PyTorch; `t[a:b]` yields `Tensor[b − a, 3]`; `t[a:b, c:d]` yields
  `Tensor[b − a, d − c]`. For a one-dimensional `Tensor[N]`: `t[i]` is an
  element (`T`), `t[i:i+1]` is `Tensor[1]`.
- `t[a:b]` with `a > b` — an empty slice (`len = 0`), not an error: an empty
  slice is safe, the program does not crash; consistent with `for i in a..b`
  (zero iterations when `a > b`). The alternative (an error) was rejected: a
  slice is not an operation that can "break" anything.
- The cost of `t.copy(a:b)` is O(len) of time and memory. For frequent Tensor
  slices — use a view (`t[a:b]`) or `arena_reset` if copies accumulate.

### 7.6. Operations

Built-in (the language knows): `+`, `−`, `*`, `/` — elementwise (through
impls); `@` — matmul (through `impl MatMul`); `==`, `!=` — elementwise (through
`impl PartialEq`); `t[i, j]`, `t[i, j] = v` — indexing; `t[a:b]`,
`t.copy(a:b)` — slices; `t.shape`, `t.ndim` — built-in properties (§ 9).

Autodiff methods (`t.backward()`, `t.grad()`, `t.graph_dump()`) are not Tensor
operations but functions of `std::nn`. The Tensor is a parameterized struct (a
type); autodiff is a mechanism of `std::nn`. Different kinds: a type and a
mechanism.

### 7.7. Shape checking in Sema

`impl MatMul`: the inner dimensions match (`M` of the first = `N` of the
second); the result is `Tensor[T, N, M2]`; checked statically. `impl Add`: the
shapes match (`N`, `M` equal); the result has the same shape. Operands of `@`
have the same element type `T`: `Tensor[f32, 2, 3] @ Tensor[f32, 3, 4]` →
`Tensor[f32, 2, 4]` (ok); `Tensor[f32, 2, 3] @ Tensor[f64, 3, 4]` is an error
(different `T`); no coercion.

A dimension error is a compile error (`S`); the message states which dimensions
did not match and in which expression.

### 7.8. Autodiff — not here

Autodiff is a mechanism of `std::nn`, not a language construct and not a type:
its semantics (the graph, forward/backward passes, accumulation), API, and
errors live in the standard library document. The Tensor does not "know" about
autodiff; autodiff works with the Tensor through `std::nn`.

### 7.9. Tensor invariants

`Tensor[T, N, M]` is a descriptor (`data`, `shape`); `data` points to N×M
elements of type `T` (or null, if N = 0 or M = 0); `shape = (N, M)`. The shape
is part of the type: `Tensor[2, 3]` and `Tensor[3, 2]` are different types even
when the element count matches (6). The data is aligned to the size of `T`.

`null` for a Tensor is a compile error (`S`): there is no "null tensor"; for
"absent" — `Option<Tensor>` (when available) or a separate flag. The empty
tensor is `Tensor[0, 0]` (§ 10.3).

## 8. Unknown dimension notations

Four notations for an unknown Tensor dimension:

- **`?`** — do not check. The dimension is unknown at compile time; Sema does
  not check it; the programmer owns correctness.
- **`s?`** — a link (symbolic). The dimension is a named symbolic variable.
  Sema does not know the value (it is unknown until runtime) but checks name
  consistency: `s?N` in one place equals `s?N` in another.
- **`i?`** — infer. The dimension is inferred from the context (the right-hand
  side of a `let`, function arguments), then checked.
- **`c?`** — a constraint. A dimension with a condition: `c?(N > 0)` — N is
  greater than zero. Sema checks the condition (if N is known) or the relation
  to the condition (if N is symbolic).

Syntax: `?` — a single symbol; `s?N`, `s?batch` — `s?` + a name; `i?` — a
single symbol (no name — inferred from the context); `c?(condition)` — `c?` +
a condition in parentheses (`N > 0`, `N != 0`, `N % 2 == 0`).

```
Tensor[?, 3]               // first dimension unknown, unchecked
Tensor[s?batch, 128]       // first — symbolic batch, links checked
Tensor[i?, 3]              // first — inferred from context
Tensor[c?(N > 0), 3]       // first — N, checked N > 0
matmul(Tensor[s?N, 3], Tensor[3, s?M]) -> Tensor[s?N, s?M]
```

Edge cases of `i?`. `let t: Tensor[i?, 3] = some_tensor_4x3` → `i?` = 4 (from
the right-hand side), then the check — ok. `let t: Tensor[4, 3] =
some_tensor_2x3` → a compile error (`S`): 4 ≠ 2. `i?` does not "rescue" from a
mismatch — it is inferred and checked.

Invariants. `?` imposes no constraints. `s?N` — all occurrences of `s?N` in one
expression/scope have one value. `i?` — after inference it has a concrete
value, checked against the context. `c?(cond)` — the condition holds for the
dimension value (checked if the value is known; otherwise the condition is
linked to the symbolic dimension).

## 9. Built-in properties

A built-in property is a property of a type that Sema knows specially: it is
computed from the type, not stored in memory. The syntax is field-like:
`x.name`. Not a method: `t.shape()` is an error.

For Tensor:

- `t.shape` — `int[]`: the dimensions of the type. Computed on access (Sema
  knows `N`, `M` and builds a temporary array); not stored in the struct.
- `t.ndim` — the number of Tensor dimensions, always equal to the number of
  dimension parameters in the type: `Tensor[N]` → 1; `Tensor[N, M]` → 2. This
  holds for any combination of concrete and unknown dimensions: `Tensor[?]` →
  1; `Tensor[?, ?]` → 2; `Tensor[s?N, ?]` → 2; `Tensor[i?, c?(N > 0)]` → 2. The
  dimension count is determined by the number of type parameters, not by their
  values.

The same construction for the other types: `s.len` (`int`) — for `str`;
`a.size` (`int`) — for `T[N]`; `a.len` (`int`) — for `T[]`.

Invariants. `t.shape` is an array of length `t.ndim`, whose elements are the
dimensions of the type (numbers, if known; for `?` — an "unknown" marker; for
`s?`/`i?`/`c?` — the corresponding values). `t.ndim` is a positive integer.
`s.len` is a non-negative integer (the string length in bytes). `a.size` is `N`
(known from the type). `a.len` is a non-negative integer (the slice length).

## 10. Special values

### 10.1. `null`

`null` is the zero value / null pointer. One rule for all kinds:

- for numeric types (`int`, `long`, `u8`–`u64`, `byte`, `bit`, `fixed<N>`,
  `decimal`, `trit`–`word3`, `tekum`) — 0;
- for pointers (`&T`, `&mut T`) — the null pointer;
- for slices (`str`, `T[]`) — the empty slice (`ptr = 0`, `len = 0`);
- for Tensor — a compile error (`S`): there is no "null tensor"; the empty
  tensor is `Tensor[0, 0]` (§ 10.3), not `null`;
- for structs/enums — a compile error (`S`): there is no "null struct".

`null` for `bit` = 0 = false. Consistent with `true` → 1, `false` → 0: `bit` is
a number; 0 is both "zero" and "false" — the same thing. There is no separate
rule for `bit`: it follows the general numeric rule. A special case for `bit`
would create a hidden rule — it was rejected.

`null` is an explicit literal, not a default value: `let x: int = null` is
valid (x = 0); `let x: int` is an error (`S`) (§ 11).

### 10.2. `true` and `false`

`true`/`false` are sugar over a number (there is no `bool` type): `true` → 1,
`false` → 0. They are literals, not a type. For `bit` — 1/0; for `int` — 1/0;
for a Tensor — an error (`S`): there is no "true tensor"; for structs/enums —
an error (`S`).

### 10.3. The empty tensor `Tensor[0, 0]`

`Tensor[0, 0]` is a valid empty tensor: `data = null`, `shape = (0, 0)`, 0
elements. It is not an "absent tensor" (`null` for a Tensor is an error) but an
"empty" one (0 elements). Different things: "empty" (0 elements) and "absent"
(`null`) — like `Vec::new()` versus `Option<Vec>` in Rust.

Operations on the empty tensor:

- reading `t[i]` — `R` (index out of bounds); writing `t[i] = v` — `R`;
- `t.shape` — `(0, 0)`; `t.ndim` — 2;
- matmul with an empty tensor — a compile error (`S`): shapes do not match
  (`M` of the first = 0 ≠ `N` of the second, unless N = 0);
- `+`, `−`, `*` with an empty tensor — if the shapes match, the result is
  `(0, 0)`; if they do not — `S`;
- `t.copy()` — a copy of the descriptor (`data = null`, `shape = (0, 0)`).

Invariants. `data = null`; `shape = (0, 0)`; 0 elements. No element-wise
operation applies (indexing is `R`).

## 11. Initialization and default values

**The general principle: there are no default values.** Everything created is
created with an explicit value. Why: transparency (an uninitialized value is a
hidden "something" visible only after reading) and trust (the language does not
decide for the programmer what the "correct" initial value is).

- `let x: int` is an error (`S`): a variable is initialized at declaration;
  `let x: int = 0` is valid.
- Struct fields have no defaults: `Point { x: 1 }` is an error (`S`) (not all
  fields initialized); if a "default field" is needed — write it explicitly:
  `Point { x: 1, y: 0 }`.
- An array has all elements set: `let a: int[10] = [0; 10]` (a repetition
  construct, if introduced; otherwise an explicit list).
- `alloc` does not initialize memory. Reading uninitialized memory is UB
  (not caught; the programmer's responsibility); initialization is explicit
  (`std::memory::set` or assignment). Why: the programmer sees that initialization is
  their job; the language does not spend time zeroing what the programmer will
  overwrite anyway; consistent with `malloc` in C.

## 12. Type invariants

### 12.0. Two kinds of statements

This section contains two kinds of statements, and they must not be confused.
The first is what the language **guarantees**: the mathematical boundaries of
types, the validity of representations. The second is **programmer's rules**:
the language does not check them (the check is expensive) but names them
explicitly. The boundary is drawn by the cost of the check, not by the severity
of the error: cheap checks belong to the language (an `R` error), expensive
ones to the programmer (UB). Details — [section 04](04-errors.md).

If a statement is not marked "a programmer's rule", it is guaranteed by the
language.

### 12.1. Primitives

`bit` — 0 or 1; `byte` — −128…+127; `int` — −2 147 483 648…+2 147 483 647;
`long` — ±9.2×10¹⁸; `u8` — 0…255; `u16` — 0…65 535; `u32` — 0…4 294 967 295;
`u64` — 0…1.8×10¹⁹. `trit` — −1, 0, +1; `trit3` — −13…+13; `tryte` — −364…+364;
`nyte` — −9841…+9841; `word` — ±3.8×10¹²; `word2` — ±(3.8×10¹²)²;
`word3` — ±1.5×10³⁸.

Arithmetic with overflow yields a value within the range (wrapping) — the
invariant is not violated.

### 12.2. Composites

- `str<u8>` — valid UTF-8; `ptr` is null only when `len = 0`; the data is alive
  until the end of the allocation region.
- `T[]` — a pair `(ptr, len)`; `ptr` is null only when `len = 0`; elements are
  values of type `T`, each within its own invariant.
- `T[N]` — exactly `N` elements of type `T`.
- `&T`, `&mut T` — a memory address or null; if not null, the address is valid
  and points to a value of type `T` alive until the end of the allocation
  region.
- The single-`&mut` rule is a **programmer's rule**, not a language invariant:
  the language does not check it (there is no borrow checker). A violation is a
  data race, tearing, UB — the programmer's responsibility.
- `&dyn I` — a fat pointer (`ptr` to data + `ptr` to the vtable); may be null;
  calling through null is `R`.

### 12.3. Flexible forms

`intN` lies in the range of an N×32-bit signed integer; `tritN` is N trits,
±(3^N − 1)/2; and so on for each form. `addrN` is an address N bits/trits wide,
within the architecture's range (N ≤ 32 for S-32; N ≤ 27 for S-T-27); on
architectures with a fixed address width, `addrN` does not exist (`A`).

### 12.4. Floating-point formats

**Guaranteed by the language:** a value conforms to the standard of its format —
IEEE 754 for `f32`/`f64`, the Posit standard for `posit`, the Takum standard
for `takum`, IEEE 754 decimal for `decimal`, the fixed-point rule for
`fixed<N>`, the tekum standard for `tekum`.

**Not guaranteed by the language:** cross-architecture determinism for
`f32`/`f64` (operation order, NaN, −0.0 are nondeterministic). For
`posit`/`takum`/`decimal`/`fixed<N>`/`tekum`, determinism is a property of the
format guaranteed by the format's standard, not by the language: the language
merely provides the format.

### 12.5. Tensor

`Tensor[T, N, M]` is a descriptor (`data`, `shape`); `data` points to N×M
elements of type `T` (or null, if N = 0 or M = 0); `shape = (N, M)`. The data
is aligned to the size of `T`. The shape is part of the type. `Tensor[0, 0]`
is empty (`data = null`, 0 elements). `null` for a Tensor is an error (`S`).

### 12.6. `null`

A value of type `T` obtained through `null`: 0 for numerics; the null pointer
for pointers; the empty slice for slices. For Tensor/struct/enum, `null` is not
a value (a compile error `S`).
```
