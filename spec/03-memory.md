# Memory Management in Sierp/Sierp-T

**Specification, section 03.** This document describes the memory management mechanisms in the language: allocation, deallocation, arenas, object lifetimes, copying, and moving.

Language principles are in [section 00](00-principles.md). Types are in [section 01](01-types.md). Syntax is in [section 02](02-syntax.md). Error classes (`S`, `P`, `L`, `N`, `A`, `R`) are defined there ([section 9](00-principles.md#9-error-classes)).

This document contains none of: specific garbage collector algorithms, allocator implementation details, compiler optimizations. These belong to the compiler level; the language here describes the contract between the programmer and the memory system.

---

## Table of contents

1. [Memory model](#1-memory-model)
2. [Stacks and heaps](#2-stacks-and-heaps)
3. [Arenas](#3-arenas)
4. [Memory management](#4-memory-management)
5. [Object lifetimes](#5-object-lifetimes)
6. [Copying and moving](#6-copying-and-moving)
7. [FFI and memory](#7-ffi-and-memory)

---

## 1. Memory model

The language works with three memory areas:

- **Static memory** — for constants and strings, lives for the entire program runtime.
- **Stack** — for local variables and temporary values, managed by the compiler.
- **Dynamic memory** — for objects allocated by the programmer via `alloc`.

The memory model is explicit: the programmer sees where an object lives and is responsible for its lifetime. The language does not hide object movements between memory areas.

## 2. Stacks and heaps

### 2.1. Stack

The stack is the memory area for:
- Local function variables.
- Temporary computation values.
- Function parameters.
- Return values.

The lifetime of a stack object is until the function exits. The programmer does not directly manage stack memory; the compiler places objects according to their lifetimes.

### 2.2. Heaps

Heaps are dynamic memory areas managed by the programmer through:
- `alloc` — memory allocation.
- `free` — memory deallocation.
- `arena_alloc` — allocation in an arena.
- `arena_reset` — arena reset.

The language does not fix the number of heaps; the implementation determines their number and organization.

## 3. Arenas

An **arena** is a memory area with temporary ownership:
- Objects live until the arena is reset.
- Resetting frees all arena memory.
- Arenas are efficient for temporary computations.

Arena operation rules:
- `arena_alloc` allocates memory in the current arena.
- `arena_reset` frees all arena memory.
- Arena objects are temporary; they should not be retained after reset.

## 4. Memory management

### 4.1. `alloc` and `free`

let ptr: &T = alloc(size)
free(ptr)


`alloc` allocates memory of a specified size and returns a pointer. `free` deallocates memory via the pointer.

Rules:
- `alloc` returns `null` on failure — runtime error (`R`).
- `free(null)` is safe and does nothing.
- Double freeing is a runtime error (`R`).
- Freeing memory not allocated via `alloc` is an error (`R`).

### 4.2. `std::memory::copy` и `std::memory::set`

std::memory::copy(dst: &byte, src: &byte, size: int) -> void std::memory::set(dst: &byte, value: byte, size: int) -> void

`copy` copies `size` bytes from `src` to `dst`. Overlapping regions — UB (the
semantics of `memcpy` in C); a `memmove`-semantics variant is planned, when it
appears. The programmer's responsibility. `dst`/`src = null` — UB (the null
check is the programmer's conscience: copying zero bytes is legitimate).

`set` fills `size` bytes with a value. Always succeeds (with a valid `dst`;
`dst = null` with `size > 0` — UB).

These are operations of the `std::memory` module
([docs/stdlib.md](../docs/stdlib.md#6-stdmemory)), not language constructs:
the language fixes the ownership rules and the R/UB boundary, the module
provides the memory operations.

## 5. Object lifetimes

### 5.1. Ownership rules

Object lifetime is determined by its placement:
- Stack — until function exit.
- Static memory — entire program runtime.
- Heap — until `free`.
- Arena — until `arena_reset`.

### 5.2. Pointers and lifetimes

A pointer is valid if:
- The object is alive.
- The pointer is within valid bounds.
- The object has not been freed.

The language does not track pointer validity: there is no borrow checker
([00, § 2](00-principles.md#2-the-paradigm)). Validity is the programmer's
responsibility. Violations — dangling pointers, use-after-free — are not caught
by the language; they are caught by tests, external tools, and review
([00, § 5.2](00-principles.md#5-known-limitations)).

Cheap checks by default ([00, § 5.4](00-principles.md#5-known-limitations)):
dereferencing a null pointer is a runtime error (`R`); out-of-bounds indexing is
a runtime error (`R`, opt-out via `pragma no_bounds_check`). Everything else —
the programmer's responsibility.

## 6. Copying and moving

### 6.1. Copying

Copying is the default for values:
- Primitives — copied by value.
- Structs — copied in full (all fields).
- Arrays `T[N]` — copied in full (all `N` elements).
- Tensors — a copy of the descriptor (`ptr` + `shape`), not of the data
  ([01, § 7.2](01-types.md#72-passing-and-ownership)).

Slices (`str`, `T[]`) are not copied — they are views: passing a slice copies
the pair `(ptr, len)`, not the data.

### 6.2. Moving

A move transfers ownership of a heap object:

```
let p: &T = alloc(...)
let q = move(p)     // q owns the memory now; p is invalid
```

After a move, the source pointer is invalid: dereferencing it is the
programmer's responsibility (UB, not caught — [00, § 5.2](00-principles.md#5-known-limitations)). The language does not zero out the moved-from pointer;
explicitness matters more than protection.

`move` applies to pointers and to structs holding pointers. For primitives and
small structs without pointers, a move is indistinguishable from a copy — the
compiler may implement it as a copy; the semantics is the same.

### 6.3. What the language does not do

- No move constructors, no copy constructors, no destructors. An object is
  either copied bitwise or moved by pointer transfer; no hidden code runs
  ([00, § 2](00-principles.md#2-the-paradigm)).
- No RAII: releasing resources is explicit (`free`, `fclose`, and so on).
  Attributes may mark hazardous places — a tool option, not a language
  mechanism.
- No reference counting: ownership is singular by design; shared access goes
  through views (slices) or explicit pointers.

## 7. FFI and memory

### 7.1. Passing objects across the boundary

FFI is the C ABI ([02, § 17](02-syntax.md#17-ffi)). Memory crosses the
boundary by explicit rules:

- Structs are passed by value, with `#[repr(C)]` mandatory — a struct without a
  guaranteed layout cannot cross into C.
- Strings are passed as two parameters (`ptr`, `len`) per the C convention; the
  buffer must outlive the C call — the programmer's responsibility.
- Callbacks are pointers to functions with the C ABI, without capture;
  context is passed as a `void*`, as in C.

### 7.2. Memory owned on each side

The rule is explicit ownership: whoever allocated the memory frees it.

- Memory allocated in Sierp (`alloc`, arenas) is freed in Sierp. C must not
  free it; C's `free` and Sierp's `free` may be different allocators — mixing
  them is UB.
- Memory allocated in C (`malloc`) is freed in C. Sierp may hold a pointer to
  it (as `&T` or `u8[]`), but must not free it.
- An arena crossing the boundary is possible but hazardous: after
  `arena_reset`, C-side pointers become dangling. The programmer decides — and
  bears the consequences.

The language does not insert guards at the boundary: FFI is the programmer's
decision, and its costs are the programmer's. What the language guarantees is
the layout (`#[repr(C)]`) and the calling convention — nothing more.

### 7.3. What this section does not cover

Allocator algorithms, arena implementations, alignment policies of a particular
backend, allocator performance — the compiler document. The language here fixes
the contract: explicit allocation, explicit release, explicit lifetimes, no
hidden mechanisms.
