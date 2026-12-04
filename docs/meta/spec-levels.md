# Spec Levels: How the Specification Develops

**Status:** methodology (not part of the specification itself).
**Audience:** contributors and editors of the spec.
**Path:** `docs/meta/spec-levels.md`

This document describes how the Sierp/Sierp-T specification develops from
"what and why" to "how it works inside and how to use it", and how levels of
elaboration coexist without collapsing into one unreadable file. It is
methodological: it describes no specific part of the language; it defines a
frame applicable to any part (types, syntax, semantics, control flow, memory,
etc.).

If you arrived here from the README because a document says "level 2" and you
did not know what that meant — the short answer: **a level denotes the depth
of elaboration of a section, not a "version" of the language.** The rest of
this document is the full answer.

---

## Table of contents

1. [The general principle of evolution](#1-the-general-principle-of-evolution)
2. [Levels 1–6](#2-levels-16)
3. [Summary: what happens to the document at each level](#3-summary)
4. [Why exactly six levels](#4-why-exactly-six-levels)
5. [The sign that the numbering is exhausted](#5-the-sign-that-the-numbering-is-exhausted)
6. [What to do instead of levels 7+](#6-what-to-do-instead-of-levels-7)
7. [What to do with what is already written](#7-what-to-do-with-what-is-already-written)
8. [How this maps onto this repository today](#8-how-this-maps-onto-this-repository-today)

---

## 1. The general principle of evolution

One and the same text cannot serve all levels. The documentation must
**split by audience**, not simply grow:

- Levels 1–2 — the language as a **contract** (what is guaranteed to the
  programmer).
- Levels 3–4 — the language as an **implementation** (how it works inside).
- Levels 5–6 — the language as an **ecosystem** (how it is used in real work).

If this is not done, by level 4 the document becomes unreadable: edge cases
drown in code-generation details, and the principles drown in listings.

---

## 2. Levels 1–6

### Level 1 — what and why (the current state)

**What it is.** The language as a contract in minimal volume: what is
guaranteed to the programmer, which constructs exist, which rules apply, why
it was decided that way. Prose plus edge cases as explanation.

**What it contains.** Statements, decisions, justifications. Cross-references
to other parts, but no duplication. Level 1 is short and self-contained: a
reader who needs only the contract should not wade through code generation
and the registry.

**What it does not contain.** Formal proofs, implementation details, tests,
idioms, the meta level.

**The risk.** Level 1 tends to sprawl: edge cases are added as prose, and
gradually it itself becomes unreadable. The discipline: edge cases at level 1
are only those that cannot be derived from the rule and are therefore needed
by the contract reader. Everything that is derivable — to level 2.

### Level 2 — deepening the semantics (the language as a contract)

**What to do.** Unfold what level 1 stated but did not prove.

**Add.**

- **Formal semantics.** Not "branch X is executed", but a derivation rule:
  how the branch is chosen from the condition's type and the conversion
  rules. Small-step operational semantics (or an equivalent). This is what
  level 1 points to when it says "one conversion rule" — at level 2 the
  reference must lead to a formal rule, not to a paragraph.
- **Exact conversion tables.** For each type — how it is converted to a
  condition, with the edge values (special values, ±0, not-a-numbers). The
  table lives in an appendix to the section, not in the main text.
- **Equivalence relations of forms.** What it means for "form A to be
  equivalent to form B" — and when it is not (side effects, evaluation
  order). This directly answers the places where level 1 states the
  difference "one choice vs several decisions" without formalizing it.
- **The desugaring specification.** The exact rule: what the abbreviated
  form unfolds into, given the types and edge cases. Unreachable branches
  shown as a consequence of desugaring.

**Restructure.** Edge cases of level 1 stop being "edge cases" and become
sections of semantics: "the rule and its consequences". An edge case is what
cannot be derived from the rule; at level 2 one shows what is derivable and
what is an exception.

**The risk.** Formal semantics triples the volume. The decision: move it to a
separate appendix; keep references in the main text. Otherwise level 1 stops
being readable.

### Level 3 — implementation (the language as a compiler)

**What to do.** Separate "what the language guarantees" from "how the
compiler does it". Level 1 has the seeds: "emulated on binary hardware, but
that is an implementation matter". Level 3 unfolds them.

**Add.**

- **Code-generation strategies.** For each construct — how it becomes machine
  code / bytecode: direct generation for the target architecture, emulation
  through other operations, register allocation.
- **The correctness of emulation.** A proof (or at least an argument) that
  emulation preserves observable behavior: the same branches, the same side
  effects, the same order. This answers "if the language states one thing and
  the hardware does another — is the compiler lying?"
- **Optimizations and their boundaries.** What the compiler may optimize
  (unreachable branches under a constant condition), what it may not
  (reordering the evaluation of the condition relative to side effects).
  Explicitly: optimization does not change the semantics stated at levels
  1–2.
- **Diagnostics.** Which edge cases are caught statically, which at runtime,
  which are not caught at all. A separate section: "what the compiler must
  report".

**Restructure.** Everything level 1 says about "matching the hardware" moves
to level 3 entirely; level 1 keeps one phrase — "one semantics, many
implementations" — and the details live here.

**The risk.** Level 3 is bound to a specific VM/architecture. If the VM
changes, level 3 rots. The decision: separate the "general requirements for
implementations" (invariant) from "the implementation for a specific
architecture" (versioned).

### Level 4 — verification and testing (the language as a verifiable object)

**What to do.** Turn edge cases from prose into checkable statements.

**Add.**

- **A test set per decision.** For every item of the decision summary — a
  minimal test case: input, expected result, expected side effect. Especially
  where mistakes are easy.
- **Metatests on consistency.** Tests that check the rule acts the same for
  all kinds of one type — that there is no "second rule", which level 1
  labors to avoid.
- **Tests on the equivalence of forms.** Form A vs form B — absent side
  effects, they must give the same result; a test fixes this.
- **Tests on diagnostics.** What exactly the compiler reports for each error.
  The message is part of the level-2 contract, verified at level 4.

**Restructure.** Edge cases at level 4 stop being prose and become the table
of contents of the test suite: each subsection references a test. Prose stays
as the explanation of "why such a test", but the source of truth is the test.

**The risk.** Tests get tied to the syntax of error messages, which changes.
The decision: test the error class (compile-time / runtime / silence), not
the message text; the text gets a separate, weaker test.

### Level 5 — practice and idioms (the language as a tool)

**What to do.** Add what does not belong in a specification but without which
a programmer will not begin: how to write well.

**Add.**

- **Idioms.** How one writes in this language: which forms fit which
  situations. Each idiom is tied to a level-1–2 decision ("this idiom follows
  from the explicitness of X"), not to personal taste.
- **Anti-patterns.** Habits carried over from other languages, classic
  transition mistakes, how to avoid them.
- **Comparison with other languages.** How the same task is solved in C,
  Rust, Python, ternary predecessors. Not to say "we are better" — so that
  the programmer recognizes a familiar pattern.
- **Recipes.** How exactly to do typical things: check the special value
  before use, distinguish the cases, choose the form.

**Restructure.** The "features and advantages" section turns from
argumentation into a practical guide: advantage → how to use it → when not to.

**The risk.** Level 5 easily slides into taste. The discipline: every idiom
is tied to a level-1–2 decision, not to personal preference.

### Level 6 — the meta level (the language as a project)

**What to do.** Describe how this document lives: how decisions are made, how
they change, how they relate to the paradigm.

**Add.**

- **The decision registry.** Every decision gets an identifier, a status
  (accepted / under discussion / obsolete), a date and a justification. At
  levels 1–2 — a flat list; at level 6 — a journal. Then "decision X was
  rejected" is not a paragraph of prose but a registry entry with the reason,
  findable.
- **The change procedure.** What is needed to change a decision: what
  justification, whose consent, how it propagates to levels 2–5 (semantics,
  implementation, tests, idioms). Example: if form Y is introduced tomorrow,
  what must change in the rules, in the tests, in the idioms.
- **Traceability to the paradigm.** Every decision — with a reference to a
  principle of Part I (freedom / trust / transparency / no magic).
  Systematically, so that one can check: is there a decision that follows
  from no principle? Then it is taste, and that must be admitted.
- **Open questions.** What is deliberately not decided. Level 1 does not ask
  such questions; level 6 records them so they are not lost.

**Restructure.** The decision summary finally splits: at levels 1–2 — the
summary (what is decided), at level 6 — the registry (why, when, by whom,
what next). Two different documents with cross-references, not one.

**The risk.** The meta level tends to bureaucratize. The discipline: entries
only for decisions that can genuinely be revisited; trivialities — no entry.

---

## 3. Summary

| Level | What happens to the document |
|---|---|
| 1 | The current form: "what and why", prose + edge cases as explanation. Stays as is, with editorial fixes. |
| 2 | Formal semantics is added (an appendix); rules unfold into formal rules; edge cases move from "edge" into "semantics". Level 1 references, does not duplicate. |
| 3 | Implementation is added: code-generation strategies, the correctness of emulation, optimization boundaries, diagnostics. "Matching the hardware" moves here entirely. |
| 4 | Edge cases become a test suite; prose remains the explanation of the tests. Metatests on the consistency of rules are added. |
| 5 | Practice is added: idioms, anti-patterns, recipes, comparisons with other languages. "Features and advantages" turns from argumentation into a guide. |
| 6 | The meta level is added: a decision registry with identifiers, a change procedure, traceability to the paradigm. The summary splits into a summary (levels 1–2) and a registry (level 6). |

**The key rule.** The document does not grow downward in one file — it
**splits by audience**, with cross-references. Otherwise by level 4, level 1
becomes unreadable, and by level 6 — unmanageable. Level 1 must stay short
and self-contained: a reader who needs only the contract should not wade
through code generation and the registry.

---

## 4. Why exactly six levels

Levels 1–6 cover the full life cycle of a decision:

- 1–2 — what is decided and why (the contract and the semantics).
- 3–4 — how it is implemented and how it is verified (the compiler and the
  tests).
- 5–6 — how it is used and how it is governed (practice and the meta).

There is nothing further to add to the same object: one operator or one
section of the language has no seventh aspect. There are only two honest
ways to continue, and neither is a "level":

1. **Another part of the language.** Then this is not "Part N, level 7", but
   "Part N+1: another topic". The level numbering within a part is exhausted.
2. **Another axis.** Standardization, education, migration, tooling,
   evolution — these are not levels of detail but stages of a life cycle or
   adjacent topics. Calling them "levels" mixes the axes.

Stretching "level 7 = standardization, level 8 = certification, … level 100 =
enlightenment" is the imitation of structure. The tell: at levels 7+ you
cannot name what exactly is added to the text about the object — only
"around it".

---

## 5. The sign that the numbering is exhausted

The criterion is simple: can you name the sentence of the document that
changes when moving from level N to level N+1?

- Level 1 → 2: yes — the rule gets a formal formulation instead of a
  reference.
- Level 2 → 3: yes — "matching the hardware" unfolds into code-generation
  strategies.
- Level 5 → 6: yes — the summary turns into a registry with identifiers.
- Level 6 → 7: no — no sentence about the object changes; the status of the
  whole document changes (published / not).
- Level 7 → 8: no — the audience changes, not the text.

When the criterion stops working, the level numbering is exhausted.
Continuing it means passing different axes off as one.

---

## 6. What to do instead of levels 7+

Separate three axes and do not number them together:

- **Axis A — the levels of the specification (1–6).** Finite, because one
  object has a finite number of aspects.
- **Axis B — the parts of the language (I, II, III, …).** Other topics.
  Numbered in Roman numerals, so as not to be confused with the levels.
- **Axis C — the life cycle of a document (draft → review → final → standard
  → obsolete).** A status, not a level. One per document, not a hierarchy.

Then "level 7" is simply not needed: standardization is a status change on
axis C, education is a separate document on axis B, migration is an appendix
to a pair of parts. Nothing is lost, nothing is invented.

---

## 7. What to do with what is already written

Development by levels is not only "what to add" but also "how not to drown".
Three concrete moves that lower the cost of change.

### 7.1. Centralize what is cheap to centralize

**The registry of error codes.** The diagnostic codes (S-, N-, R-codes) live
in one place: the number, the kind, the message, where it is used, the
status. Adding a code — one entry, not edits in several places; renaming —
one entry; duplicate checking — automatic.

**Canonical sources.** For what is duplicated between parts (type tables,
conversion tables, decision summaries) — name the canonical source
explicitly and make the other sections reference it rather than repeat it.
Otherwise edits diverge.

### 7.2. Separate the "stable core" from the "experimental"

Not everything in the specification is equally mature. Mark the status of
each section:

- **stable** — compilers must implement it; changes only through an explicit
  procedure;
- **in development** — compilers may skip it; the specification may change;
- **plan** — declared, not implemented, non-blocking.

Then rewriting compilers shrinks: the stable core is not touched, the
experimental is rewritten deliberately.

### 7.3. Accept that compilers are expendable

Rewriting compilers when the specification changes is not a debt but work. It
is a sign that the compilers do their job: they find the holes in the
specification. A compiler that never has to be rewritten is a compiler that
does not check the language but merely repeats it.

What lowers the cost of rewriting:

- **Tests as the contract.** The test suite (level 4) is the executable
  specification; rewriting the compiler is "run the tests", not "re-read the
  prose". Tests survive the rewrite.
- **One compiler is the reference.** A reference implementation (even a slow
  one) — the others are checked against it, not against the prose. A
  divergence is a bug in the compiler or in the specification (and then both
  are fixed).
- **Language versioning.** If the specification has a version (0.9, 1.0), a
  compiler declares "I implement version X" — and the rewrite on upgrade is
  deliberate, not "constant".

---

## 8. How this maps onto this repository today

- `spec/` (Parts I–III of the language) — level 1: statements, decisions,
  justifications.
- `docs/stdlib.md` — level 2 as the upper bound: the modules of § 3–9 carry
  contracts; the modules of § 10 are declared without contracts (their
  contracts will arrive with implementation); the modules of § 11 are
  declared and postponed.
- `docs/tour/` — user-facing introduction; levels do not apply to it.
- Levels 3–6 have no files yet. When formal semantics appears, it goes to
  level-2 appendices, not into the level-1 prose. When the test suite
  appears, it becomes the executable specification (level 4). The decision
  registry (level 6) starts as a flat list in `docs/meta/` and may grow into
  a journal.

**A note on numbering in the registry of diagnostic codes** (`tools/`): the
word "level" there refers to the levels of *specification* of a code's
description (the registry of numbers vs. the wrapper with subsystem,
category, mnemonic) — the same axes as here, applied to codes. The two uses
are related by design; do not invent a third meaning of "level".

---

## An honest answer to "where does it go?"

Nowhere — and it need not. This is the normal way to build a language: the
specification and the compilers grow together, pulling each other up. The
price is rewriting. The benefit is a language verified in practice, not only
on paper. The only thing worth doing is lowering the price, not avoiding it:

1. Collect the registry of error codes in one place.
2. Mark the canonical sources; make the other sections reference, not
   duplicate.
3. Mark the status of sections (stable / in development / plan) —
   systematically, not spot-wise.
4. Start the test suite as the executable specification — so that rewriting
   the compiler is "run the tests", not "re-read the prose".
5. Accept that rewriting is work, not debt. Debt is when the specification
   and the compiler diverge silently. Work is when the divergence is found
   and closed.

---

## Summary

Levels 1–6 are finite: after 6, the aspects of one object are exhausted.
Further numbering is either other parts of the language (Roman numerals, not
levels), or the life cycle of a document (a status, not a level), or adjacent
topics (separate documents). The only honest answer to "and what is at levels
7+" is: "whatever you like, but it is no longer about the same object; call it
something else". Stretching the numbering for the appearance of completeness
violates the very transparency the project is about: not hiding a change of
essence behind form.

Development of the specification is a split by audiences, not the growth of
one file. Level 1 stays short and self-contained. Levels 2–6 are added as
appendices and separate documents with cross-references. Compilers are
rewritten — that is work, not debt. Registries, statuses and tests lower the
price. Everything else is either other parts, or other axes, or other
documents.

---

*This document is edited and extended as work proceeds.*
