# Errors in Sierp/Sierp-T

**Specification, section 04.** This document defines what an error is in the
language, which error kinds exist, which handling mechanisms the language
provides, which checks are inserted by default, and where the boundary lies
between "the language catches it" and "the programmer owns it".

Language principles are in [section 00](00-principles.md); the error classes
(`N`, `S`, `P`, `L`, `A`, `R`) are introduced there
([section 9](00-principles.md#9-error-classes)). Types are in
[section 01](01-types.md). Syntax (`pragma`, `assert`, FFI) is in
[section 02](02-syntax.md). Memory is in [section 03](03-memory.md).

This document contains none of: diagnostic codes (S033, R001…) — those belong
to the diagnostics document of a particular compiler; message formats;
"how to write code" idioms. The language is here; message wording is the
compiler's level.

---

## Table of contents

1. [What an error is in the language](#1-what-an-error-is-in-the-language)
2. [The unified boundary principle](#2-the-unified-boundary-principle)
3. [Error kinds](#3-error-kinds)
4. [Mechanism 1: the return code](#4-mechanism-1-the-return-code)
5. [Mechanism 2: assert](#5-mechanism-2-assert)
6. [Mechanism 3: exit](#6-mechanism-3-exit)
7. [Runtime errors (R)](#7-runtime-errors-r)
8. [UB: what the language does not catch, and why](#8-ub-what-the-language-does-not-catch-and-why)
9. [Errors in the standard library](#9-errors-in-the-standard-library)
10. [FFI errors](#10-ffi-errors)
11. [What is absent, and why](#11-what-is-absent-and-why)
12. [Summary: the contract](#12-summary-the-contract)

---

## 1. What an error is in the language

An error is an event at which the program cannot or must not continue
execution as it is. An error is not "badly written code" and not "a bug"; it is
a state in which further execution is either impossible (no resource, no
data), or meaningless (an invariant broken, an argument out of range), or
dangerous (a null dereference, an out-of-bounds access).

Error handling is the set of rules and mechanisms the language gives the
programmer to: (a) detect the error, (b) report it, (c) decide what to do —
continue, stop, or pass it upward.

The key consequence: **there are no exceptions** (try/catch) in the language.
This is a deliberate choice: exceptions are hidden stack unwinding — against
transparency ([00, § 2](00-principles.md#2-the-paradigm)). Instead there are
explicit mechanisms: the return code, `assert`, `exit`, and the runtime error.

## 2. The unified boundary principle

The boundary between error kinds is drawn **by the cost of the check and the
possibility of handling, not by the severity of the error**. The principle,
stated once here:

- the check is visible statically — `S` (the program does not compile; the
  programmer fixes the code);
- the check is cheap but the error only surfaces at runtime — `R` (the
  language inserts the check; the program aborts with a message);
- the check is expensive (metadata per memory block, hardware support, data-flow
  analysis) — **UB** (the language inserts no check; the programmer's
  responsibility, named explicitly);
- the error is expected (network unavailable, file not found, input not a
  number) — a **return code** (the programmer handles it; this is not a
  "language error" but a legitimate outcome);
- the construct is declared in the language but not implemented by the
  compiler — `N` (a state of the compiler, not of the language);
- the construct does not apply on this architecture — `A` (a state of the
  compiler for that architecture, not of the language).

The boundary is not severity. Use-after-free is a severe error, but the check
is expensive (UB). Division by zero is equally severe, but the check is cheap
(`R`). The language inserts cheap checks and does not insert expensive ones;
expected errors are return codes, not `R`, because the programmer can continue.

The consequence for the programmer: they know what the language spends checks
on and what it does not. The boundary is named, not hidden.

## 3. Error kinds

Errors divide into kinds by when they are detected and who handles them. This
distinction belongs to the language, not the compiler: it determines which
mechanisms are available to the programmer and which guarantees the language
gives. Concrete codes live in the compiler's diagnostics document; here are
kinds only, without a code list.

### 3.1. Static: `S`, `P`, `L`

`S` — a semantic error in the program: wrong type, undeclared name, mismatched
shapes. Detected by Sema; the program does not compile.

`P` — a syntactic error: the program does not match the grammar.

`L` — a lexical error: a token is not recognized.

All three mean "the program violates a language rule"; they are detected before
execution. The programmer fixes the code — there is no other outcome.

### 3.2. Compiler and architecture state: `N`, `A`

`N` — the construct is declared in the language but not implemented by the
compiler. A state of the compiler, not of the language: an incomplete compiler
is a legitimate Sierp compiler
([00, § 8](00-principles.md#8-the-language-and-its-tools)).

`A` — the construct does not apply on this architecture (e.g. `addrN` on
x86_64 — [01, § 5.2](01-types.md#52-flexible-address-forms-addrn)). A state of
the implementation for that architecture.

### 3.3. Runtime error: `R`

A runtime event that the language detects with a cheap check and that is not
interceptable. The program aborts with a message. Details in § 7.

### 3.4. UB — undefined behavior

An event the language does not detect (the check is expensive — § 2, § 8). This
is not "an error the language failed to catch" but **the programmer's
responsibility, named explicitly**. UB is a kind, not a gap. A program with UB
may run, may crash, may produce garbage — it is not defined by the language.
Details in § 8.

The boundary between kinds is drawn by the cost of the check and the
possibility of handling. `S`/`P`/`L` — statically. `N`/`A` — the state of the
compiler/architecture. `R` — a cheap check. UB — an expensive one. A return
code is an expected error; it is not an error kind of the language but a
handling mechanism (§ 4).

## 4. Mechanism 1: the return code

### 4.1. What it is

A function returns a value that means success or failure. The programmer checks
the returned value and decides what to do. This is the oldest and most explicit
mechanism: the error is visible in the return type (`int`, a struct with a
flag, a pointer that may be `null`), and the programmer must check it — or
ignore it explicitly.

A return code is **not an error kind of the language but a mechanism for
handling expected errors**. A program with a return code is correct by the
language; the error is a legitimate outcome that the programmer handles.

### 4.2. Forms of the return code

- **A flag value** — `bit` (1 = success, 0 = failure) or a result struct with a
  flag field. The primary form: `(int, bit)`, as in `safe_div` (§ 7.6).
- **`null` in a pointer** — the function returned `null` instead of data; check
  by comparing with `null` before dereferencing.
- **A status code** — an `int` code: 0 = success, the rest are error codes; the
  code values are a module convention, not the language.
- **`last_error`** — a separate variable holding the last error; used when the
  result and the error do not fit into one return value (e.g. `read_int`: 0 is
  both a valid value and a placeholder; the distinction lives in
  `last_error`).

The choice of form belongs to the module's author; the language does not
dictate it. The language dictates one thing: the form is visible in the
signature and checked explicitly.

## 5. Mechanism 2: assert

`assert(cond)` — a runtime invariant check:

- the condition holds — execution continues;
- the condition fails — an abort with a message (`R`).

`assert` is for invariants, not for expected errors. "File not found" is not an
invariant; it is an expected outcome — a return code. "The list is non-empty
because the algorithm above filled it" is an invariant: `assert`.

`assert` **cannot be disabled**: by no pragma, no compiler flag, no build
configuration. The programmer writes `assert` only where a violation is a
program error, not a world event; hence there is nothing to disable. If a
check must be switchable, it is not an `assert` — it is a cheap language check
or a return code.

## 6. Mechanism 3: exit

`exit(code)` — an explicit program termination with a code. The code is a
convention (0 = success; the rest are module codes). `exit` is for scenarios
where one cannot continue and this is not a language error: a missing mandatory
command-line argument, an uninitializable resource, and the like.

## 7. Runtime errors (R)

### 7.1. The list of cheap checks by default

The language inserts these checks by default; a violation aborts the program
with a message:

- division by zero (`/`, `%`);
- out-of-bounds access (`a[i]`, `t[i, j]`, `s[a:b]` with a bad index or slice);
- dereferencing a null pointer (`&T`, `&dyn`);
- `T[] as T[N]` with a wrong length; `T[] as T[0]` with a length ≠ 0
  ([01, § 4.4](01-types.md#44-compatibility-tn--t));
- `u8[] as str` with invalid UTF-8
  ([01, § 4.1](01-types.md#41-strt--a-string));
- `NaR` as an `if` condition (`posit`, `takum`, `tekum`);
- a zero step in `for ... step`;
- stack overflow (deep recursion, a large frame);
- an `assert` that failed at runtime;
- a bad argument that is cheap to check (e.g. `p` outside `[0, 1]`, an axis
  out of range, alignment not a power of two);
- writing to a closed stream.

### 7.2. What is not on this list: overflow

Integer overflow is **not** a runtime error. Arithmetic with overflow yields a
value within the range (wrapping); this is defined behavior, not an error:
`int max = 2147483647; max + 1` → `−2147483648`. The type's invariant is not
violated — the value remains a value of the type
([01, § 2.4](01-types.md#24-invariants)). A programmer who needs to avoid
overflow checks for it.

### 7.3. Behavior on R

- the error message goes to the error stream, with the source location;
- the exit code is non-zero;
- the OS frees the resources (on hosted platforms);
- R is **not interceptable**: no try/catch, no handlers, no "continue after
  the error".

### 7.4. Opting out

Only **the bounds check** can be disabled — `pragma no_bounds_check`
([02, § 14](02-syntax.md#14-attributes-and-pragmas)). The programmer takes the
responsibility explicitly: if an index goes out of bounds, the behavior is UB.
The pragma is visible in the source; it belongs only on hot loops where the
index is guaranteed in bounds.

The other checks cannot be disabled: division by zero, null pointer, invalid
UTF-8 are always runtime errors. There is no separate pragma for division.

### 7.5. Why cheap checks are inserted rather than UB

Division by zero is a cheap check (one comparison instruction before the
division). The language can insert it without a meaningful speed loss. UB would
be hidden magic: the program "sometimes works, sometimes crashes" — against
transparency. An explicit error is transparent: the programmer sees that the
division is by zero and knows the program stops.

### 7.6. Preventing R

R is not interceptable — so it is prevented:

- check before the operation: bounds before indexing, the divisor before the
  division, `null` before dereferencing, `NaR` before `if`;
- or turn it into a return code when the error is expected:

```
func safe_div(a: int, b: int) -> (int, bit) {
    if b == 0 {
        return (0, 0)
    }
    return (a / b, 1)
}
```

## 8. UB: what the language does not catch, and why

### 8.1. The list

The language inserts no check for:

- use-after-free — reading or writing after a free;
- double free (`free` twice; `tensor_free` twice; `str_free` on an
  arena string — determining "where the string came from" requires metadata);
- memory leaks;
- data races and violations of the single-`&mut` rule
  ([01, § 4.5](01-types.md#45-pointers-t-and-mut-t));
- register preservation in a `#[naked]` function;
- violating the `str` invariant (writing invalid UTF-8 into a string's buffer);
- reading uninitialized memory after `alloc`
  ([01, § 11](01-types.md#11-initialization-and-default-values));
- overlapping copies (std::memory::copy on overlapping regions — the semantics of memcpy; a memmove-semantics variant is planned);
- dangling pointers after `arena_reset`, `move`, or the end of an allocation
  region.

A program with such a violation may run, may crash, may produce garbage — it is
not defined by the language.

### 8.2. Why they are not caught: the boundary by check cost

Cheap checks (division by zero, bounds, `null`, `NaR`, invalid UTF-8) — the
language inserts by default: one comparison instruction, a negligible speed
loss.

Expensive checks — the language does not insert: they require metadata per
memory block (expensive), hardware support (absent), data-flow analysis
(expensive and incomplete). Cheap and reliable together — not achievable.

The boundary is by check cost, not by error severity. Explicitly: the
programmer knows what the language spends checks on and what it does not.

### 8.3. What the programmer does

- **Tests** — cover the scenarios where use-after-free, double free, and races
  are possible. Tests do not guarantee the absence of errors but catch many.
- **External tools** — sanitizers, valgrind-family tools, static analyzers:
  help, not guarantees; not part of the language.
- **Review and discipline** — explicit ownership, the single-`&mut` rule,
  explicit initialization after `alloc`.

The language does not pretend to catch these: tools may highlight hazardous
places — that is help, not a guarantee
([00, § 8](00-principles.md#8-the-language-and-its-tools)).

## 9. Errors in the standard library

The standard library follows the same principles as the language: an error is
either a return code (the programmer checks it), a runtime error (`R`, when one
cannot continue), or UB (when the check is expensive). The boundary is by the
cost of the check and the possibility of handling.

Three outcomes of a stdlib function:

- **Success** — the function returned a result; the programmer uses it.
- **Error** — the function could not perform the operation: a return code (a
  flag, `null`, `last_error`) when the programmer can continue; `R` when one
  cannot (writing to a closed stream).
- **UB** — when the check is expensive: `str_free` on an arena string, a double
  `tensor_free`, an overlapping copy, reading uninitialized memory after
  `alloc`.

Why not exceptions: hidden stack unwinding is against transparency. Why not
"always R": the programmer must be able to handle expected errors (out of
memory, network unavailable); R would stop the program where it could continue.
Why not "always a return code": some errors are program errors (division by
zero, a bad argument); continuing is meaningless, and R is more transparent.
Why not "always UB": where the check is cheap, the language inserts it.

The stdlib is not "a separate world with different rules": the same principles
of the language applied to library functions.

## 10. FFI errors

An FFI code is not an error kind of the language (not `S`, not `R`, not UB): it
is the return code of a C function, and the programmer checks it with a plain
`if`. The FFI boundary lives by the rules of C, not of the language.

The conventions: structs with `#[repr(C)]`
([02, § 17](02-syntax.md#17-ffi)); a callback without capture, context through
a `void*`. What to do with the C function's error code is the programmer's
decision: check it, map it into their own codes, ignore it. The language
inserts no checks at the boundary.

## 11. What is absent, and why

- **No exceptions (try/catch).** Exceptions are hidden stack unwinding, against
  transparency. Error handling is return codes, `assert`, `exit`, R.
- **No mandatory return-code checking.** The programmer must check — or ignore
  explicitly. The language neither forces it nor warns (a warning is a
  linter's business, [00, § 8](00-principles.md#8-the-language-and-its-tools)).
- **No disabling of `assert`.** `assert` is for invariants; invariants are not
  switched off.
- **No interception of R.** R terminates the program. Soft handling means
  prevention before the operation, or a return code (`safe_div`).
- **No UB checks.** The boundary is by the cost of the check (§ 8.2).

Each "not present" follows from the paradigm: transparency (no hidden
actions), trust (the programmer is responsible), freedom (the choice of
mechanism). This is not "a list of unfinished features" but a contract.

## 12. Summary: the contract

- **`S`/`P`/`L`** — statically; the program does not compile; the programmer
  fixes the code.
- **`N`/`A`** — the state of the compiler/architecture, not of the language.
- **`R`** — a cheap check, an abort, not interceptable. The language inserts
  cheap checks by default (§ 7.1). Only the bounds check can be disabled
  (`pragma no_bounds_check`); the others — never. Soft handling means
  prevention or turning it into a return code.
- **UB** — an expensive check; the programmer's responsibility, named
  explicitly (§ 8.1). The responsibility: tests, review, external tools,
  discipline.
- **A return code** — an expected error; not a kind of the language but a
  handling mechanism.
- **`assert`** — invariants; cannot be disabled.
- **`exit`** — an explicit termination; the code is a convention.

The boundary is by the cost of the check and the possibility of handling, not
by the severity of the error. The programmer knows what the language spends
checks on and what it does not.

The principles behind the error-handling idioms (checking the return code
immediately; `assert` versus a return code; `safe_div`;
`pragma no_bounds_check` only in hot loops; explicit ownership) belong to a
practices document, not to the specification.
