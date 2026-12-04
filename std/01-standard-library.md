# The Standard Library of Sierp/Sierp-T

**The standard library document, level 2.** This document describes the
`std::` modules: built-in functions, the APIs of the implemented modules, their
error behavior, and the status of the remaining modules. Level 2 is the upper
bound of this document, not a claim that every module is already at level 2:
modules declared without a contract are marked explicitly.

Language principles are in [section 00](../spec/00-principles.md). Types are in
[section 01](01-types.md). Syntax is in [section 02](02-syntax.md). Memory is
in [section 03](03-memory.md). Errors are in [section 04](04-errors.md).

--- 

## Table of contents

1. [General rules](#1-general-rules)
2. [Built-in functions (no import)](#2-built-in-functions-no-import)
3. [std::io](#3-stdio)
4. [std::string](#4-stdstring)
5. [std::math](#5-stdmath)
6. [std::memory](#6-stdmemory)
7. [std::gpu](#7-stdgpu)
8. [std::nn](#8-stdnn)
9. [std::net](#9-stdnet)
10. [Modules declared without a contract](#10-modules-declared-without-a-contract)
11. [Application modules and Sierp-T modules](#11-application-modules-and-sierp-t-modules)
12. [Error behavior: the general rule](#12-error-behavior-the-general-rule)

---

## 1. General rules

The standard library follows the same principles as the language
([04, § 9](04-errors.md)): an error is either a return code (the programmer
checks it), a runtime error (`R`, when one cannot continue), or UB (when the
check is expensive and the language does not insert it). The boundary is by the
cost of the check and the possibility of handling. The stdlib is not "a
separate world with different rules".

Three outcomes of a stdlib function — not two:

- **Success** — the function returned a result; the programmer uses it.
- **Error** — the function could not perform the operation: a return code
  (`null`, `−1`, a flag), `last_error` (when the result and the error do not
  fit into one value), or `R` (when one cannot continue).
- **"No result"** — a legitimate outcome, not an error. `find` found nothing —
  returns `−1`. `dataloader_next` at the end of data — returns an empty array.
  `compare` returns `−1/0/+1` — that is a comparison result, not an error.

Why the distinction matters: a programmer who treats `find` as an error writes
`if result == -1 { exit(1) }` — but that is "not found", one may continue. A
programmer who treats `dataloader_next` as an error will terminate at the end
of the data — but that is the end, not an error. The distinction is part of
the contract.

**`last_error`.** Functions whose result and error do not fit into one value
(`read_int`: 0 is both a valid number and a placeholder) set `last_error()` —
the code of the last error (0 — no error). Properties:

- one level, not a stack: every call overwrites; the programmer checks
  immediately after the call, before further calls;
- thread-local: each thread has its own; without threads — one per program;
- a compromise: where possible, the error lives in the return value (`null`,
  `−1`, a flag); `last_error` only where it is impossible.

**Forms of the return code.** An integer (0 — success, ≠0 — an error code; or
`−1` — an error; or `n` — a count). A pointer (`null` — an error). A struct
with a flag (`ptr = 0` — an error). A signal value (`−1` — "not found").
`last_error` (the result as usual, the error separately). The form is chosen
so that the programmer cannot accidentally ignore the error; where possible,
the error lives in the return value.

## 2. Built-in functions (no import)

Built-in functions are a minimal set for bare metal and debugging. Available
without `import`, not part of any `std::` module. These are builtins, not std:
different kinds. A builtin works on bare metal (where there is no OS and no
`std::io`); `std::io` is hosted-only.

```
uart_write(s: str<u8>) -> void
uart_write_int(n: int) -> void
```

Both write to the UART. On a write error (the UART is not initialized) — a
runtime error (`R`). Why `R` rather than a return code: an uninitialized UART
is a program error (initialization was forgotten); continuing is meaningless —
there is nowhere to write. `R` is more transparent.

**Invariants.** `uart_write`/`uart_write_int` either write to the UART or
abort the program (`R`). There is no intermediate outcome ("partially written",
"returned a code").

Everything else goes through `std::` modules (hosted) or FFI (bare metal). On
bare metal, where `std::io` is unavailable, `uart_write` is the only way to
produce output; on hosted it is also available, but `std::io::print_str` is
normally used.

## 3. std::io

Reading and writing standard streams.

```
std::io::read_int() -> int
std::io::read_char() -> byte
std::io::read_line() -> str<u8>
std::io::print_int(n: int) -> void
std::io::print_str(s: str<u8>) -> void
std::io::print_char(c: byte) -> void
std::io::flush() -> void
std::io::last_error() -> int
```

- **`read_int`.** Returns an `int`. If the input is not a number — returns 0
  and sets `last_error`. Not `R`: reading can fail; the programmer handles it.
  Important: 0 is both a valid number and a placeholder; the distinction
  lives in `last_error`.
- **`read_char`.** Returns a `byte`. If the input is empty (EOF) — returns 0
  and sets `last_error`. 0 is a valid `byte` (NUL), hence `last_error`:
  without it one cannot tell "read a NUL" from "EOF".
- **`read_line`.** Returns a `str<u8>`. On EOF — an empty slice
  (`len = 0`) and `last_error`. An empty slice is a valid `str`, hence
  `last_error` distinguishes "an empty line was read" from "EOF".
- **`print_int`/`print_str`/`print_char`/`flush`.** Return nothing. On a write
  error (the stream is closed) — `R`. Writing must succeed; with the stream
  closed there is nowhere to continue. The alternative (a return code after
  every `print`) is cumbersome and meaningless: what would one do with a failed
  `print` — print the error? Where?
- **`last_error`.** Returns an `int` (0 — no error, ≠0 — a code). Always
  succeeds. Thread-local (§ 1).

**Invariants.** `read_*` either return a result and set `last_error`, or (for
`read_line`) an empty slice + `last_error`. `print_*`/`flush` either write or
abort (`R`). There is no intermediate outcome.

## 4. std::string

```
std::string::length(s: str<u8>) -> int
std::string::concat(a: str<u8>, b: str<u8>) -> str<u8>
std::string::compare(a: str<u8>, b: str<u8>) -> int
std::string::substring(s: str<u8>, start: int, len: int) -> str<u8>
std::string::find(s: str<u8>, needle: str<u8>) -> int
std::string::split(s: str<u8>, delim: u8) -> str<u8>[]
std::string::to_int(s: str<u8>) -> int
std::string::from_int(n: int) -> str<u8>
std::string::chars(s: str<u8>) -> str<u8>[]
std::string::bytes(s: str<u8>) -> u8[]
std::string::is_static(s: str<u8>) -> bit
std::string::str_copy(s: str<u8>) -> str<u8>
std::string::str_free(s: str<u8>) -> void
std::string::last_error() -> int
```

`std::string` is a module; `str` is a type.
`std::string::length(s: str<u8>)` is a function of the module taking a
`str<u8>`.

- **`length`.** The length in bytes. Always succeeds.
- **`concat`.** Concatenation (a copy in an arena, like `+`). On arena
  exhaustion — `R` (arena OOM): concatenation must produce a result; without
  memory there is nowhere to write it. A programmer who needs soft handling
  does `arena_reset` and retries — their decision, not automatic.
- **`compare`.** `−1/0/+1` — lexicographic comparison. A comparison result,
  not an error. Always succeeds.
- **`substring`.** A substring (a copy in an arena). With `start < 0` or
  `start + len > length(s)` — `R` (out of bounds; the check is cheap — a
  comparison). With `len = 0` — an empty slice (ok).
- **`find`.** The index of the first occurrence of `needle` in `s`, or `−1`
  ("not found", not an error). Always succeeds. The programmer checks:
  `if result == -1 { ... }`.
- **`split`.** A slice of substrings separated by `delim`. `delim = 0` —
  split by NUL; `delim` is any `u8`. Splitting "by each character" is not
  split: for that, `chars` + grouping. On memory exhaustion — `R`.
- **`to_int`.** If the string is not a number — 0 and `last_error`. Not `R`
  (as with `read_int`): the programmer handles it. 0 is both a valid number
  and a placeholder; the distinction lives in `last_error`.
- **`from_int`.** A string (a copy in an arena). On memory exhaustion — `R`.
- **`chars`.** A slice of UTF-8 characters (each a substring `str<u8>`, a copy
  in an arena). `str<u8>` is guaranteed valid UTF-8 — on a legitimate `str`,
  always succeeds.
- **`bytes`.** A slice of bytes (`u8[]`, a view, not a copy — the same data).
  Always succeeds. For mutation — a `&mut u8[]` to the data (if the `str` is
  neither static nor in an arena — otherwise UB, the programmer's
  responsibility).
- **`is_static`.** A `bit` (1 — the data is in static memory, 0 — arena/heap).
  Always succeeds.
- **`str_copy`.** A copy of the string on the heap (not in an arena). On
  memory exhaustion — `R`. For long-lived strings: lives until `str_free`,
  not until `arena_reset`.
- **`str_free`.** Frees the string's data. Accepts only a `str` obtained from
  `str_copy` (heap data). An arena `str` is freed by `arena_reset`, not
  `str_free`; `str_free` on an arena string is UB (not its memory; determining
  "where the str came from" is expensive — metadata needed). A static `str`
  (a literal) — `str_free` is UB (statics are not freed). `str_free(null)` is
  a no-op. A double `str_free` is UB. Explicitly: `str_free` is for the heap
  only.
- **`last_error`.** Always succeeds. Thread-local.

**Invariants.** `str<u8>` is valid UTF-8 (a type invariant, [01, § 4.1]).
`concat`/`from_int`/`chars`/`split` return arena copies; `str_copy` — heap;
`bytes` — a view. `find` — `−1` when not found; `compare` — `−1/0/+1`;
`length` — the length in bytes. `str_free` — heap only; otherwise UB.

## 5. std::math

```
std::math::abs(x: int) -> int
std::math::abs_long(x: long) -> long
std::math::abs_u32(x: int) -> u32
std::math::min(a: int, b: int) -> int
std::math::max(a: int, b: int) -> int
std::math::sqrt(x: f32) -> f32
std::math::pow(a: int, n: int) -> int
std::math::pow_float(a: f32, n: f32) -> f32
std::math::gcd(a: int, b: int) -> int
std::math::gcd_long(a: long, b: long) -> long
std::math::lcm(a: int, b: int) -> int
std::math::mod_euclid(a: int, b: int) -> int
std::math::fact(n: int) -> int
```

- **`abs`.** |x|. At `x = INT_MIN` — wrapping (the result is `INT_MIN`;
  |INT_MIN| is unrepresentable in `int`). Defined behavior, though
  mathematically wrong. For a correct modulus — `abs_long` or `abs_u32`:
  `abs_u32(INT_MIN) = 2147483648` (correct, fits in `u32`).
- **`abs_long`.** The same for `long`; at `LONG_MIN` — wrapping.
- **`min`/`max`.** Always succeed.
- **`sqrt`.** Per IEEE 754. At `x < 0` — NaN (not `R`: NaN is a legitimate
  `f32` value). `sqrt(NaN) = NaN`; `sqrt(∞) = ∞`. For `posit`/`takum` —
  `NaR`. A "bad" result is a legitimate value, not an error code; check before
  `if`.
- **`pow`.** `a^n` (integer, wrapping on overflow). `pow(0, 0) = 1` (a
  convention, explicit); `pow(0, n>0) = 0`; `pow(a, 0) = 1` for any `a`.
  At `n < 0` — an error: for a literal — `S`, for a variable — `R`. For a
  fractional result — `pow_float`.
- **`pow_float`.** Per IEEE 754: `pow_float(0.0, -1.0) = ∞`;
  `pow_float(-1.0, 0.5) = NaN`. Not `R` — NaN/∞ are legitimate values.
- **`gcd`.** The non-negative GCD; for negatives — the modulus
  (`gcd(a, b) = gcd(|a|, |b|)`). `gcd(0, 0) = 0` (a convention);
  `gcd(a, 0) = |a|`. At `INT_MIN` — wrapping; for a correct GCD — `gcd_long`.
- **`gcd_long`.** The same for `long`; at `LONG_MIN` — wrapping.
- **`lcm`.** The LCM; wrapping on overflow; `lcm(0, x) = 0`.
- **`mod_euclid`.** Python semantics: the result in `[0, |b|)` for `b > 0`,
  `(−|b|, 0]` for `b < 0`. `mod_euclid(−7, 2) = 1`; `mod_euclid(7, −2) = −1`.
  At `b = 0` — `R` (like `%`). `%` is C semantics (the result's sign follows
  the dividend); `mod_euclid` is a function. Both are legitimate, different
  semantics.
- **`fact`.** `n!`. At `n < 0` — an error: for a literal — `S`, for a variable
  — `R`. Wrapping on overflow. `fact(0) = 1`.

**Invariants.** `abs`/`gcd`/`fact` — wrapping at `INT_MIN`/`LONG_MIN`/overflow
(defined behavior, not `R`, not UB). `pow`/`fact` at `n < 0` — `S` (a literal)
or `R` (a variable). `mod_euclid` at `b = 0` — `R`. `sqrt(x < 0)` — NaN, not
an error. `pow_float` — IEEE 754.

## 6. std::memory

```
std::memory::alloc(size: int) -> &byte
std::memory::alloc_aligned(size: int, align: int) -> &byte
std::memory::free(ptr: &byte) -> void
std::memory::copy(dst: &byte, src: &byte, size: int) -> void
std::memory::set(dst: &byte, value: byte, size: int) -> void
std::memory::arena_alloc(size: int) -> &byte
std::memory::arena_reset() -> void
std::memory::last_error() -> int
```

The base implementation: `alloc/free` — mmap + a free list, a 4096-byte
threshold. The arena sits on top of `alloc`: a bump allocator, 4 MB, growth in
blocks, `arena_reset`. The internals belong to the compiler document; here is
the contract.

- **`alloc`.** Allocates `size` bytes. At `size = 0` — a valid allocation: a
  unique pointer (not `null`), size 0; `free` works (consistent with C, where
  `malloc(0)` is implementation-defined; the alternative, `null`, was rejected:
  `null` signals an error, and `alloc(0)` is not one). On OOM — `null` and
  `last_error`. Not `R`: systems code must be able to handle memory
  exhaustion (free something and retry). `alloc` does not initialize memory
  ([01, § 11]): reading before writing is UB.
- **`alloc_aligned`.** Allocates with alignment `align`. `align` must be a
  power of two; otherwise — an error: for a literal — `S`, for a variable —
  `R`. On OOM — `null` + `last_error`, as with `alloc`. `alloc_aligned(0,
  align)` — like `alloc(0)`.
- **`free`.** `free(null)` — a no-op (consistent with C). A double `free` —
  UB (use-after-free is not caught). `free` on a pointer not from
  `alloc`/`alloc_aligned` — UB (not its memory; determining "where the ptr
  came from" is expensive). After `free` the pointer is dangling; nulling it
  (`p = null`) is the programmer's discipline.
- **`copy`.** Copies `size` bytes from `src` to `dst`. Overlapping regions —
  UB (the semantics of `memcpy`; for overlap — memmove, when it appears).
  `dst`/`src = null` — UB (the null check is the programmer's conscience:
  copying zero bytes is legitimate).
- **`set`.** Fills `size` bytes with a value. Always succeeds (with a valid
  `dst`; `dst = null` with `size > 0` — UB).
- **`arena_alloc`.** Allocates in the arena. On exhaustion — growth in blocks
  up to the limit (implementation); at the limit — `null` + `last_error`. Not
  `R`: the programmer may `arena_reset` and retry.
- **`arena_reset`.** Frees the entire arena at once. Pointers used afterward
  become dangling — UB, the programmer's responsibility
  ([03, § 3]). A "not in use" check is impossible without metadata (expensive).
- **`last_error`.** Always succeeds. Thread-local.

**Invariants.** `alloc(0)` — a unique pointer, not `null`; `alloc(OOM)` —
`null` + `last_error`; `alloc` does not initialize; `free(null)` — a no-op;
a double `free` — UB; an overlapping `copy` — UB; `arena_alloc(OOM)` — `null` +
`last_error`; `arena_reset` with dangling pointers — UB; `alloc_aligned` with
a non-power-of-two align — `S`/`R`.

## 7. std::gpu

The interface to the GPU. The program writes `std::nn::matmul` (or `a @ b`)
without knowing the backend; inside, `std::nn::matmul` calls
`std::gpu::matmul`, which selects the backend by available hardware.

```
std::gpu::available() -> bit
std::gpu::backend_name() -> str<u8>
std::gpu::device_count() -> int
std::gpu::mem_alloc(size: int) -> GpuBuffer
std::gpu::mem_free(buf: GpuBuffer) -> void
std::gpu::mem_copy_to(buf: GpuBuffer, src: &byte, size: int) -> void
std::gpu::mem_copy_from(dst: &byte, buf: GpuBuffer, size: int) -> void
std::gpu::matmul(a: GpuBuffer, b: GpuBuffer) -> GpuBuffer
std::gpu::synchronize() -> void
std::gpu::last_error() -> int
```

**Planned backends:** CUDA (NVIDIA), ROCm (AMD), oneAPI (Intel), Vulkan
Compute (ARM, Qualcomm, cross-vendor), a native GPU for Sierp (S-32 GPU,
S-T-27 GPU) — all in implementation. **The CPU fallback (BLAS) — always.**

- **`available`.** 1 if a GPU backend is available; 0 otherwise (CPU fallback
  only). Always succeeds.
- **`backend_name`.** The backend's name (`"CUDA"`, `"ROCm"`, `"oneAPI"`,
  `"Vulkan"`, `"CPU"`). Always succeeds.
- **`device_count`.** The number of GPU devices; 0 if none. Always succeeds.
- **`mem_alloc`.** At `size = 0` — like `alloc(0)`: a buffer with a unique
  pointer, size 0. Without a GPU (`available() = 0`) — a `GpuBuffer` with a
  null pointer (`ptr = 0`) and `last_error`. Not `R`: the program must run
  without a GPU; check with `available()` before `mem_alloc`, or check `ptr`.
  On GPU OOM — a null pointer + `last_error` (as with `alloc`, not `R`).
- **`mem_free`.** A buffer with a null pointer — a no-op. A double free — UB
  (as with `free`).
- **`mem_copy_to`/`mem_copy_from`.** A null `GpuBuffer` — `R` (copying to/from
  a null buffer is a program error, cheap to check). A wrong `size` — `R`.
- **`matmul`.** Returns a `GpuBuffer` with the result. A null `GpuBuffer` —
  `R`. A shape mismatch — `S` (statically), otherwise `R`. Without a GPU —
  the CPU fallback: matmul runs on the CPU (slower, but works). Explicitly:
  matmul does not require a GPU; the program does not crash without one.
- **`synchronize`.** Always succeeds.
- **`last_error`.** Always succeeds. Thread-local.

`GpuBuffer` is a standard library struct (not a built-in type): created by
`mem_alloc`, freed by `mem_free`; holds `ptr` (a pointer to GPU memory) and
`size`. Without a GPU — `ptr = 0`.

**Invariants.** `available()` — 1/0; `mem_alloc` without a GPU — a buffer
with `ptr = 0` + `last_error`, not `R`; `mem_alloc(0)` — like `alloc(0)`;
`matmul` with a null buffer — `R`; the CPU fallback — always.

## 8. std::nn

Neural-network primitives: the Tensor (a parameterized struct,
[01, § 7](01-types.md#7-parameterized-types-and-tensor)), operations,
autodiff, activations, normalizations, attention, optimizers, the data loader.

### 8.1. The Tensor and basic operations

```
std::nn::tensor_new<T, N: int, M: int>(value: T) -> Tensor<T, N, M>
std::nn::tensor_free(t: Tensor<T, N, M>) -> void
std::nn::tensor_fill(t: Tensor<T, N, M>, value: T) -> void
std::nn::tensor_copy(dst: Tensor<T, N, M>, src: Tensor<T, N, M>) -> void
std::nn::tensor_reshape(t: Tensor<T, N, M>, shape: int[]) -> Tensor
std::nn::tensor_transpose(t: Tensor<T, N, M>) -> Tensor
std::nn::tensor_concat(a: Tensor<T, N, M>, b: Tensor<T, N, M2>, axis: int) -> Tensor
std::nn::tensor_to_host(t: Tensor<T, N, M>) -> &T
std::nn::tensor_from_host(data: &T, shape: int[]) -> Tensor
```

`matmul`, `add`, `sub`, `mul`, `div` are built in (not `std::nn`); they call
`std::gpu` when a GPU is present, otherwise the CPU.

- **`tensor_new`.** Creates a leaf tensor (`is_leaf = 1`); requires
  `tensor_free`. On memory exhaustion — `R` (tensor OOM): a tensor is large
  data; if the memory was not allocated, one cannot continue.
- **`tensor_free`.** `tensor_free(null)` — a no-op; a double free — UB. A
  Tensor is a descriptor (`ptr` + `shape`), not the data; a copy of a Tensor
  is a copy of the descriptor; `tensor_free` on one copy makes the data
  unavailable to the others — UB (use-after-free, the programmer's
  responsibility).
- **`tensor_fill`.** Fills every element with a value. Always succeeds (if
  `t` is valid).
- **`tensor_copy`.** A shape mismatch — `S` (if known statically), otherwise
  `R`.
- **`tensor_reshape`.** An element-count mismatch (N·M ≠ N'·M') — `R`.
  `shape` is an `int[]`; Sema checks it if known statically.
- **`tensor_transpose`.** Always succeeds.
- **`tensor_concat`.** A mismatch on non-concat axes — `S` (statically) or
  `R`.
- **`tensor_to_host`/`tensor_from_host`.** On memory exhaustion — `R`.

### 8.2. Autodiff

```
std::nn::requires_grad(t, flag) -> void
std::nn::backward(loss) -> void
std::nn::grad(t) -> Tensor
std::nn::graph_dump(t) -> str<u8>

std::nn::zero_grad(t) -> void
std::nn::zero_grad_all() -> void
std::nn::retain_graph(flag) -> void
std::nn::no_graph() -> void
std::nn::enable_graph() -> void
std::nn::set_graph_enabled(flag) -> void

std::nn::detach(t) -> Tensor
std::nn::no_grad(t) -> void
std::nn::enable_grad(t) -> void
std::nn::is_leaf(t) -> bit
std::nn::is_grad_enabled() -> bit
std::nn::set_grad(t, g) -> void
```

- **`requires_grad(t, flag)`.** Mark a tensor trainable (1) or not (0). Only
  for leaf tensors (created by `tensor_new`/`tensor_from_host`, not by an
  operation); on a non-leaf — `S`.
- **`backward(loss)`.** The backward pass from `loss`. `loss` must be a
  scalar (a tensor with one element); otherwise `R`. Gradients accumulate
  (`+=`), not overwrite; the programmer zeroes them (`zero_grad`) before the
  next step. A `backward` after a `backward` without `retain_graph(1)` — `R`
  (the graph has been freed).
- **`grad(t)`.** Read the accumulated gradient. If `requires_grad(t) = 0` —
  `S`. If `backward` was never called — `R`.
- **`graph_dump(t)`.** A debug dump of the computation graph from `t`. Does
  not affect computation. Always succeeds.
- **`zero_grad(t)`.** Zero the gradient of `t` (grad = 0 with the same
  shape). Always succeeds (a no-op for a non-trainable tensor, not an error).
- **`zero_grad_all`.** Zero the gradients of all tensors with
  `requires_grad = 1`. The implementation keeps a list of trainable tensors;
  `tensor_free` removes a tensor from the list — dead tensors are not
  traversed. Always succeeds.
- **`retain_graph(flag)`.** By default (0) the graph is freed after
  `backward` (memory is returned; a second `backward` is impossible). At 1 —
  the graph is kept (a second `backward` is possible). The flag is global and
  affects the next `backward`. The idiom: `retain_graph(1)` → `backward(loss)`
  → `retain_graph(0)`; without the reset — a leak. The programmer's
  responsibility.
- **`no_graph()`.** The "do not build the graph" mode: operations do not
  record the graph (`requires_grad` is ignored), gradients do not
  accumulate. For inference, validation, weight updates. The syntax is a
  function call; the flag is global and affects subsequent operations.
  `no_graph()` without a paired `enable_graph()` is not an error, but the
  graph stays off until the end of the program (or thread). Forgetting to
  re-enable — the model does not train (a typical mistake). The programmer's
  responsibility.
- **`enable_graph()`.** Re-enable graph building. The pair of `no_graph`.
- **`set_graph_enabled(flag)`.** Set the graph-building flag with one call.
  Equivalent to the `no_graph`/`enable_graph` pair.
- **`detach(t)`.** Return a tensor detached from the graph. The data is
  shared (a copy of the descriptor, not of the data — [01, § 7.2]): a change
  through `detach` is visible in `t` (and vice versa). On a tensor without a
  graph — a no-op.
- **`no_grad(t)` / `enable_grad(t)`.** Stop/resume the gradient flow through
  the tensor `t`; the graph is still built. For a `target` in the loss (the
  target is not trained), for freezing part of the network, for comparisons
  (a comparison must not build the graph).

**Distinguishing `no_graph` from `no_grad`.** The graph and the gradient are
different things; keeping them under one name is a collision (the known
PyTorch pitfall, where `no_grad` is named after gradients yet disables the
graph). Here: `no_graph` is about the graph as a whole (global); `no_grad` is
about the gradient through a tensor (pointwise). The difference from
`detach`: `detach(t)` returns a new tensor detached from the graph (shared
data); `no_grad(t)` operates on the same tensor in the current graph. The
names are reserved up front so nothing has to be renamed later; if in practice
one proves redundant, it may simply not be implemented (`N` in the compiler) —
but it remains in the language.
- **`is_leaf(t)`.** 1 if the tensor is a leaf; 0 if intermediate. Needed to
  check whether `requires_grad` may be set. Always succeeds.
- **`is_graph_enabled()`.** 1 if graph building is enabled; 0 if disabled.
  Always succeeds.
- **`set_grad(t, g)`.** Set the gradient manually (debugging, custom
  backward). A shape mismatch between `g` and `t` — `S` (statically) or `R`.

### 8.3. Operations, optimizers, the data loader

- **Activations:** `relu`, `gelu`, `sigmoid`, `tanh`, `softmax`. On memory
  exhaustion — `R`; `softmax` with an axis out of range — `R`.
- **Normalizations:** `layer_norm`, `batch_norm`, `rms_norm`. A gamma/beta
  shape mismatch — `S` (statically) or `R`.
- **Dropout, attention, convolution:** `dropout(t, p, training)` — `p` in
  `[0, 1]`, otherwise `R`; `training = 0` — a no-op (returns a copy),
  `training = 1` — applies dropout; on memory exhaustion — `R`.
  `attention(q, k, v, mask)` — `mask` is mandatory (without it — `S`); a q, k,
  v shape mismatch — `S` (statically) or `R`. `flash_attention` — the same.
  `conv2d` — a shape mismatch `S`/`R`.
- **Optimizers:** SGD, Adam, AdamW — `sgd_step`, `adam_step`, `adamw_step`.
  A mismatch in the number of params and grads — `R`.
- **The data loader:** `DataLoader<T>` — `dataloader_new`, `dataloader_next`,
  `dataloader_reset`. On memory exhaustion — `R`. `dataloader_next` at the end
  of data — an empty array (not an error; the programmer checks the length:
  0 — the end).

**The invariants of std::nn.** `tensor_new` — `R` on OOM; a double
`tensor_free` — UB; `tensor_reshape` — `R` on a mismatch; `requires_grad` on a
non-leaf — `S`; `backward` on a non-scalar — `R`; `backward` accumulates; a
second `backward` without `retain_graph(1)` — `R`; `grad` without `backward`
— `R`; `grad` with `requires_grad = 0` — `S`; `detach` — shared data;
`no_graph` without `enable_graph` — the graph stays off (responsibility);
`retain_graph(1)` without a reset — a leak; `attention` without a mask — `S`;
`dropout` with `p` outside [0, 1] — `R`.

## 9. std::net

Transport: a TCP client, a TCP server, UDP, DNS. Not "the whole networking
stack" (HTTP, TLS, WebSocket — separate modules or `lib::`) but transport.

`TcpStream`, `TcpListener`, `UdpSocket` are ordinary structs, not built-in
types.

```
std::net::tcp_connect(host: str<u8>, port: int) -> TcpStream
std::net::tcp_listen(host: str<u8>, port: int) -> TcpListener
std::net::tcp_accept(listener: TcpListener) -> TcpStream
std::net::tcp_read(stream: TcpStream, buf: &byte, len: int) -> int
std::net::tcp_write(stream: TcpStream, buf: &byte, len: int) -> int
std::net::tcp_close(stream: TcpStream) -> void
std::net::udp_bind(host: str<u8>, port: int) -> UdpSocket
std::net::udp_send(sock: UdpSocket, host: str<u8>, port: int, buf: &byte, len: int) -> int
std::net::udp_recv(sock: UdpSocket, buf: &byte, len: int) -> int
std::net::udp_close(sock: UdpSocket) -> void
std::net::resolve(host: str<u8>) -> str<u8>
std::net::ip_to_str(ip: &byte) -> str<u8>
std::net::str_to_ip(s: str<u8>) -> &byte
std::net::last_error() -> int
```

Every network function returns an error code or a struct with an error flag;
`last_error()` holds the code. Not `R`: the network may be down — the
programmer handles the return code.

- **`tcp_connect`.** On failure — a `TcpStream` with a null descriptor
  (`ptr = 0`) and `last_error`; the programmer checks. No timeout: it blocks
  until connected or failed (possibly forever). The timeout is the
  programmer's responsibility (via FFI `setsockopt` or a separate mechanism,
  when it appears).
- **`tcp_listen`/`tcp_accept`.** On failure — a null descriptor +
  `last_error`.
- **`tcp_read`.** Three outcomes: `n > 0` — `n` bytes read; `0` — EOF (not an
  error, the end of the data); `−1` — an error (`last_error`). Explicit.
- **`tcp_write`.** The number of bytes written, or `−1` (an error,
  `last_error`). Partial writes are possible: the programmer checks that
  `len` was written, otherwise — a loop.
- **`tcp_close`/`udp_close`.** Always succeed.
- **`udp_bind`/`udp_send`/`udp_recv`.** Likewise (a return code +
  `last_error`; `udp_recv` returns the byte count, 0, or `−1`).
- **`resolve`.** On failure — an empty slice (`len = 0`) and `last_error`.
  Success — a slice with the IP (a string). An empty slice means "not
  resolved", not "an error disguised as emptiness": the programmer checks the
  length and `last_error`.
- **`ip_to_str`/`str_to_ip`.** On a bad IP — an empty slice / a null pointer
  and `last_error`.
- **`last_error`.** Always succeeds. Thread-local.

**Invariants.** Every function is a return code + `last_error`, not `R`.
`tcp_connect` without a timeout — blocks forever (the programmer's
responsibility). `tcp_read` — three outcomes. `tcp_write` — partial writes
are possible. `tcp_close` — always succeeds.

## 10. Modules declared without a contract

The modules of this section are declared in the language — level 1 (the
module exists in the list). Signatures and error behavior are not yet
defined: they will appear at level 2, when the module is implemented.
Inventing them now would fix something accidental; hence only the purpose
here. The implementation (how it is built inside) — a stdlib document of
level 3–4, when it appears.

- **`std::collections`** — dynamic collections: `Vec` (a dynamic array),
  `Map` (an associative array), `Set` (a set).
- **`std::time`** — clocks, durations, timers.
- **`std::random`** — a pseudorandom number generator.
- **`std::error`** — error codes, messages, categories.
- **`std::sync`** — a mutex, atomics, channels, condvar.
- **`std::fs`** — the file system: open, read, write, close, stat.
  Platform-specific: POSIX on Linux/Android, Win32 on Windows.
- **`std::process`** — processes: create, wait, the exit code.
  Platform-specific: fork/exec on Linux/Android, CreateProcess on Windows.
- **`std::thread`** — threads: create, join, the current one.
  Platform-specific: pthread on Linux/Android, Windows threads on Windows.
- **`std::charset`** — encodings: conversion between UTF-8 and others.
- **`std::format`** — formatting: numbers, strings, alignment.
- **`std::log`** — logging: levels, output to a stream.
- **`std::test`** — testing: assert-like checks, running tests.
- **`std::bench`** — benchmarks: time measurement, statistics.

## 11. Application modules and Sierp-T modules

**Application modules (level 5).** `finance::Decimal`, `units::metric`,
`units::imperial`, `calendar::gregorian`, `mixed_radix`. These are not std and
not compiled-in modules but application-level ones. The plan is postponed
(complexity/priority); their error behavior will live in the standard library
document when they appear. Currently fixed: declared, postponed.

**Sierp-T modules.** Levels 5–8, Sierp-T only: composition, grammar,
communication. Temporal encoding — Sierp-T only. The plan is postponed
(complexity/priority). Currently fixed: declared, postponed.

## 12. Error behavior: the general rule

The standard library follows the language's general rule
([04, § 2](04-errors.md)): an error is either a return code (the programmer
checks it), a runtime error (`R`, when one cannot continue), or UB (when the
check is expensive and the language does not insert it).

- **A return code** — when the programmer can handle it: reading/writing a
  stream (`read_int`, `tcp_connect`, `tcp_read`) — the network/input may fail;
  allocation (`alloc`, `mem_alloc`) — the programmer may free something and
  retry; searching (`find`, `resolve`) — "not found" is a result, not an
  error; checks (`is_static`, `available`) — always succeed.
- **`R`** — when one cannot continue: division by zero, out-of-bounds access
  ([04, § 7](04-errors.md)); writing to a closed stream (`print_*`) — nowhere
  to continue; bad arguments that are cheap to check (dropout `p` outside
  [0, 1], a softmax axis out of range) — program errors; an uninitialized
  graph (`backward` without `requires_grad`).
- **UB** — when the check is expensive and the language does not insert it:
  use-after-free, double free, races ([04, § 8](04-errors.md)); in the stdlib
  — `str_free` on an arena string, a double `tensor_free`, an overlapping
  `copy`, reading uninitialized memory after `alloc`. The programmer's
  responsibility, named explicitly.

Why not exceptions: hidden stack unwinding is against transparency. Why not
"always `R`": the programmer must be able to handle expected errors; `R` would
stop the program where it could continue. Why not "always a return code":
some errors are program errors; continuing is meaningless, and `R` is more
transparent — the program stops with a message instead of continuing with
garbage. Why not "always UB": where the check is cheap, the language inserts
it (`R` or `S`).

---

**The status of this document.** Level 2 — the upper bound. The modules of
§ 3–9 carry contracts. The modules of § 10 are declared; contracts come with
implementation. The modules of § 11 are declared, postponed.
