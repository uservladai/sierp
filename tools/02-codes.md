# Diagnostic mnemonics: philosophy and general specification

## Preamble

This document is a layer on top of the document "Codes for the developer and
the programmer". The first document is the registry of codes: numbers, ranges,
descriptions. This document is the wrapper: subsystem, category, mnemonic, and
the rules that make diagnostics more informative. The layer covers everything:
compiler pipelines, service tools, data pipelines, the editor, LLM, the core
and infrastructure.

### Why

- One source of truth for the codes — the first document. This one does not
  duplicate, it layers on top.
- Less confusion: if the codes live in two places, they will diverge. In one
  place — they will not.
- The layer is preserved: subsystem, category, mnemonic, rules — everything
  that makes diagnostics more informative.
- An explicit connection: "this document is a wrapper over the first one", so
  the reader knows where to look for what.
- A single format for all subsystems: the compiler, linter, formatter,
  adapter, debug, compiler, pipeline, editor, LLM, core — all use one
  @-format.

The code number (N10001, S00033, R00001, ST00001, FM00001, AD00001, DB00001,
CP00001, etc.) is taken from the first document and is not redefined here.
This document adds a subsystem, a category and a mnemonic to the number
without changing it. This makes the diagnostics readable (the mnemonic),
groupable (the category) and machine-processable (the full code), while the
number remains a stable identifier.

---

# Part I. Philosophy

## 1.0. What a mnemonic is

A mnemonic is the name of an error. The word "name" is not used as a term in
this document by itself: there are names of program entities (variables,
functions, modules) and names of categories, and mixing them with the name of
an error is inconvenient. The mnemonic is unique: one error — one mnemonic.
It is made for memorizing and searching (grep), and is not an identifier in
the strict sense — the identifier is the number.

## 1.1. The three audiences of diagnostics

A tool's diagnostics serve three audiences, and each has its own requirements.

The programmer writes code and sees the message on stderr. They need the
precise location (file:line:column), an understandable text, and an indication
of who is at fault — themselves, the tool, or the architecture. They do not
need internal codes, trace-ids, or the structure of the IR.

The tool's developer implements the pipeline passes or the service modules.
They need a stable code for tests, a mnemonic for searching the sources, a
category for grouping, a trace of the pass through the levels, and context (an
AST node, an IR instruction, a register, a pipeline stage). They need a log,
not a message.

Tools — linters, IDEs, CI, statistics gathering, orchestrators — read the
code, not the text. They need a machine-processable format, stable
identifiers, and a split by severity, subsystem and platform.

One format serves all three audiences by separating the code from the
message: the code — for tools and the developer, the message — for the
programmer.

## 1.2. What is bad and what is good

Bad — only the number. S00033 is stable and short, but unreadable: the
developer cannot understand it without the registry, the tool cannot group by
it, the programmer understands nothing.

Bad — only the text. "duplicate let in one scope" is clear to a human, but
unstable (the text changes during editing), ambiguous (different codes can
produce the same text) and not machine-processable.

Bad — only the mnemonic. duplicate_let is readable and stable, but carries no
severity, subsystem or platform. Axes are needed.

Good — the full code plus the message. The code carries all the axes in a
structured form; the message is human text. Each audience takes its own.

## 1.3. The format of the code

```

Subsystem@Number@Category@mnemonic

```

Example: Sema@S00033@ident@duplicate_let.

The subsystem (Sema) — the level where the diagnostic fired. The number
(S00033) — the kind letter plus five digits (or a two-letter series plus five
digits for service tools), taken from the registry of codes (the first
document), unique within the subsystem and the kind. The category (ident) — a
group within the subsystem. The mnemonic (duplicate_let) — the precise label
of the error: one error — one mnemonic, it does not change when the message
text is edited.

The full diagnostic line:

```

Sema@S00033@ident@duplicate_let: duplicate let in one scope: variable x
already declared

```

The code (Sema@S00033@ident@duplicate_let) is stable, short and
machine-processable. The message (duplicate let in one scope: variable x
already declared) is precise, understandable and localizable.

The alphanumeric part of the code (S00033, ST00001, FM00001, AD00001, DB00001,
CP00001) fully matches the codes of the first document. The @-format is the
wrapper for the subsystem, the category and the mnemonic; the number does not
change.

## 1.4. Why all four parts are mandatory

The subsystem separates the levels. The same defect can fire at different
levels, and the subsystem shows where exactly it fired. Without it the number
would be global, and global numbers run out.

The number gives a stable identifier for tests and references. The mnemonic
may be refined, the number may not: a test references the number, the
documentation references the mnemonic, the programmer reads the message.

The category gives grouping for filtering and statistics. The query "show all
errors of category type in Sema" is only possible by category: grouping by
subsystem is too coarse, by mnemonic — too fine.

The mnemonic gives the readability of the code without the registry. S00033
says nothing; Sema@S00033@ident@duplicate_let says everything.

Each part answers its own question: where (the subsystem), what the error is
(the number and the mnemonic), which class it belongs to (the category).
Remove any one — you lose an axis.

## 1.5. The mnemonic and the message are not competitors

The mnemonic is in the code, for identification; the message is in the text,
for explanation. Both are needed and both are used: the developer searches by
the mnemonic (grep duplicate_let), the test checks by the number
(assert code == "S00033"), the tool filters by the category
(category == "ident"), the programmer reads the message.

The mnemonic does not replace the message: duplicate_let does not say which
variable. The message does not replace the mnemonic: "duplicate let in one
scope" is unstable and ambiguous. Together — a complete diagnostic.

## 1.6. Why four components, not five

A fifth component would either duplicate one of the existing axes or be
another grouping (a subcategory within ident — ident/param, ident/local). But
a subcategory is a refinement of the category, and its place is in the
registry of codes, not in the line format. The format must stay short: four
components are enough for all three audiences.

The four components are four orthogonal axes (where, identifier, class,
label), not four levels of nesting. The category is not "finer" than the
mnemonic and not "coarser" than the number — it is about something else: not
"what the error is" but "which class it belongs to".

If refinement is needed, it goes into the mnemonic:

- Sema@S00033@ident@duplicate_let_param
- Sema@S00033@ident@duplicate_let_local

The mnemonic is, after all, "what exactly". Refinement in the mnemonic is
natural.

---

# Part II. The axes of classification

## 2.1. The subsystem — where it fires

The subsystem is the first component of the code; it answers the question of
at which level the diagnostic fired. The list of subsystems is fixed; each has
its own range of numbers in the registry (the first document).

Compiler subsystems:
Lexer — splits into tokens, kind L. Parser — builds the AST, kind P or N.
Sema — semantic analysis, kinds S, N, A. ModLoad — module loading, kind N.
IRGen — IR generation from the AST, kind N. Ir — IR checking and
optimization, internal kinds. Optimizer — optimization, internal kinds.
Codegen — target code generation, kind N. AST — AST utility routines,
internal. Cli — flag parsing, kind C. VM — execution, kind R. Types — the
common type system, kind S. Tests — the test infrastructure, internal.

Service subsystems:
Linter — style and conventions, series ST. Formatter — edits, series FM.
Adapter — module binding, series AD. Debug — step-through viewing, series DB.
Compiler — pipeline orchestration, series CP.

Pipeline subsystems:
Pipeline — the common data-processing subsystem, with subcategories per tool
(cleaner, dedup, dialog_maker, inspector, lang_filter, launcher, markup,
sampler, splitter, stats, topic, writer). Series PL (or sub-series, if
needed).

Editor subsystems:
Editor — the editor and the buffer, series ED. EditorModules — editor modules
(codegen, ir, irgen, module, templates), series EM or common ED.

LLM subsystems:
LLM — neural-network modules (tiny_llm, chat, training, dialogs), series NN
or AI.

Core and infrastructure subsystems:
Core — config, contractor, menu, registry, selftest, series CR or separate
ones (CF, CT, CM, CG, CS). Router — routing, series RT. Inventory —
inventorying, series IV. DocGen — documentation generation, series DG.
Bundle — folder copying, series BD. Diagnostics — common diagnostics,
series DI.

The subsystem in the code is a name, not a letter. It is longer, but
unambiguous: Sema@S00033@… reads immediately; G@S00033@… requires decoding.
The code's length is not critical — it is not for the programmer.

## 2.2. The kind — what kind of diagnostic it is

The kind is the letter in the number (or the first part of a two-letter
series); it answers the question of who is at fault and what kind of message
this is.

Error kinds. N — not supported: the tool recognized the construct but cannot
process it; the tool is at fault, not the programmer. S — a semantic error:
the programmer violated rules the tool knows how to check. P — a syntax
error: the parser knows how, but the input is wrong. L — a lexical error: the
lexer did not recognize the input. A — architecturally not applicable: the
tool knows the architecture and knows that the entity belongs to a different
one; it is neither "under-implemented" nor the programmer's fault. R —
runtime: an execution error, detected by the VM, not the compiler, but part
of the unified code system.

Warning and information kinds. W — a warning: not an error, but the
programmer should know; output to stderr, to the log — with context. I —
info, "I am here", for tracing, only in debug mode. D — debug, concrete values
(registers, operands, layouts), only in debug. T — trace, the chain of passing
with a trace-id, ties messages to one input, only in debug.

Service series. ST — linter. FM — formatter. AD — adapter. DB — debug. CP —
compiler. Two-letter series are used only where the meaning is tied to the
tool and has no universal equivalent among the single-letter kinds. If an
error fits a single-letter kind — the letter is taken, regardless of the
module in which it fired.

The reserved kinds are declared, but codes under them are introduced as the
corresponding subsystems appear: E — environment, C — configuration, M —
migration, F — FFI, G — GPU, H — hardware, O — optimization, V —
verification, B — backend, K — kernel, Q — query, U — unsafe, X —
experimental, Y — deprecated, Z — the full reserve.

A reserved kind is not a dead constant but a boundary: when a subsystem
appears, the kind is activated without revising the format. Reserving is a
data model, decided up front.

## 2.3. Severity — derived from the kind

Severity is not stored separately; it is derived from the kind: N, S, P, L, A,
R — error; W — warning; I — info; D — debug; T — trace; ST, FM, AD, DB, CP —
per their series' tables (error/warning/info/fix). This is a rule, not an
axis: if severity were stored separately, inconsistency would become possible
(kind N, but severity warning — what does that mean?). Deriving from the kind
excludes inconsistency.

## 2.4. The category — a group within the subsystem

The category is the third component of the code; it does not identify the
error (that is done by the number and the mnemonic), it groups it — it
answers the question of which group within the subsystem the error belongs
to. Categories are specific to the subsystem.

A category (ident, type, module) is not the name of a specific error and not
a mnemonic. It is a class, a grouping:

- The mnemonic is unique: one error — one mnemonic. duplicate_let is exactly
  one diagnostic.
- The category is not unique: under ident there are duplicate_let,
  undefined_name, duplicate_param, shadowing and dozens more mnemonics. The
  category is a set, not an element.

Therefore the category cannot be a "fifth level" next to the mnemonic: it does
not answer "what the error is", it answers "which class it belongs to". It is
a different axis, not another link in the same chain.

Sema — categories: type (incompatibility, conversion, the Tensor element
type), ident (duplicates, not found, shadowing, a duplicate parameter),
module (import, conflict, circular), flow (break outside a loop, unreachable
code), attr (duplicates, a wrong entity, non-applicability), entry (main +
#[entry], no entry point), tensor (shapes, dimensions, constraints),
interface (a method not implemented, a signature), enum (a duplicate variant,
a variant not found), match (duplicates, overlap, a wrong key), const
(overflow, division by zero), ffi (a wrong extern, an incompatible type),
unsafe (unsafe blocks), builtin (built-in functions: arity, argument types).

Parser — categories: decl (func, let, struct, enum), expr (expressions),
stmt (if, while, for, switch, match), type (types in annotations), attr
(attributes), module (module/import).

Lexer — categories: char (an unexpected character), string (an unterminated
string, escapes), comment (an unterminated comment), number (a wrong numeric
literal).

Codegen — categories: ir (an IR node), func (a function), slot (argument/
parameter slots), op (an operator), long (long in a position), field (a
struct field).

IRGen — categories: stmt (an AST node, statement), expr (an AST node,
expression), decl (a declaration), module (a module).

ModLoad — categories: std (std:: modules), lib (lib:: modules), project (the
project's modules), cycle (circular imports).

VM — categories: arith (division by zero, step 0), memory (bounds, null,
UTF-8, slice length), stack (stack overflow), assert (assert failed), nar
(NaR in if).

A (architecture) — categories: addr (addrN), s32 (S-32-specific), st27
(S-T-27-specific), platform (the platform in general).

T (trace) — categories: the same as those of the subsystems where tracing
fires (decl, expr, stmt, type, attr, module, ir, asm).

Linter (ST) — categories: names (functions, classes, constants), blanks
(empty lines), trailing (trailing whitespace), comparisons (None, True/False),
todo (TODO/FIXME), eof (a newline at the end).

Formatter (FM) — categories: trailing (trailing whitespace), blanks (empty
lines), tabs (leading tabs), eof (a newline at the end), backup (a backup).

Adapter (AD) — categories: role (the role is not connected), discover
(several candidates), import (the module is not classified).

Debug (DB) — categories: session (the session is not created), breakpoint (a
breakpoint), stage (the stage is not in the pipeline).

Compiler (CP) — categories: pass (a pass not connected), syntax (syntax),
pass_fail (a pass failure).

Pipeline (PL) — categories: by stage (clean, dedup, dialog, markup, sampler,
splitter, stats, topic, writer, inspect, filter, launch).

Editor (ED) — categories: buffer (the buffer), clipboard (the clipboard),
format (formatting), module (modules).

LLM (NN) — categories: model (the model), token (tokenization), dialog
(dialog), training (training), inference (generation).

Core (CR) — categories: config (config), contractor (structure), menu (the
menu), registry (the registry), selftest (self-tests).

The list of categories grows as needed. The category is not a code but a
grouping; extending it does not break existing codes.

## 2.5. Additional axes in the diagnostic text

The code holds the subsystem, the number, the category and the mnemonic. The
diagnostic text may carry additional axes for completeness. The extended line
format for logs and tools:

```

[platform] [subsystem@number@category@mnemonic]: message

```

Example: [x86_64] Sema@S00033@ident@duplicate_let: duplicate let in one
scope: variable x already declared.

The platform (x86_64, arm64, s-32, s-t-27) is needed when the diagnostic
depends on the target platform (A kinds). The output mode (error / warning /
info / debug / trace) is derived from the kind. The tool's version — in the
log header, not on every line. The platform is not stored in the code: the
code is one for all platforms; the difference lies in the message text and in
whether the code fires. The platform in the log — for grouping by target.

---

# Part III. The connection to the registry of codes

## 3.1. The registry is the source of the numbers

The code numbers (N10001, S00033, R00001, ST00001, FM00001, AD00001, DB00001,
CP00001, etc.) live in the document "Codes for the developer and the
programmer". This document does not redefine numbers, does not introduce its
own ranges, does not distribute codes across categories. The number is taken
from the registry as is.

## 3.2. The wrapper — a layer over the registry

The @-format (Subsystem@Number@Category@mnemonic) is a wrapper over the
number. It adds the subsystem, the category and the mnemonic without changing
the number. The number — from the registry; the wrapper — from this document.

## 3.3. What to look for where

- The number, the range, the description of a code — in the registry ("Codes
  for the developer and the programmer").
- The subsystem, the category, the mnemonic, the line format, the rules of
  application — in this document.

The registry answers "what is this code and what is its number". This
document answers "how to make the code more informative (subsystem, category,
mnemonic) without changing the number".

---

# Part IV. The rules of application

## 4.1. One list of the known per level

At every level of the tool there is one list of the known: the tokens handled
in the parser, known_types and known_functions in Sema, the AST/IR nodes
handled in IRGen/Codegen, the known roles in Adapter, the known stages in
Debug. Whatever is not in the list — code N (not supported). Implemented it —
add it to the list, the N disappears. No second "not supported" list, no
flags, no "under-implemented". Headroom constants (max_arg_regs = 6) stay and
are used as boundaries: up to max_arg_regs — I can, beyond — N.

## 4.2. N — about the tool, S/P/L — about the program, A — about the
architecture

The programmer sees the kind and immediately understands who is at fault: N —
the tool cannot (not the programmer's fault), S/P/L — the programmer violated
the rules, A — the architecture is wrong (neither the programmer's fault nor
"under-implemented"). The text of N: "X is not supported", without "in this
version", without "yet". The text of S/P/L — the specific error. The text of
A: "X is not supported on this architecture".

## 4.3. The order of type checks: A → N → S

When checking a type (a let annotation, a parameter, a return), the order is
strictly this. First A: if the name is architecturally inapplicable (addrN on
x86_64, S-32-specific, S-T-27-specific) — A, do not check further. Then N: if
the name is not in known_types — N (not supported). Then S: if the name is
known but the rules are violated (an incompatibility) — S.

Justification: A is about the architecture, N is about the tool. If a
construct is architecturally inapplicable, that is a stronger claim than "not
supported", and it must fire first; otherwise addr64 would fall into N and
the A/N boundary would blur.

## 4.4. The N/S boundary — where Sema has the full list

The boundary passes where Sema has a full (closed) list — S; where it does
not (an open list) — N.

std:: — a closed list. Sema knows all std modules that are implemented (io,
string, math, memory) and that are declared (collections, time, random,
error, sync, net, fs, process, thread, charset, format, log, test, bench).
import std::foo — S (the programmer is wrong: std::foo is a typo or a
non-existent module; Sema does not know such a module at all).
import std::collections — N (the module is declared but not implemented: Sema
knows it is declared, but cannot process it).

lib:: — an open list: Sema knows no lib module, hence lib — N.

A project module (no prefix) — an open list: searching the project's modules
is not implemented, hence — N.

## 4.5. N ↔ S at implementation time: two edits

This is not "N moving into S", but two independent edits in the same tool,
when the construct is implemented in it. The N code records the current state
of a specific tool, not of the language.

When implementing a construct in this tool: remove the throw Nxxx where it
was; if a semantic check is needed — add add_error("Sxxx", …) to Sema of the
same tool.

In another tool — its own state: Nxxx may remain (the construct is not
implemented), be absent (the construct is implemented, Sxxx added), or be
neither (the tool was written with the construct from the start).

The rule for one tool: implement a construct — two edits. Forgot the first —
Nxxx keeps firing and the construct does not work. Forgot the second — the
construct works but without the semantic check. Both are mandatory.

## 4.6. The position in the IR — decided right away

The position (line, column) is added to the base IR node right away: it is a
data model. Postponing it "until later" means rewriting all the IR nodes plus
IRGen and Codegen. The cost now — an hour or two for all the nodes and IRGen;
the benefit — the N errors of Codegen show the real position in the source,
not <codegen>:1:1. The programmer sees N52001: more than 6 argument slots not
supported, foo.sie:5:10 and understands where exactly.

The rule: the IR node has the fields line and column; IRGen fills them at
generation; Codegen reads them on an error. All the N codes of Codegen use
the real position.

## 4.7. Output modes

By default, N, S, P, L, A, R, W are output. --debug-trace adds I, D, T.
--no-warnings removes W, --no-arch — A, --only-errors leaves only N, S, P, L,
A, R.

W is output to stderr always (the programmer needs to know that an attribute
was not applied). I, D, T — only in debug. N, S, P, L, A, R — errors, output
always.

The service series (ST, FM, AD, DB, CP) are output by their own rules: FM —
as "fix" (edits), ST/AD/DB/CP — as error/warning/info.

## 4.8. The trace-id

The trace-id is per input (a file, a compilation, a pipeline run, a debug
session), not per event. In Compiler::compile — one trace_id for the whole
input, incremented at the next input. All messages of one input — with one
trace_id. This ties the messages of one input together: one can see up to
which level it reached and where it was lost.

The format of a trace message:

```

[subsystem@T<trace-id>@category@mnemonic]:

```

Example: Parser@T00001@stmt@parse_statement: parse_statement, Tok::FOR.

Tracing has the same components as diagnostics: the subsystem, the number
(the T kind, the trace-id), the category, the mnemonic. The category is the
same as that of the subsystem (decl, expr, stmt, …). The mnemonic is the name
of the event (parse_statement, emit_ir, gen_asm). Therefore
Sema@T00001@decl@visit_func reads the same way as
Sema@S00033@ident@duplicate_let: the subsystem Sema, the kind T, the trace-id
00001, the category decl, the event visit_func.

## 4.9. W — a warning, output always

W — a warning: not an error, but the programmer should know. Output to stderr
always (for the programmer) and to the log with --debug-trace (for the
developer, with context).

Example: an attribute is declared in the language but is not applicable on
the target platform. The list of attributes and platforms — in known_attrs
(the unified list of known attributes with an indication of the platforms
where each applies). An unknown attribute — N (not supported). Declared but
not applicable on the platform — W (it parses, ignored with a warning).
Applicable — applied.

## 4.10. Universal codes — everywhere; series — only where there is no
universal one

If an error fits a single-letter kind (N, S, P, L, A, R, W, I, D, T) — the
letter is taken, regardless of the module in which it fired: in the compiler,
a pipeline, a neural-network module, the editor, a service tool. A two-letter
series is used only where the meaning is tied to the tool and has no
universal equivalent. This rule is against duplicates: the same meaning must
not appear under different names in different series.

---

# Part V. Summary

## 5.1. What this document adds to the registry

The registry ("Codes for the developer and the programmer") — the numbers,
the ranges, the descriptions. This document — the wrapper: the subsystem, the
category, the mnemonic, the line format, the rules of application. The number
— from the registry; the wrapper — from here. Together — a complete
diagnostic: a stable number, a readable mnemonic, a groupable category, a
machine-processable format.

## 5.2. What to look for where

- The number, the range, the description — the registry.
- The subsystem, the category, the mnemonic, the format, the rules — this
  document.

## 5.3. Examples

- Sema@S00033@ident@duplicate_let: duplicate let in one scope: variable x
  already declared — Sema, code S00033 (from the registry), category ident,
  mnemonic duplicate_let.
- Parser@N10001@decl@for: for not supported — Parser, code N10001 (from the
  registry), category decl, mnemonic for.
- VM@R00001@arith@div_by_zero: division by zero — VM, code R00001 (from the
  registry), category arith, mnemonic div_by_zero.
- Linter@ST00001@names@func_not_snake_case: function name is not snake_case —
  Linter, code ST00001 (from the registry), category names, mnemonic
  func_not_snake_case.
- Formatter@FM00001@trailing@strip_trailing: trailing whitespace removed —
  Formatter, code FM00001 (from the registry), category trailing, mnemonic
  strip_trailing.
- Adapter@AD00001@discover@multiple_candidates: multiple role candidates, best
  chosen — Adapter, code AD00001 (from the registry), category discover,
  mnemonic multiple_candidates.
- Debug@DB00001@breakpoint@bp_on_missing_stage: breakpoint on missing stage —
  Debug, code DB00001 (from the registry), category breakpoint, mnemonic
  bp_on_missing_stage.
- Compiler@CP00000@pass@pass_not_connected: pass not connected — Compiler,
  code CP00000 (from the registry), category pass, mnemonic
  pass_not_connected.
- Pipeline@PL00001@clean@empty_line: empty line after cleaning — Pipeline,
  code PL00001 (from the registry), category clean, mnemonic empty_line.
- LLM@NN00001@token@unknown_token: unknown token in input — LLM, code NN00001
  (from the registry), category token, mnemonic unknown_token.

## 5.4. What is not described here

The specific codes, the ranges, the distribution over subsystems — in the
registry. Once a code is added to the registry, it is automatically available
in the @-format (subsystem, category, mnemonic — per the rules of this
document).

Why: one source of truth for the codes — the registry. Less confusion, an
explicit connection, the layer is preserved (subsystem, category, mnemonic,
rules).

---

This document describes the layer over the registry of codes, but it does not
describe specific tools and does not duplicate the registry. N10001 — "for is
not supported". In tool X, for is implemented — N10001 is not emitted. In tool
Y it is not implemented — N10001 is emitted. The document describes the code,
not the state of the tool.

This document is edited and extended as work proceeds.
