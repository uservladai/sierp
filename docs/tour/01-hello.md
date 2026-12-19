# A Tour of Sierp/Sierp-T

Short annotated examples. The tour shows what the language looks like and how
it thinks; the exact rules are in the
[specification](../spec/00-principles.md).

Every example runs identically in Sierp and Sierp-T except where the
difference is the point (the three-armed versus two-armed `if`, `trit` versus
`bit`): such examples are marked.

---

## Table of contents

1. [Hello, world](#1-hello-world)
2. [Variables](#2-variables)
3. [Types: bit versus trit](#3-types-bit-versus-trit)
4. [Functions](#4-functions)
5. [Control flow](#5-control-flow)
6. [Structs and methods](#6-structs-and-methods)
7. [Traits](#7-traits)
8. [Slices and strings](#8-slices-and-strings)
9. [Pointers and memory](#9-pointers-and-memory)
10. [Arenas](#10-arenas)
11. [Errors](#11-errors)
12. [Tensor](#12-tensor)
13. [Modules](#13-modules)

---

## 1. Hello, world

```
func main() -> int {
    std::io::print("Hello, world\n")
    return 0
}
```

`main` is the entry point for programs under an OS. For bare metal there is
`#[entry]` — see [the syntax spec](../spec/02-syntax.md#6-functions-parameters-entry-points).

## 2. Variables

```
let x: int = 42
let y = 42          // inferred: int
let mut z = 10      // mutable
z = z + 1
```

Immutability is the default; `mut` is explicit. A declaration without
initialization is a compile error: there are no default values.

## 3. Types: bit versus trit

There is no `bool`. A comparison returns a number:

```
// Sierp (binary)
let p: bit = a == b       // 0 or 1

// Sierp-T (ternary)
let p: trit = a <=> b     // −1, 0, or +1
```

`bit` is 1 bit, `trit` is 1 trit (−1/0/+1). In Sierp-T a comparison yields the
sign of the difference — the foundation of the three-armed `if` (§ 5).

## 4. Functions

```
func add(a: int, b: int) -> int {
    return a + b
}

func minmax(a: int, b: int) -> (int, int) {
    if a <= b { return (a, b) }
    return (b, a)
}

let (lo, hi) = minmax(3, 7)
```

Parameters and return types are always explicit. Tuples appear both in
returns and in unpacking.

Lambdas:

```
let inc = lambda (x): x + 1          // short form: an expression
let classify = lambda (n) -> str {   // full form: a block
    if n > 0 { return "pos" }
    if n < 0 { return "neg" }
    return "zero"
}
```

Recursion follows the rules of names: a `func` name is visible in its own
body; for a lambda — `let rec`:

```
let rec fact = lambda (n): if n <= 1 { 1 } else { n * fact(n - 1) }
```

## 5. Control flow

`if` is a statement, not an expression. In Sierp it is two-armed; in Sierp-T,
three-armed:

```
// Sierp: the condition is a bit
if x > 0 { sign = 1 } else { sign = -1 }

// Sierp-T: the condition is a trit; three arms are mandatory
if x {
    sign = 1     // x > 0
} else {
    sign = -1    // x < 0
} else {
    sign = 0     // x == 0
}
```

Three arms are not redundancy: a three-valued condition is three-valued all
the way down. A two-valued decision is written as an empty arm — an explicit
declaration of the decision.

Loops:

```
for i in 0..10 {           // a half-open range
    std::io::print(i)
}

while i < 10 { i = i + 1 }  // the condition is always a bit — even in Sierp-T

loop {                      // infinite; exit via return or break
    ...
}
```

`match` — by values, ranges, and enums:

```
match code {
    0 => { ok = true }
    1..5 => { ok = true }
    _ => { ok = false }
}
```

## 6. Structs and methods

```
struct Point { x: int, y: int }

let p = Point { x: 10, y: 20 }   // all fields explicitly — no defaults

impl Point {
    func manhattan(self) -> int {
        return abs(self.x) + abs(self.y)
    }
}

let d = p.manhattan()
```

Structs are passed by value. There is no inheritance; composition happens
through nested fields and traits. The memory layout is not guaranteed — FFI
requires `#[repr(C)]`.

## 7. Traits

```
trait Greet {
    func hello(self) -> str
}

impl Greet for Dog {
    func hello(self) -> str { "Woof" }
}
```

A type implements a trait explicitly, method by method. Static polymorphism
is `T: Greet` (monomorphization, zero cost); dynamic is `&dyn Greet` (a
vtable, the word `dyn` is mandatory). Dispatch is always visible in the code.

## 8. Slices and strings

```
let a = [1, 2, 3, 4, 5]       // an int[5] array, owns memory
let v: int[] = a              // a slice — a view, not a copy

let middle = v[1:4]           // a view over elements 1..3

let name: str = "Sierp"
let greeting = "Hello, " + name   // a copy in an arena (see § 10)

for b in name.bytes() {       // iterating over u8 — a string is bytes
    ...
}
```

`str` is UTF-8 bytes, the parameter is `u8` only: `s[i]` yields a `u8`,
unsigned. A slice of a string is a copy (strings are small); a slice of a
slice is a view (the data may be large).

## 9. Pointers and memory

```
let mut x: int = 42
let p: &int = &x          // an immutable pointer
let q: &mut int = &mut x  // mutable; requires mut
*q = 100                  // x is now 100

let buf: &byte = alloc(64)    // explicit allocation
free(buf)                     // explicit release
```

No garbage collector and no borrow checker: whoever allocates, frees. The
language inserts only cheap checks by default: dereferencing `null`, an
out-of-bounds access, division by zero — a runtime error (`R`), not
interceptable. Double free, use-after-free — undefined behavior: the
programmer's responsibility, named explicitly
([the errors spec](../spec/04-errors.md)).

The single-`&mut` rule: while a mutable pointer is alive, there must be no
other pointers to the object — a programmer's rule, unchecked by the language.

## 10. Arenas

An arena is a region with temporary ownership: the memory is freed all at
once, on reset.

```
arena_begin()
let greeting = "Hello, " + name     // the string lives in the arena
std::io::print(greeting)
arena_reset()                       // all arena memory is freed
```

Arenas suit workloads with many short-lived objects — parsing, string
concatenation, intermediate results. After `arena_reset`, dangling pointers
are UB: holding arena objects past a reset is not allowed.

## 11. Errors

An expected error is a return code; a program error is an `assert`;
unrecoverable — `R`; "cannot continue" — `exit`. There are no exceptions.

```
func safe_div(a: int, b: int) -> (int, bit) {
    if b == 0 {
        return (0, 0)       // an expected error — a return code
    }
    return (a / b, 1)
}

let (result, ok) = safe_div(x, y)
if !ok { ... }
```

`assert` is for invariants:

```
assert(list.len > 0)   // the algorithm above guarantees non-emptiness
```

`assert` cannot be disabled: it is written only where a violation is a
program error. If the outcome can be handled — that is a return code, not an
`assert`.

Cheap checks are inserted by the language automatically: division by zero,
bounds, `null` — the program stops with a message (`R`). Integer overflow is
not an error but defined behavior: the arithmetic yields a value within the
range.

## 12. Tensor

The Tensor is a parameterized struct: the element type and the dimensions are
part of the type. Shapes are checked at compile time.

```
let w = Tensor[f32, 784, 128]    // the shape (784, 128) is part of the type
let x = Tensor[f32, 128, 1]

let y: Tensor[f32, 784, 1] = w @ x    // Sema checks the shapes

let mut acc = Tensor[f32, 784, 1]
acc[0, 0] = 1.0                        // assignment requires let mut
```

The operators `+`, `−`, `*`, `@` go through traits (`Add`, `MatMul`); a shape
mismatch is a compile error, not a runtime one.

Unknown dimensions — four notations:

```
Tensor[?, 3]          // unchecked — the programmer owns it
Tensor[s?batch, 128]  // symbolic: all s?batch agree with each other
Tensor[i?, 3]         // inferred from the context, then checked
Tensor[c?(N > 0), 3]  // a constraint: N > 0
```

Autodiff is a mechanism of `std::nn`, not part of the type: the Tensor does
not "know" about the graph; [`std::nn`](../spec/) works with the Tensor. The
floating-point format is chosen explicitly: `f32` for speed, `fixed<N>` and
`decimal` for determinism, `tekum` — the ternary format of Sierp-T.

## 13. Modules

```
module utils {
    func add(a: int, b: int) -> int { return a + b }
}

import utils
import utils::{add}
import utils as u
```

Three namespaces: `std::` — the standard library (in the compiler), `lib::` —
third-party libraries (in the project's `libs/` folder), no prefix — the
project's modules. A circular import is a compile error.

---

## What next

- [Spec: principles](https://github.com/uservladai/sierp/blob/main/spec/00-principles.md) — the paradigm, limitations, the contract.
- [Spec: types](https://github.com/uservladai/sierp/blob/main/spec/01-types.md) — primitives, formats, the Tensor.
- [Spec: syntax](https://github.com/uservladai/sierp/blob/main/spec/02-syntax.md) — every construct of the language.
- [Spec: memory](https://github.com/uservladai/sierp/blob/main/spec/03-memory.md) — allocation, arenas, FFI.
- [Spec: errors](https://github.com/uservladai/sierp/blob/main/spec/04-errors.md) — the boundary between R and UB.
