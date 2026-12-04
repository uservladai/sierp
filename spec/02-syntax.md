# The Sierp/Sierp-T Syntax

**Specification, section 02.** This document defines the lexical structure,
syntax, and semantics of the language's constructs: variables, scopes,
constants, literals, functions, recursion, lambdas, control flow, structs,
traits, enums, pointers, modules, attributes, pragmas, strings, type
inference, and FFI.

Language principles are in [section 00](00-principles.md). Types are in
[section 01](01-types.md). Error classes (`S`, `P`, `L`, `N`, `A`, `R`) are
defined there ([section 9](00-principles.md#9-error-classes)). Memory is in
[section 03](03-memory.md). Runtime errors are in
[section 04](04-errors.md).

This document contains none of: the lexer and parser rules of a particular
compiler, diagnostic categories, formatter rules beyond one paragraph,
programming idioms. These belong to other documents; the language is here.

---

## Table of contents

1. [Lexical structure](#1-lexical-structure)
2. [Program structure and naming](#2-program-structure-and-naming)
3. [Variables and scopes](#3-variables-and-scopes)
4. [Constants and compile-time evaluation](#4-constants-and-compile-time-evaluation)
5. [Literals](#5-literals)
6. [Functions, parameters, entry points](#6-functions-parameters-entry-points)
7. [Recursion and lambdas](#7-recursion-and-lambdas)
8. [Control flow](#8-control-flow)
9. [Structs](#9-structs)
10. [Traits](#10-traits)
11. [Enums](#11-enums)
12. [Pointers](#12-pointers)
13. [Modules and imports](#13-modules-and-imports)
14. [Attributes and pragmas](#14-attributes-and-pragmas)
15. [Comments and strings](#15-comments-and-strings)
16. [Type inference](#16-type-inference)
17. [FFI](#17-ffi)

---

## 1. Lexical structure

A program is a sequence of tokens. A token is the minimal lexical unit of the
language: a keyword, an identifier, a literal, an operator, a delimiter.
Spaces, tabs, `\r`, and comments are not tokens — they separate tokens and are
skipped. How the lexer recognizes tokens is the compiler's level; the language
declares which kinds of tokens exist.

Token kinds:

- **Keyword** — a reserved word (list below). Cannot be an identifier.
- **Identifier** — the name of a variable, function, type, module, field, enum
  variant, or parameter. Starts with a letter or `_`, continues with letters,
  digits, `_`. Case matters: `foo` and `Foo` are different names.
- **Integer literal** — decimal (`42`), hexadecimal (`0x2A`), binary
  (`0b101010`). A negative literal is a unary minus over a positive one, not a
  separate token.
- **Floating-point literal** — `0.0`, `3.14`; the suffix selects the format
  ([01, § 6](01-types.md#6-floating-point-formats)).
- **String literal** — four kinds (§ 15).
- **Operator** — `+`, `-`, `*`, `/`, `%`, `==`, `!=`, `<`, `>`, `<=`, `>=`, `=`,
  `and`, `or`, `not`, `xor`, `@`, `->`, `&`, `::`, `.`, `..`, `…`, `as`.
  A multi-character operator is one token: `==` is one, `= =` is two.
- **Delimiter** — `( ) { } [ ] , ; :`.

The statement separator is `\n` or `;`. Both are allowed; `;` is not required
at the end of a statement if a `\n` follows; `;` allows several statements on
one line.

Keywords:

| Group | Words |
|---|---|
| Declarations | `func`, `let`, `const`, `struct`, `enum`, `module`, `impl`, `trait`, `extern`, `pragma` |
| Modifiers | `mut`, `rec`, `lambda`, `dyn` |
| Control | `if`, `else`, `elif`, `while`, `for`, `loop`, `break`, `continue`, `switch`, `case`, `default`, `match`, `return` |
| Imports | `import`, `as` |
| Logical | `and`, `or`, `not` |
| Literals | `true`, `false`, `null` |
| Types | `void`, `bit`, `byte`, `int`, `long`, `u8`–`u64`, `trit`, `trit3`, `tryte`, `nyte`, `word`, `word2`, `word3`, `str`, `Tensor`, `f32`, `f64`, `posit`, `takum`, `decimal`, `fixed` |

Pragma names (`optimize`, `version`, `no_bounds_check`…) and attribute names
(`inline`, `naked`, `entry`, `repr`…) are not keywords but identifiers after
`pragma` or `#[`. The language does not grow new keywords as pragmas and
attributes are added: position distinguishes the roles.

Spaces between tokens are not significant: `a+b` and `a + b` are the same.
Spaces inside a multi-character operator are significant: a space splits the
token in two. Token boundaries are significant: `int x` is two tokens; `intx`
is one identifier (and, if no such name exists, a compile error).

**Indentation is not significant.** The lexer skips both tabs and spaces; the
compiler does not distinguish them and emits no style warnings. The syntax uses
curly braces, as in C/C++/Rust/Go. Convention: 4 spaces per level; bringing
code to the standard is the formatter's command (a tool, not the language).

## 2. Program structure and naming

A program is a set of functions; functions are grouped into modules (§ 13).
The entry point is `main` or a function marked `#[entry]` (§ 6.3).

```
func main() -> int {
    return 0
}
```

The language does not require a naming style: a program with any names
compiles. Style is the programmer's responsibility. A convention (not a
contract), aligned with common practice: values and functions in `snake_case`
(`user_name`, `read_int`); types, structs, enums, traits in `PascalCase`
(`Point`, `Tensor`, `Greet`); constants in `UPPER_SNAKE_CASE` (`MAX_SIZE`,
`PI`). A linter may check style — a tool option, not a language rule.

## 3. Variables and scopes

```
let x: int = 42
let y = 42
let mut z = 10
```

`let` declares an immutable variable; `let mut` a mutable one. Mutability is
required for `&mut` ([01, § 4.5](01-types.md#45-pointers-t-and-mut-t)) and for
assignment through indexing: `a[i] = 5`, `t[i, j] = 5` — only for variables
declared `let mut`.

Declaration without initialization is a compile error (`S`): `let x: int` is
invalid; `let x: int = 0` is valid. There are no default values
([01, § 11](01-types.md#11-initialization-and-default-values)); an
uninitialized variable is a hidden "something" — against transparency.

Four kinds of scopes:

- **Module** (top level): functions, imports, types. Names are visible in all
  functions of the module.
- **Function**: the parameters and top-level `let` of the body; alive until the
  function returns.
- **Block** `{ }`: a `let` inside a block is alive until the block exits and is
  invisible outside.
- **Nested scopes**: a nested block sees outer names; a name from the nested
  scope does not escape it.

The general visibility rule: a name declared in a form is visible in the body
of that form (`func fact` is visible in its own body; the same holds for
`lambda fact` — § 7).

Duplicate names in one scope are a compile error (`S`). Shadowing a name from
an outer scope is allowed: the new declaration overrides the old one until the
end of its scope. Explicitly: both declarations are visible in the source.

Function parameters always carry types; the return type is always explicit
(`-> T` or `-> void`) — the transparency of the contract. Exception: the short
form of a lambda (§ 7).

## 4. Constants and compile-time evaluation

```
const MAX_SIZE: int = 1024
```

`const` is a named constant expression: arithmetic over literals and previously
declared constants. Computed at compile time; the value is substituted for the
name.

Beyond `const`, three compile-time constructs — all explicit:

- **`const fn`** — a function marked as computable at compile time. The
  programmer sees the marker and knows it is computable.
- **`static assert(cond)`** — a compile-time condition check; a false condition
  is a compile error.
- **`comptime { ... }`** — a block evaluated at compile time.

All three are explicit: no hidden execution, no hidden state machine, no hidden
allocations. This is not metaprogramming: the language generates nothing on the
programmer's behalf — it only evaluates what the programmer explicitly marked.

## 5. Literals

- **Integer**: `42`, `0x2A`, `0b101010`. The suffix `L`/`l` selects `long`
  (`42L`, `0x1FL`); without a suffix it is `int`.
- **`true` / `false`** — sugar over a number: `true` → 1, `false` → 0. These
  are literals, not a type: there is no `bool`
  ([01, § 1](01-types.md#1-principles-of-the-type-system)).
- **`null`** — an explicit "zero value" literal; rules per kind are in
  [01, § 10.1](01-types.md#101-null). `null` is not a default value:
  `let x: int = null` is an explicit choice of zero; `let x: int` is an error.
- **Floating-point** — with format suffixes; a bare `0.0` is `f32`.
- **Strings** — four kinds, § 15.

`true`/`false` and `null` for a Tensor and for structs/enums are compile errors
(`S`): there is no "true tensor" and no "null struct".

## 6. Functions, parameters, entry points

```
func add(a: int, b: int) -> int {
    return a + b
}
```

- A function without `->` returns `int`. A function with `-> void` returns
  nothing.
- Tuples: `-> (int, int)`; unpacking: `let (a, b) = f()`.
- Parameters always carry types. A function is a value of a function type;
  compatible with a lambda of the same type (§ 7).
- A function marked `const fn` is computable at compile time (§ 4).

### 6.3. Entry points: `main` and `#[entry]`

`main` and `#[entry]` are mutually exclusive. There is exactly one entry
point:

- `main` present — the entry point is `main`; `#[entry]` on any function is an
  error (`S`);
- `#[entry]` on a function `f` — the entry point is `f`; if `main` also exists —
  an error (`S`);
- neither — an error (`S`);
- `#[entry]` on several functions — an error (`S`).

`main` is for programs under an OS. `#[entry]` is for bare-metal (kernels,
firmware): the loader invokes the entry point, not the OS.

## 7. Recursion and lambdas

### 7.1. Three forms of recursion

The mechanisms complement each other, they do not duplicate:

- **`func fact`** — a named function; the name is visible in its own body by
  the general visibility rule (§ 3). Recursion works at once:

  ```
  func fact(n: int) -> int {
      if n <= 1 { return 1 }
      return n * fact(n - 1)
  }
  ```

- **`lambda fact(n): ...`** — the lambda's name is visible only inside its own
  body; from outside the lambda remains anonymous. Recursion with a local name:

  ```
  let f = lambda fact(n): if n <= 1 { 1 } else { n * fact(n - 1) }
  ```

- **`let rec f = ...`** — recursion through an outer name, visible both inside
  and outside:

  ```
  let rec f = lambda (n): if n <= 1 { 1 } else { n * f(n - 1) }
  let rec g = some_expr_with_g
  ```

A plain `let` is not recursive: `let x = expr` — the name `x` is not visible in
`expr`. Deliberately: transparency requires that `let` not hide a name in a
value where it "does not yet exist". Recursion is enabled explicitly — with the
word `rec`.

One mechanism does not replace the other: `lambda fact` gives no outer name;
`let rec` gives no local name without an outer one. Two tools with different
scopes.

### 7.2. Rules of `let rec`

- `let rec` applies to values only. `let rec struct` / `enum` / `module` is a
  compile error (`S`): `let rec` binds a name to a value, while these declare a
  type or module.
- A `func` inside `let rec` is local: `let rec g = func fact(n) { ... }` — the
  name `fact` is visible only in the body, `g` — outside. Two outer names for
  one function never arise.
- A recursive struct is not `let rec` but a type declaration referencing itself
  through a pointer: `struct Node { next: &Node }`.
- Recursing a value by value (`let rec x = { a: x }`) is not allowed; a
  recursive struct is only through a pointer.

The language does not check convergence and does not limit recursion depth;
stack overflow is a runtime error (`R`) — [section 04](04-errors.md).

### 7.3. Lambdas

A lambda is an anonymous function; the word `lambda` marks it distinctly from
`func`. Two forms:

- **Short** — `lambda (x): expr` — an expression only: no `if`, no `elif`, no
  `while`, no blocks. This is not a parser bug but a consequence of `if` being
  a statement, not an expression (§ 8).
- **Full** — `lambda (n) -> int { ... }` — a block; inside it, any statements:
  `if`, `elif`, `while`, `return`, local `let`s.

`return` in a lambda returns from the lambda, not from the outer function.

A lambda is a value of a function type, e.g. `(int) -> int`. The language
states: a lambda is a pair (code, environment); the call is indirect. A named
function is a special case of a lambda without an environment; the directness
of its call is a compiler optimization that does not change the semantics.
ABI details belong to the compiler document, not the language.

## 8. Control flow

### 8.1. `if` is a statement, not an expression

`if` controls flow and does not yield a value. A branch yields its value
through assignment or `return`:

```
let x = 0
if cond { x = 1 } else { x = 2 }
```

`let x = if cond { 1 } else { 2 }` is a compile error (`S`). A deliberate
choice — the same one as with `bool`: a statement explicitly says "branching
here"; an expression would hide the branch inside a computation. For the same
reason, `switch` and `match` are statements too.

### 8.2. `if` in Sierp — two-armed

```
if x > 0 { ... } else { ... }
```

The condition is a `bit` or converts to `bit`. A numeric condition converts by
the rule "zero is false, everything else is true": `if x` with `x = -5` is
true. `str`, `Tensor`, and composite types do not auto-convert to `bit` — an
error (`S`).

Edge cases: a missing `else` is legal ("if false — nothing"); an empty block is
legal; a constant condition does not change the form; `NaN` in `f32`/`f64` is
true (a consequence of IEEE 754); `NaR` in `posit`/`takum` is a runtime error
(`R`); `break`/`continue` outside a loop is an error (`S`); `return` inside an
`if` returns from the function, not from the `if`.

### 8.3. `if` in Sierp-T — three-armed

```
if x {
    // x > 0
} else {
    // x < 0
} else {
    // x = 0
}
```

The condition is a `trit` or converts to `trit`. Three arms, fixed order:
positive, negative, zero. Three arms are **mandatory** — the third outcome
cannot go unhandled; if only two outcomes are needed, the third arm is written
empty — an explicit declaration of the decision, not noise. A constant
condition does not remove the third arm.

An important consequence: the comparison `a < b` in Sierp-T yields a `trit`
(the sign of the difference), and the first arm of `if a < b { ... }` covers
`a > b`. Whoever dislikes the inversion writes `if b < a`.

`elif` works in Sierp-T too, but for several independent conditions in a row;
for a single sign, the direct three-armed `if` is preferred. An
`if/elif/else` chain is several decisions, not one ternary choice.

No unification between the languages: the two-armed `if` in Sierp and the
three-armed `if` in Sierp-T are two constructs of two languages, a consequence
of different number systems.

### 8.4. `while`

```
while i < 10 { i = i + 1 }
```

The condition follows the `if` rules. A key difference: in Sierp-T the
condition requires a `bit`, not a `trit` — the loop is two-armed, a
three-valued condition is ambiguous. `while x` with `x: trit` is an error (`S`);
`while x != 0` is valid (the comparison yields a `bit`).

### 8.5. `for`

```
for i in 0..10 { ... }
for i in 0..n step 2 { ... }
```

The range is half-open: `0..10` = `0 ≤ i < 10`. The closed `..=` is on the
implementations' roadmap. `step` sets the increment; a negative step iterates
in reverse. `for` iterates over a range; complex conditions — `while`.

### 8.6. `loop`

```
loop { ... }
```

An infinite loop; exit via `return` or `break`.

### 8.7. `break` and `continue`

They exit the nearest loop (`for`, `while`, `loop`). `if` and `switch`/`match`
do not increase loop depth. Outside a loop — a compile error (`S`).

### 8.8. `switch`

Keys are concrete values (`0`, `-1`, `Enum::Variant`); grouping
`case 1, 2, 3:` is introduced. `default:` must be last and is optional. No fall
through: a matched `case` runs its body and stops. In Sierp-T, `switch` is by
values, not by sign.

### 8.9. `match`

```
match x {
    -1 => { ... }
    0 => { ... }
    1 => { ... }
    _ => { ... }
}
```

Keys: concrete values, half-open ranges (`0..10`), `_` (the wildcard, which
must be last). Grouping of values and ranges — `0, 1, 2 =>`. No fall through.
If no key matches, `_` runs if present, otherwise nothing.

A `match` on an enum matches by the variant's value; all variants must be
covered (or `_` is present). A `match` on structs is not allowed. Duplicate
keys and overlapping ranges are errors (`S`).

## 9. Structs

```
struct Point { x: int, y: int }
let p: Point = Point { x: 10, y: 20 }
let p: Point = { x: 10, y: 20 }
```

Both initialization forms are equivalent. Distinguishing a struct's `{ }` from
an array's: if `IDENT :` follows the `{`, it is a struct; if the `{` follows a
struct's name, it is also a struct; otherwise — an array.

Structs are passed by value; changes inside a function are not visible outside.
All fields are initialized explicitly (`Point { x: 1 }` is an error, `S`);
there are no defaults
([01, § 11](01-types.md#11-initialization-and-default-values)).

Methods are declared through `impl`; the same mechanism adds methods to
foreign types:

```
impl Point {
    func distance(self) -> int { ... }
}
```

The `self` rule:

- `self` — shorthand for `self: &Point` (the default; efficient, no copy);
- `self: Point` — by value (explicit);
- `self: &mut Point` — a mutable reference (explicit).

Nested parameterized structs pass their parameters inward; Sema checks that
they are parameters of the outer struct:

```
struct Layer<T, N: int> {
    w: Tensor<T, N, N>,
    b: Tensor<T, N, 1>,
}
```

The default layout is not guaranteed; `#[repr(C)]` and its kin — § 14; for FFI
`#[repr(C)]` is mandatory. `&p.x.y` is allowed; the semantics depends on the
layout (VM slots versus native-backend memory); pointer arithmetic requires
memory.

## 10. Traits

A trait is a named set of method signatures. A type implements a trait
explicitly, method by method; the compiler checks that every method is
implemented and the signatures match (otherwise `S`).

```
trait Greet {
    func hello(self) -> str
    func name(self) -> str
}

impl Greet for Dog {
    func hello(self) -> str { "Woof" }
    func name(self) -> str { "Rex" }
}
```

Signatures only: no default method bodies in a trait (a body in a trait is an
error, `S`). The `self` rule — as for structs (§ 9).

**Built-in traits** — a fixed, closed list providing the operators: `Add` (`+`),
`Sub` (`-`), `Mul` (`*`), `Div` (`/`), `MatMul` (`@`), `PartialEq` (`==`,
`!=`), `Index` (indexing). They are already implemented for the primitive
types; the user cannot define their own operator trait.

**User traits** — with constraints fixed for the first stage: signatures only;
no associated types or constants; no blanket implementations; no auto traits;
no `impl Trait` in return position (the return type is always concrete or
explicitly `dyn`); no specialization (a conflicting implementation is an
error, not a priority); no negative implementations; boxing is explicit only
(`Box<dyn Greet>`).

**Static polymorphism** — `T: Trait`: monomorphization at compile time, zero
cost. **Dynamic** — `&dyn Trait`: a vtable; `dyn` is mandatory, without it —
an error (`S`). No implicit coercions: `&Dog` does not become `&dyn Greet`
automatically.

A trait guarantees only the signature; the meaning of the methods is the
programmer's conscience. Everything is visible in the code: the declaration,
the implementation, the call site, the dispatch method.

## 11. Enums

```
enum Color { RED, GREEN, BLUE }
let c: Color = Color::RED
```

Default values are sequential: the first variant is 0, each next is the
previous + 1. Explicit values: `enum Flags { A = 1, B = 2, C = 4, D = 8 }`;
if a value is given for some variants only, the rest continue numbering from
the last explicit one (`enum Mixed { A, B = 10, C, D }` → 0, 10, 11, 12).
Duplicate names and duplicate values are errors (`S`). Explicit values are an
essential property of a systems language: registers, protocols, bit flags
demand concrete numbers.

Parameterized enums are allowed: `enum Maybe<T> { Some(T), None }`.

A variant is addressed as `Color::RED`; it is resolved at compile time: an
undeclared enum or a missing variant is an error (`S`).

A `match` on an enum matches by the variant's value; all variants covered or
`_`. For enums with data — `match result { Ok(value) => ..., Error(code) =>
... }`. Equality `==` on an enum exists only through an explicit
`impl PartialEq`; the semantics (by variant, by variant and data) is whatever
the programmer wrote: the language derives nothing (there is no derive).

## 12. Pointers

```
let x: int = 42
let p: &int = &x
*p = 100
```

Field access through a pointer is `->`; through a value — `.`. There is no
automatic dereferencing: `p.x` for `p: &Point` is an error (`S`).

Pointers to fields and elements: `&p.x`, `&a[i]`, `&p.x.y` — explicit. `&mut T`
is a mutable pointer, requires `let mut` on the variable. Ownership and
lifetime rules — [01, § 4.5](01-types.md#45-pointers-t-and-mut-t) and
[01, § 12.2](01-types.md#12-type-invariants).

## 13. Modules and imports

```
module utils {
    func add(a: int, b: int) -> int { return a + b }
}

import utils
import utils as u
import utils::{add, sub}
```

`module` declares a project module; the `std::` and `lib::` prefixes are
forbidden in declarations (`S`). Nested modules — `module a { module b {
... } }`. `import utils::{add, sub}` — selected names; `import utils::*` — all
names (being introduced). `as` — an alias.

Access operators: `::` for modules, types, enum variants; `.` for fields;
`->` for access through a pointer.

### 13.2. `std::` and `lib::`

- **`std::`** — the standard library, built into the compiler, the prefix is
  reserved: `std::io`, `std::string`, `std::math`, `std::memory`, `std::nn`,
  `std::net`, `std::gpu`, `std::collections`, `std::time`, `std::random`,
  `std::error`, `std::sync`, `std::fs`, `std::process`, `std::thread`,
  `std::charset`, `std::format`, `std::log`, `std::test`, `std::bench`.
- **`lib::`** — third-party libraries, found in the project's `libs/` folder
  (the folder name is a compiler parameter). `lib::finance::Decimal`,
  `lib::units::metric`.
- **A project module** — a module without a prefix: `import utils` →
  `utils.sie` next to the source.

A `.sie` file is ordinary language code: `func`, `struct`, `enum`, `impl`,
`const`, `import`; there is no special syntax for "libraries".

The `lib::` rules: a lib module may import `std::` modules; may not declare a
module with the `std::` or `lib::` prefix (both are reserved, `S`); may not
declare an entry point — `main` belongs to the main module only (`S`). A
library is code that is called, not code that is run.

**Circular imports** (`A` imports `B`, `B` imports `A`) are a compile error
(`S`): irresolvable — what to load first. Deduplication: a lib module imported
from several places is loaded once.

## 14. Attributes and pragmas

Two distinct mechanisms with distinct roles: an **attribute** is a label on a
specific declaration (passive, may be ignored); a **pragma** is a command to
the compiler over a region (file, module, block), mandatory or "not
supported". An attribute is part of the declaration, like `mut` in `let mut`;
a duplicate attribute on one declaration is an error (`S`). Labels on blocks
are pragmas, not attributes.

System attributes (code-generation control):

| Attribute | Effect |
|---|---|
| `#[naked]` | a function without prologue/epilogue (interrupt handlers) |
| `#[entry]` | a custom entry point (§ 6.3) |
| `#[naked_entry]` | `naked` + `entry` |
| `#[register(Rn)]` | a variable bound to a register |
| `#[stack(size=N)]` | a fixed frame size |
| `#[no_frame]` | no frame pointer |
| `#[inline(always/never/size)]` | inlining; no argument means `always` |
| `#[optimize(speed/size)]` | speed / size priority |
| `#[repr(NAME)]` | struct/enum layout: `C`, `packed`, `aligned(N)`, `system` |

Platform-level system attributes: `#[kernel_mode]`, `#[unsafe_hardware]`,
`#[isolated(region=...)]`, `#[interrupt(vector=...)]`, `#[privileged]`,
`#[no_alloc]`. Sierp-T attributes: `#[signal]`, `#[quantize]`,
`#[hardware]` — part of the Sierp-T language; they do not apply in Sierp
compilers (no subject matter).

Clarifications: `#[interrupt]` without `#[kernel_mode]` is an error (`S`);
`#[entry]` on several functions is an error (`S`); `#[naked]` is compatible
with `#[register(Rn)]`.

`#[repr(C)]` — the C ABI layout, mandatory for FFI; for a Tensor — on an
instance or on the declaration
([01, § 7.3](01-types.md#73-reprc-for-tensor)).
`#[repr(Sierp)]` / `#[repr(Sierp-T)]` are reserved for the future: the layout
is not yet defined; with the attribute, the programmer explicitly opts into
the future Sierp layout.

**Pragmas** — region-wide settings that must be visible in the source. Pragma
properties: they do not change program semantics (if they do, it is a language
construct, not a pragma); they do not hide actions (an action is verifiable);
they do not replace attributes; they act only at compile time. The full list
of pragmas and their effects belongs to the compiler document; the language
fixes only the mechanism itself and its boundaries.

## 15. Comments and strings

Comments: `//` line, `/* ... */` block, `///` element documentation,
`//!` module documentation. Comments are not tokens.

String literals — four kinds:

- `"..."` — an ordinary string; escape sequences: `\n`, `\t`, `\r`, `\\`,
  `\"`, `\0`, and also `\xHH` — exactly two hex digits, a byte with that code.
- `r"..."` — a raw string, without escape processing.
- `f"..."` — an interpolated string; expressions inside `{...}`;
  `{{` and `}}` are literal braces.
- `"""..."""` — a multi-line string.

A string literal lives in static memory; its type is `str<u8>`
([01, § 4.1](01-types.md#41-strt--a-string)). The `+` concatenation builds a
copy in an arena ([section 03](03-memory.md)).

## 16. Type inference

Type inference works, within explicit boundaries.

**Inferred:**

- an unannotated `let` — from the literal: `let x = 42` → `int`; `let y = 42L`
  → `long`; `let z = 0.0` → `f32`; `let s = "abc"` → `str<u8>`;
  `let a = [1,2,3]` → `int[3]`.
- parameters of parameterized functions — from the arguments: `f(5)` with
  `func f<T>(x: T)` gives `T = int`; constraints (`T: Add`) are checked after
  inference.
- `i?` in a Tensor — from the context, once, then checked
  ([01, § 8](01-types.md#8-unknown-dimension-notations)).
- the lambda's type — from its parameters and body.

**Not inferred (requires annotation):**

- function parameters — always typed: the transparency of the signature;
- struct fields — always typed: the transparency of the layout;
- the return type — always explicit (`-> int` or `-> void`); exception — the
  short form of a lambda;
- a contextless `null` — an error (`S`): `let p = null` is ambiguous; an
  annotation is required (`let p: &int = null`);
- an empty array `[]` — an error (`S`): an annotation is required
  (`let a: int[0] = []`).

## 17. FFI

`extern` declares a foreign function with the C ABI:

```
extern "C" func name(...) -> T
extern func name(...)
```

FFI is the C ABI, everything as in C: structs are passed by value, and
`#[repr(C)]` is mandatory (without it — an error `S`: a struct without a
guaranteed layout cannot be passed to C); `str` becomes two parameters
(`ptr`, `len`), per the C convention; a callback is a pointer to a function
with the C ABI and no capture (a capturing lambda cannot be a callback: the
environment is not C-compatible; for context the programmer passes a `void*`,
as in C).

Calling conventions (System V AMD64 for x86_64, AAPCS for ARM64, etc.) belong
to the compiler document. The language states: structs are passed by value
according to the C ABI of the target platform.
