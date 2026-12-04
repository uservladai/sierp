# Codes for the developer and the programmer

Universal codes — in single-letter kinds, regardless of the module. Two-letter
series — only for meanings tied to a specific tool and having no universal
equivalent.

---

## Part I. Compiler codes for the developer and the programmer

A, D, I, L, N, P, R, S, T, W

---

This document is about the diagnostic codes used in compilers and interpreters
of various programming languages. It describes what each code means, where it
fires, what the message text is, and what the boundaries between codes are.
The document does not describe the state of a particular compiler: in one
compiler `for` is implemented and N10001 is not emitted there; in another it
is not implemented and N10001 is emitted. A, D, I, L, N, P, R, S, T, W describe
the code, not the state of the compiler.

Codes are updated, new abbreviations and new codes are introduced as needed.
The document is edited and extended as work proceeds. Load it into the neural
network together with the main specification at the start of each session when
working on compilers.

When debugging a compiler, the developer uses all the codes. When programming,
the programmer switches off the codes that get in the way. At any moment one
can enable or disable a letter, a group of codes, or individual codes — or
print them by group, page by page; everything depends on the implementation in
a particular compiler. Everything is done for the user's convenience.

Severity is derived from the kind:

- N, S, P, R, L, A — error (by default).
- W — warning.
- I — info.
- D — debug.
- T — trace (has no severity of its own; it is a tracing prefix).

---

# Part I. Codes

## 1.1. The alphabet of codes

All 26 letters of the Latin alphabet are used. Each letter is a diagnostic
kind. Every letter is bound to its kind; letters without active codes are
reserved, so that they are not reused for other kinds.

Active kinds:

- N — not supported (the compiler does not know how).
- S — semantics.
- P — parser.
- L — lexer.
- A — architecture (not applicable on this architecture/platform).
- R — runtime (execution errors).
- W — warning.
- I — info.
- D — debug.
- T — trace.

Reserved kinds (letters are bound):

- E — environment.
- C — configuration.
- M — migration.
- F — FFI.
- G — GPU.
- H — hardware.
- O — optimization.
- V — verification.
- B — backend.
- K — kernel.
- Q — query.
- U — unsafe.
- X — experimental.
- Y — deprecated.
- Z — reserved.

E — environment (reserved). The environment is wrong: no libc, no required
environment variable, the wrong OS. Compilers do not check the environment at
the moment. When compile-time environment checks appear — E codes will be
introduced.

C — configuration (reserved). The compiler's configuration is wrong: an
unknown flag, conflicting flags, a wrong target. Compilers are simple at the
moment (few flags); configuration errors are handled as ordinary messages.
When there are many flags — C codes will be introduced.

M — migration (reserved). Code written for an old version of the language does
not compile on a new one. While the language is not versioned — there is no
migration. When versioning appears — M codes will be introduced.

F — FFI (reserved). An FFI signature is wrong: a non-C-compatible type, a wrong
ABI, a C function not found. Compilers do not implement FFI in full at the
moment. When FFI is implemented — F codes will be introduced.

G — GPU (reserved). A GPU operation is not supported: no GPU, the wrong GPU,
not enough memory. Compilers do not work with the GPU at the moment (std::gpu
— a plan). When std::gpu appears — G codes will be introduced.

H — hardware (reserved). The hardware is wrong: no required register, no
required instruction, the wrong architecture. Compilers do not check hardware
at the moment (except for A — the architectural "not applicable"). When
hardware checks appear — H codes will be introduced.

O — optimization (reserved). An optimization failed: failed to inline, failed
to unroll a loop. Compilers do not optimize at the moment (O0). When
optimizations appear — O codes will be introduced.

V — verification (reserved). Verification failed: a proof does not converge,
an invariant is violated. Compilers do not verify at the moment. When
verification appears (if it appears) — V codes will be introduced.

B — backend (reserved). The backend failed: an internal code-generation error,
an IR/backend incompatibility. Compilers currently use N for "not supported";
ICEs are handled as ordinary messages. When the backend becomes complex —
B codes will be introduced.

K — kernel (reserved). The kernel mode is wrong: no privileges, the wrong
kernel model. Compilers do not work in kernel mode at the moment (hosted only).
When kernel mode appears — K codes will be introduced.

Q — query (reserved). A query is wrong: a wrong query to the compiler (for
example, from an IDE). Compilers do not support queries at the moment (no API
for IDEs). When an API appears — Q codes will be introduced.

U — unsafe (reserved). An unsafe block is wrong: an unsafe operation outside
an unsafe block, an unsafe block without an unsafe operation. Compilers do not
support unsafe at the moment (there are no unsafe blocks in the language).
When unsafe appears (if it appears) — U codes will be introduced.

X — experimental (reserved). An experimental construct is wrong. Compilers do
not support experimental constructs at the moment (everything that exists is
stable). When experimental constructs appear — X codes will be introduced.

Y — deprecated (reserved). An obsolete construct is used. Compilers do not
mark constructs as deprecated at the moment (no mechanism). When the
deprecated mechanism appears — Y codes will be introduced.

Z — reserved (reserved). A reserve for the future, for codes that fit no other
letter. Not used for now.

All letters are already bound; codes under them are introduced when the
functionality appears. The letter is the headroom; the codes come when needed.

## 1.2. The code format

A code is the kind letter + a number padded with zeros to five digits after
the letter. Examples: N00001, S00033, P00001, L00001, A00001, R00001, W00001,
I00001, D00001, T00000.

Five digits — a fixed width, so that all codes sort lexicographically in the
same order as numerically, and so that block boundaries are visible. Blocks
are separated by thousands, five-thousands, or ten-thousands with unoccupied
ranges of 1, 5, or 10 thousand codes between them (just in case). The blocks
and the gaps between them are chosen with sizes large enough to fit even
something initially unforeseen.

Four digits (0000–9999) would suffice for the current state, but not for
growth: a hundred subsystems of a hundred numbers each — that is the limit.
Five digits (00000–99999) are a sufficient reserve: a thousand numbers per
subsystem, ten subsystems — 10,000 numbers plus a reserve of 90,000. Enough
for years of development without revising the format.

## 1.3. Distribution over subsystems

The ranges are fixed so that new codes are inserted into their block without
renumbering the neighbors. If a block is exhausted — it is expanded upward
(the next free thousand, five thousand, or free ten thousand); existing codes
are not shifted.

N — not supported:

- Parser: N10000–N14999.
- Sema: N20000–N24999.
- IRGen: N30000–N34999.
- ModuleLoader: N40000–N44999.
- Codegen: N50000–N54999.

S — semantic error:

- Sema: S00000–S04999.
- Parser: S05500–S06499 (if the Parser checks signatures).
- Tests: S07500–S08499 (if a test is semantically wrong).

P — syntax error:

- Parser: P00000–P04999.

L — lexer error:

- Lexer: L00000–L04999.

A — not applicable on the architecture/platform:

- Sema: A00000–A04999.

R — runtime errors:

- VM: R00000–R04999.

W — warning:

- Lexer: W00500–W00999.
- Parser: W01500–W01999.
- Sema: W02500–W02999.
- IRGen: W03500–W03999.
- Codegen: W04500–W04999.
- Compiler: W05500–W05999.
- Tests: W06500–W06999.
- AST: W07500–W07999.
- CLI: W08500–W08999.

I — info:

- Lexer: I00500–I00999.
- Parser: I01500–I01999.
- Sema: I02500–I02999.
- IRGen: I03500–I03999.
- Codegen: I04500–I04999.
- Compiler: I05500–I05999.
- Tests: I06500–I06999.
- AST: I07500–I07999.
- CLI: I08500–I08999.

D — debug:

- Lexer: D00500–D00999.
- Parser: D01500–D01999.
- Sema: D02500–D02999.
- IRGen: D03500–D03999.
- Codegen: D04500–D04999.
- Compiler: D05500–D05999.
- Tests: D06500–D06999.
- AST: D07500–D07999.
- CLI: D08500–D08999.

T — trace:

- T00000–T99999 (the whole range, the trace-id of an input).

I, D, W are laid out over subsystems in the order they pass through the
compiler (Lexer → Parser → Sema → IRGen → Codegen → Compiler → Tests → AST →
CLI), with blocks of 500 and a gap of 500. S, N, P, L, A, R — over the
subsystems that need the kind (now or explicitly soon), with blocks. If
tomorrow Tests need S, or AST needs D, they take free numbers from their own
range.

---

# Part II. The full list of codes

## 2.0. Fallback: zero codes

Every kind has a zero code: N00000, S00000, P00000, L00000, A00000, R00000,
W00000, I00000, D00000. This is the fallback — "an error (or a message) of
kind X, but no specific code assigned". It is used when the compiler has found
a problem but cannot classify it more precisely: an unknown case in a known
kind, a temporary placeholder, diagnostics from an external source without a
code. The zero code does not replace specific codes and must not be used where
a specific code exists. The zero code means "not classified", not "do not want
to classify".

T00000 — the general trace-id: a message not tied to a specific input
(compiler initialization before the first input, or a message not related to
the current input).

## 2.1. N — not supported

Parser (N10000–N14999):

- N10001 — for.
- N10002 — loop.
- N10003 — switch.
- N10004 — match.
- N10005 — const.
- N10006 — const fn (a function computable at compile time).
- N10007 — let mut.
- N10008 — lambda.
- N10009 — let rec.
- N10010 — struct, if struct does not parse. In compilers where struct parses
  — N20004 in Sema.
- N10011 — enum, if enum does not parse. In compilers where enum parses —
  N20005 in Sema.
- N10012 — module, if module does not parse. In compilers where module parses
  — N20006 in Sema.
- N10013 — impl.
- N10014 — break.
- N10015 — continue.
- N10016 — static assert (a condition check at compile time).
- N10017 — a comptime block (a block computable at compile time).
- N11001 — an unknown attribute (#[foo]). Known attributes are either applied,
  or produce W05505 if not applicable on the platform.

Sema (N20000–N24999):

- N20001 — a type is not supported (Sema).
- N20002 — a parameter/return type is not supported (Sema).
- N20003 — a function is not supported (Sema).
- N20004 — struct is not supported (Sema).
- N20005 — enum is not supported (Sema).
- N20006 — module is not supported (Sema).
- N20007 — std:: (declared but not implemented) or lib:: is not supported
  (Sema).
- N20008 — searching the project's modules is not supported (Sema).
- N20009 — enum is not supported (an unknown enum, Sema).

IRGen (N30000–N34999):

- N30001 — struct is not supported (IRGen).
- N30002 — enum is not supported (IRGen).
- N30003 — module is not supported (IRGen).
- N30004 — an AST node is not supported (IRGen).
- N30005 — an expression is not supported (IRGen).
- N30006 — an expression is not a string (IRGen).

ModuleLoader (N40000–N44999):

- N40001 — the lib:: module is not found (ModuleLoader).
- N40002 — a circular import of lib:: (ModuleLoader).

Codegen (N50000–N54999):

- N50001 — an IR node is not supported (Codegen).
- N50002 — a function is not supported (Codegen).
- N50003 — more than N argument slots is not supported (Codegen).
- N50004 — more than N parameter slots is not supported (Codegen).
- N50005 — an operator is not supported for this type (Codegen).
- N50006 — an IR instruction is not supported (Codegen, a placeholder for a
  known node).
- N50007 — a struct by value (passing/returning) is not supported.
- N50008 — a nested struct field deeper than 1 level is not supported.
- N50009 — long is not supported in this position.

## 2.2. S — semantic error

Sema (S00000–S04999):

- S00001 — the std module is not found.
- S00002 — a wrong number of arguments to a built-in function.
- S00003 — a duplicate function.
- S00010 — no main.
- S00015 — break/continue outside a loop.
- S00020 — type incompatibility, including the element type of a Tensor
  (f32 vs f64).
- S00030 — a duplicate import alias.
- S00031 — a duplicate name from ::{}.
- S00032 — a name from ::{} conflicts with a local function.
- S00033 — a duplicate let in one scope.
- S00034 — a duplicate parameter in a signature.
- S00035 — a variable in an f-string is not declared.
- S00036 — a variable in an f-string is not a string.
- S00088 — a duplicate variant or value of an enum.
- S00089 — a variant is not found in the enum.
- S00090 — a duplicate case value in switch.
- S00091 — an overlap or duplicate in match.
- S00092 — a match key can only be a number, an Enum::Variant, or a range.
- S00093 — a shape mismatch of tensors.
- S00094 — a mismatch of the symbolic dimension (s?).
- S00095 — a constraint is not satisfied (c?).
- S00096 — the type in a let annotation does not match the type of the struct
  literal.

Parser (S05500–S06499, if the Parser checks signatures):

- S05501 — a duplicate parameter in a signature (if the Parser checks).

Tests (S07500–S08499, if a test is semantically wrong):

- S07501 — the test is semantically wrong.

## 2.3. P — syntax error

Parser (P00000–P04999):

- P00001 — token X expected.
- P00002 — the end of a statement was expected.
- P00003 — an expression was expected.
- P00004 — a closing bracket was expected.
- P00005 — an identifier was expected.
- P00006 — an unexpected token (general fallback).

## 2.4. L — lexer error

Lexer (L00000–L04999):

- L00001 — an unexpected character.
- L00002 — an unterminated block comment.
- L00003 — an unterminated string (plain/f/ml/raw).
- L00004 — a wrong escape (\x without 2 hex digits, \ at the end of a string,
  an unknown escape character).
- L00005 — a wrong numeric literal.
- L00006 — a wrong float suffix.

## 2.5. A — not applicable on the architecture/platform

Sema (A00000–A04999):

- A00001 — platform-specific (general reserve).
- A00002 — S-32-specific (on any non-S-32 platform).
- A00003 — S-T-27-specific (on any non-S-T-27 platform).
- A00004 — bare-metal-specific (on any hosted platform).
- A00005 — x86_64-specific (on any non-x86_64 platform).
- A00006 — ARM-specific (on any non-ARM platform).

A is emitted in Sema (not Codegen), because this is semantic knowledge about
the platform, not a code-generation error. Sema knows the target architecture
and checks: if a construct belongs to another architecture — A.

## 2.6. R — runtime errors

VM (R00000–R04999):

- R00001 — division by zero (arith).
- R00002 — out of bounds (memory).
- R00003 — a null pointer (memory).
- R00004 — stack overflow (stack).
- R00005 — step 0 in for ... step (arith).
- R00006 — a wrong length of T[] as T[N] (memory).
- R00007 — assert failed (assert).
- R00008 — invalid UTF-8 in u8[] as str (memory).
- R00009 — NaR as an if condition (nar).

R — VM only. All runtime errors live in the VM, because it is the VM that
executes the program. The compiler (Lexer, Parser, Sema, IRGen, Codegen) does
not emit R — it emits N/S/P/L/A/W/I/D/T. R is an execution event, not a
compilation event.

The categories within R (arith, memory, stack, assert, nar) are not ranges but
fields of the code. R00001 (arith) and R00005 (arith) are both arith, but the
numbers differ. The category groups; the number identifies.

## 2.7. W — warning

Lexer (W00500–W00999):

- W00501 — a suspicious token.

Parser (W01500–W01999):

- W01501 — an unused attribute (an attribute on a declaration where it has no
  effect).
- W01502 — an empty block.

Sema (W02500–W02999):

- W02501 — an unused variable.
- W02502 — a duplicate key covered by a wildcard.
- W02503 — an unused attribute (an attribute on an entity where it has no
  effect).

IRGen (W03500–W03999):

- W03501 — dead code after return.

Codegen (W04500–W04999):

- W04501 — an implicit type conversion.

Compiler (W05500–W05999):

- W05501 — the target platform is not fully supported.
- W05502 — some modules were not built (continued with what there is).
- W05503 — the linker emitted a warning.
- W05504 — a file/module-level pragma was not applied.
- W05505 — an attribute does not apply on this platform (#[interrupt] on
  Linux).

Tests (W06500–W06999):

- W06501 — a slow test.

AST (W07500–W07999):

- W07501 — a node without a position.

CLI (W08500–W08999):

- W08501 — an obsolete flag.

"An unused attribute" (Parser W01501 and Sema W02503) and "an attribute does
not apply on the platform" (Compiler W05505) are different warnings. Parser
W01501 — an attribute on a declaration where it has no effect (the parser sees
the attribute on a declaration and knows it does not apply to that
declaration). Sema W02503 — an attribute on an entity where it has no effect
(semantics know what an attribute applies to). Compiler W05505 — the attribute
is declared in the language but is meaningless on the target platform.

## 2.8. I — info

Lexer (I00500–I00999):

- I00501 — a token.

Parser (I01500–I01999):

- I01501 — entering a production.

Sema (I02500–I02999):

- I02501 — entering a node.

IRGen (I03500–I03999):

- I03501 — generating a function.
- I03502 — generating an IR instruction.

Codegen (I04500–I04999):

- I04501 — generating an ASM instruction.

Compiler (I05500–I05999):

- I05501 — a transition between levels.

Tests (I06500–I06999):

- I06501 — a test passed.

AST (I07500–I07999):

- I07501 — traversing a node.

CLI (I08500–I08999):

- I08501 — parsing a flag.

## 2.9. D — debug

Lexer (D00500–D00999):

- D00501 — the position and text of a token.

Parser (D01500–D01999):

- D01501 — the call stack of productions.

Sema (D02500–D02999):

- D02501 — the type of an expression.

IRGen (D03500–D03999):

- D03501 — the contents of an IR instruction.

Codegen (D04500–D04999):

- D04501 — registers and operands.
- D04502 — the layout of local variables.

Compiler (D05500–D05999):

- D05501 — the state between levels.

Tests (D06500–D06999):

- D06501 — the result of a test.

AST (D07500–D07999):

- D07501 — the structure of a node.

CLI (D08500–D08999):

- D08501 — the parsed flags.

## 2.10. T — trace

- T00000 — the "general" trace-id: a message not tied to a specific input.
- T00001, T00002, etc. — trace-ids of specific inputs.

Enabled and disabled by the --debug-trace flag.

## 2.11. Filtering codes

Filtering by kind (enabling or disabling all N codes with one command) is done
by the letter, not by the zero code: -W N — all N, -W -N — disable all N.

---

## 2.12. Language-specific codes

These codes describe not a general error kind but the specifics of a language.
The kind stays the same (S, N, L, P, W, I, D), the letter does not change —
only the number changes: it is taken from the language's sub-range.

Marking language-specific errors is justified, but not always. The criterion
is simple: if the error is formulated and fixed the same way in two languages
— it is universal, do not mark the specifics. If the formulation or the cause
is specific to a language — it must be marked, otherwise a universal code will
come to mean different things in different compilers, and that is worse than
an extra thousand.

Python shows that marking is justified: mutable defaults, a bare except,
shadowing builtins, f-strings — these are not "a semantics error in general"
but Python specifics. There is nothing like this in Sierp or Rust, and
squeezing them into a common S000xx would be a lie.

Sierp shows the opposite: almost everything written fell into universal
formulations (module, function, type, loop, enum). There is nothing to mark as
specific yet — and that is normal, not an omission.

The risk of marking — a proliferation of twin codes: "name not defined" in
Python, Rust, Zig with different numbers, although the meaning is one.
Therefore language-specific codes are created only where, without them, a
universal code would start lying. Everything else — into the universal blocks
of the letter.

The practical rule: universal by default; language-specific an exception with
a justification "why it did not fit the universal one". Then the document does
not bloat, and there are no conflicts.

The range for all languages: X49000–X79999 (31,000 codes per letter). A
thousand per language:

- Sierp/Sierp-T — X49000–X49999
- Python — X50000–X50999
- C/C++ — X51000–X51999
- Rust — X52000–X52999
- Zig — X53000–X53999
- Lua — X54000–X54999
- Java — X55000–X55999
- reserve — X56000–X79999

Rules:

- Universal codes live outside this range, in the ordinary blocks of the
  letter.
- A language-specific code is not reused for another language: each language
  has its own sub-range.
- The same meaning in different languages — different codes (for example,
  "mutable default" for Python — S50001; for another language, if it appears —
  its own number in that language's thousand).
- A language grows upward, into the free numbers of its thousand. On overflow
  — a separate decision (trim some language or extend the range); existing
  codes are not shifted.
- While a language is not defined — a reserve; codes are not occupied.

## 2.13. Python-specific codes (initial)

S — semantics, Python:

- S50000 — fallback: a semantics error specific to Python, not classified more
  precisely.
- S50001 — a mutable default value (def f(x=[]), def f(x={}), def f(x=set())).
- S50002 — a bare except: catches all exceptions.
- S50003 — shadowing a built-in name (sum = 0, list = ...).
- S50004 — a name is not defined (in a Python context: not in scope, not in
  builtins, not in the module).
- S50005 — the call arguments do not match the definition in this file (the
  number, the names, extra ones).
- S50006 — code after return/break/continue is unreachable (in a Python
  context).
- S50007 — a repeated definition of a function/class in one scope.
- S50008 — defined but not used (a variable, an import, a function).
- S50009 — a variable in an f-string is not declared.
- S50010 — a variable in an f-string is not a string.
- S50011 — comparison with None via ==/!= (a style issue, but semantically
  significant in Python).
- S50012 — comparison with True/False via ==.

N — not supported, Python target:

- N50000 — fallback: not supported in the Python target, not classified more
  precisely.
- N50001 — an arbitrary goto (labels/jumps) is inexpressible in Python.
- N50002 — a struct by value (passing/returning) is not supported in the
  Python target.
- N50003 — a nested struct field deeper than 1 level is not supported in the
  Python target.
- N50004 — long is not supported in this position in the Python target.

L — lexer, Python:

- L50000 — fallback: a lexical error specific to Python, not classified more
  precisely.
- L50001 — mixing tabs and spaces in indentation (a dangerous style, not yet
  TabError).
- L50002 — a line longer than the max_line limit (informational, a setting).

P — parser, Python:

- P50000 — fallback: a syntax error specific to Python, not classified more
  precisely.
- P50001 — an unclosed bracket/string in a Python context (if it needs to be
  distinguished from the general P).
- P50002 — a wrong indentation (IndentationError, not TabError).

W — warning, Python:

- W50000 — fallback: a warning specific to Python.
- W50001 — an unused variable (if we decide to keep it in W rather than in S).
- W50002 — an unused import.

I — info, Python:

- I50000 — fallback: info specific to Python.
- I50001 — a token (if it needs to be separated from the general I).
- I50002 — traversing an AST node.

D — debug, Python:

- D50000 — fallback: debug specific to Python.
- D50001 — the position and text of a token.
- D50002 — the type of an expression.

Important: some of the codes from sema/lexer/linter are in fact universal
(names, arguments, duplicates) — they must stay in the ordinary S000xx/W025xx,
not be dragged into the Python thousand. Only what is genuinely specific goes
into the Python thousand: mutable defaults, a bare except, shadowing builtins,
f-strings, goto inexpressibility, struct-by-value, a long line, mixed
indentation.

## 2.15. The range X80000–X89999 (10,000 codes) is reserved.

## 2.16. Sierp-specific codes (reserved in advance)

The range: X49000–X49999 (1,000 codes per letter).

---

# Part III. Codes of service tools

## 3.1. adapter (AD):

- AD00000 [error] — the role is not connected or the method is unavailable
- AD00001 [warning] — several candidates for the role; the best one was chosen
- AD00002 [info] — the module is not classified

## 3.2. debug (DB):

- DB00000 [error] — the session is not created or the stage is unavailable
- DB00001 [warning] — a breakpoint on a skipped stage
- DB00002 [info] — the stage is not part of the project's pipeline

## 3.3. linter (the ST series — style):

- ST00000 [error] — the file cannot be read or parsed
- ST00001 [warning] — a function/method name is not snake_case
- ST00002 [warning] — a class name is not PascalCase
- ST00003 [info] — a constant is not in UPPER_CASE
- ST00004 [info] — trailing whitespace
- ST00005 [warning] — too many consecutive empty lines
- ST00006 [warning] — comparison with None via ==/!=
- ST00007 [info] — a comment with TODO/FIXME
- ST00008 [warning] — the file does not end with a newline
- ST00009 [info] — comparison with True/False via ==

## 3.4. formatter (the FM series):

- FM00000 [error] — a rollback: an edit broke the syntax
- FM00001 [fix] — trailing whitespace removed
- FM00002 [fix] — empty lines reduced to the limit
- FM00003 [fix] — leading tabs replaced with spaces
- FM00004 [fix] — a newline added at the end

---

# The full list of codes

N00000 — fallback (not classified).
N10001 — for.
N10002 — loop.
N10003 — switch.
N10004 — match.
N10005 — const.
N10006 — const fn.
N10007 — let mut.
N10008 — lambda.
N10009 — let rec.
N10010 — struct does not parse.
N10011 — enum does not parse.
N10012 — module does not parse.
N10013 — impl.
N10014 — break.
N10015 — continue.
N10016 — static assert.
N10017 — a comptime block.
N11001 — an unknown attribute.
N20001 — a type is not supported (Sema).
N20002 — a parameter/return type is not supported.
N20003 — a function is not supported (Sema).
N20004 — struct is not supported (Sema).
N20005 — enum is not supported (Sema).
N20006 — module is not supported (Sema).
N20007 — std::/lib:: is not supported.
N20008 — searching the project's modules is not supported.
N20009 — the enum is unknown (Sema).
N30001 — struct is not supported (IRGen).
N30002 — enum is not supported (IRGen).
N30003 — module is not supported (IRGen).
N30004 — an AST node is not supported.
N30005 — an expression is not supported.
N30006 — an expression is not a string.
N40001 — the lib:: module is not found.
N40002 — a circular import of lib::.
N50001 — an IR node is not supported.
N50002 — a function is not supported (Codegen).
N50003 — more than N argument slots.
N50004 — more than N parameter slots.
N50005 — an operator is not supported for the type.
N50006 — an IR instruction is not supported.
N50007 — a struct by value.
N50008 — a nested field deeper than 1 level.
N50009 — long in a position.
S00000 — fallback.
S00001 — the std module is not found.
S00002 — a wrong number of arguments to a builtin.
S00003 — a duplicate function.
S00010 — no main.
S00015 — break/continue outside a loop.
S00020 — type incompatibility.
S00030 — a duplicate import alias.
S00031 — a duplicate name from ::{}.
S00032 — a name from ::{} conflicts.
S00033 — a duplicate let.
S00034 — a duplicate parameter.
S00035 — a variable in an f-string is not declared.
S00036 — a variable in an f-string is not a string.
S00088 — a duplicate variant/value of an enum.
S00089 — the variant is not found.
S00090 — a duplicate case in switch.
S00091 — an overlap/duplicate in match.
S00092 — a wrong match key.
S00093 — a shape mismatch of tensors.
S00094 — a mismatch of s?.
S00095 — the constraint c? is not satisfied.
S00096 — the type in a let annotation does not match.
S05501 — a duplicate parameter (if the Parser checks).
S07501 — the test is semantically wrong.
P00000 — fallback.
P00001 — token X expected.
P00002 — the end of a statement was expected.
P00003 — an expression was expected.
P00004 — a closing bracket was expected.
P00005 — an identifier was expected.
P00006 — an unexpected token.
L00000 — fallback.
L00001 — an unexpected character.
L00002 — an unterminated block comment.
L00003 — an unterminated string.
L00004 — a wrong escape.
L00005 — a wrong numeric literal.
L00006 — a wrong float suffix.
A00000 — fallback.
A00001 — platform-specific.
A00002 — S-32-specific.
A00003 — S-T-27-specific.
A00004 — bare-metal-specific.
A00005 — x86_64-specific.
A00006 — ARM-specific.
R00000 — fallback.
R00001 — division by zero.
R00002 — out of bounds.
R00003 — a null pointer.
R00004 — stack overflow.
R00005 — step 0 in for step.
R00006 — a wrong length of T[] as T[N].
R00007 — assert failed.
R00008 — invalid UTF-8 in u8[] as str.
R00009 — NaR as an if condition.
W00000 — fallback.
W00501 — a suspicious token.
W01501 — an unused attribute (Parser).
W01502 — an empty block.
W02501 — an unused variable.
W02502 — a duplicate key covered by a wildcard.
W02503 — an unused attribute (Sema).
W03501 — dead code after return.
W04501 — an implicit type conversion.
W05501 — the target platform is not fully supported.
W05502 — some modules were not built.
W05503 — the linker emitted a warning.
W05504 — a file/module-level pragma was not applied.
W05505 — an attribute does not apply on the platform.
W06501 — a slow test.
W07501 — a node without a position.
W08501 — an obsolete flag.
I00000 — fallback.
I00501 — a token (Lexer).
I01501 — entering a production (Parser).
I02501 — entering a node (Sema).
I03501 — generating a function (IRGen).
I03502 — generating an IR instruction (IRGen).
I04501 — generating an ASM instruction (Codegen).
I05501 — a transition between levels (Compiler).
I06501 — a test passed (Tests).
I07501 — traversing a node (AST).
I08501 — parsing a flag (CLI).
D00000 — fallback.
D00501 — the position and text of a token (Lexer).
D01501 — the call stack of productions (Parser).
D02501 — the type of an expression (Sema).
D03501 — the contents of an IR instruction (IRGen).
D04501 — registers and operands (Codegen).
D04502 — the layout of local variables (Codegen).
D05501 — the state between levels (Compiler).
D06501 — the result of a test (Tests).
D07501 — the structure of a node (AST).
D08501 — the parsed flags (CLI).
T00000 — the general trace-id.
T00001, T00002, ... — trace-ids of specific inputs.

---

# Part IV. Codes of service tools — ST, FM, AD, DB, CP (and future
two-letter series, if they appear). Here all service tools and their codes are
described in more detail, not only the compiler-embedded ones.

## 4.1. Pipeline codes — what lives in pipelines/: cleaner, dedup,
dialog_maker, inspector, lang_filter, launcher, markup, sampler, splitter,
stats, topic, writer. Two- or three-letter series per tool make sense here, or
one common PL series with sub-ranges. To decide: a common PL, or a letter per
pipeline.

## 4.2. Editor and module codes — editor_modules/: codegen, ir, irgen, module,
templates, plus editor_modules/__init__.py. ED or EM make sense. Some codes
from here may fall into the universal ones (for example, "not supported" — N,
"syntax" — P).

## 4.3. Neural-network module codes — llm/: tiny_llm, chat. NN and AI make
sense.

# Part VI. Codes of Tools.

## 4.4. Codes of the learning part (lessons/learn), codes of libraries (std,
lib), codes of data — each has its own diagnostics. Or all of these are tools.

## 4.5. Core and infrastructure codes — core/: config, contractor, menu,
registry, selftest, plus diagnostics in the root, router, inventory, docgen,
main, bundle. CR (core), CF (config), CT (contractor), etc. make sense — as
they appear.

## 4.6. General rules — universal codes are taken from Part I regardless of
the module; two-letter ones — only where there is no universal equivalent;
five-digit width and growth windows everywhere.

---

This document describes the codes that may be used in individual tools, but it
does not describe the specific tools. It does not know, and must not know, what
is implemented in which tool and what is not. N10001 — "for is not supported".
In tool X, for is implemented — N10001 is not emitted. In tool Y it is not
implemented — N10001 is emitted. The document describes the code, not the state
of the tool.

This document is edited and extended as work proceeds.
