# CONTRIBUTING — How to Contribute to Sierp / Sierp-T

Thank you for your interest in the project. This file explains how things work
here: what to contribute, how, and by what rules the documents live.

---

## Getting started

Read in this order:

1. **README** — what the project is and what already exists.
2. **`docs/tour/`** — the introductory tour of the language.
3. **`spec/`** — the specification (Parts I–III), then the other parts as they
   become ready.
4. **`docs/stdlib.md`** — the standard library.
5. **`docs/meta/spec-levels.md`** — the methodology of elaboration levels (for
   those who edit the specification).

Simple edits (typos, translations, wording) can go in directly — no issue
needed. Substantive changes to the specification go through an issue (see
"Process" below).

## Kinds of contribution

- **Text edits and translations.** Typos, grammar, clarity of wording.
  Accepted without discussion.
- **Specification edits.** Changes to rules, semantics, the R/UB boundary —
  via an issue, and always with a change to the specification itself (see "The
  specification rule").
- **Standard library.** The contracts of modules in `docs/stdlib.md` are
  edited like the specification; signatures do not change without a
  justification.
- **Tests.** The executable specification: each test references a decision of
  the specification. Edge cases are especially welcome.
- **Idioms and examples.** Level 5 — only with a tie to a level-1–2 decision,
  not "I like it this way" (see `docs/meta/spec-levels.md`).

## The specification rule

**The specification first, the code after.** If a PR changes the observable
behavior of the language (semantics, diagnostics, runtime behavior), it must
change the specification at the same time. A PR with code and no spec change
is declined with an explanation — not because the code is bad, but because a
silent divergence between code and spec is not allowed.

A specification change is made at the appropriate elaboration level
(`docs/meta/spec-levels.md`): the contract goes into the level-1 text, the
formal rule into a level-2 appendix, and so on.

## Language synchronization

Almost every document exists in two versions: Russian and English. Accepting
a PR requires **synchronous changes to both**.

- File pairs share the same name with a language suffix: `README.md` /
  `README.ru.md`, `spec/03-memory.md` / `spec/03-memory.ru.md` (where the pair
  exists), etc.
- If you edit one version and cannot translate the other — you may commit the
  edit with a divergence note at the end of the edited file
  (`<!-- UNTRANSLATED: <brief description of the edit> -->`), but the next
  translation edit must close the note. An accumulation of notes is grounds
  for a separate issue.
- Terminology in the English files is fixed: **kind** (not "gender", not
  "род"), **severity**, **registry**. If you meet a divergence — it is a
  translation bug; fix it.

## Canonical sources

Some information is duplicated between files on purpose, but is edited in one
place only — the canonical source. Other files **reference it, not duplicate
it**.

| What | Canonical source |
|---|---|
| Type tables and conversion rules | `spec/01-types.md` |
| Diagnostic codes (numbers, ranges, descriptions) | the codes registry in `tools/` |
| The diagnostics format (@-format, categories, mnemonics) | the mnemonics document in `tools/` |
| Elaboration levels | `docs/meta/spec-levels.md` |
| stdlib module contracts | `docs/stdlib.md` |
| Autodiff semantics, the "graph"/"grad" terminology | `spec/05-nn.md` (Part V), § 5.2.6 |

Editing a table outside its canonical source is a regression: the copies
diverge. If a copy diverges from the canon — fix the copy; if the canon
itself is wrong — an issue first.

## Section statuses

Every section of the specification has a status (the system is described in
`docs/meta/spec-levels.md`, § 7.2):

- **stable** — compilers must implement it; changes only through the explicit
  procedure (an issue with a justification);
- **in development** — edits are possible; discuss in an issue if you change
  the semantics;
- **plan** — declared, not implemented, non-blocking; edits are free.

The status is stated in the section header when it is not obvious. Turning a
"plan" into "in development" with your PR is the normal path.

## Process

- **Text edits, translations, tests:** a PR directly, no issue.
- **Substantive specification changes:** first an **issue with a
  justification** — what changes, why, what it touches (levels 2–5: semantics,
  implementation, tests, idioms). After the discussion — a PR.
- **PRs** — a short description of what and why; for spec edits — a link to
  the issue.
- **Commits** — imperative mood, one line ("Fix term usage", "Add § 5.2.6
  rewrite"); no project prefixes required (`feat:` etc. are not needed).
- **Branches** — `name-brief` (`types-fix`, `nn-rewrite`); one change — one
  branch.

Review is by the repository owner (there is a single maintainer). The usual
responses: comment, approve, or request changes. Contested decisions do not
move by PR force — they go to an issue.

## Documentation style

- **Headers** — normal case, no CAPS or Title Case: "Runtime errors", not
  "RUNTIME ERRORS".
- **Code and names** — in backticks inside text; multi-line code in ```
  blocks.
- **Function signatures** — as in the specification: the full module path
  (`std::memory::copy`), not abbreviations (`mem::copy`).
- **Do not mix alphabets**: in the Russian files — Russian vocabulary; Latin
  script only for code, commands, URLs, official names. A term without a
  Russian equivalent is written once in the original with a clarification.
- **Do not insert CJK characters** (Chinese, Japanese, Korean) into any file —
  the project works with ASCII plus Cyrillic/Latin.
- **Links** — short, with meaningful text ("on the website"), no long URLs in
  the text.

## License of contributions

By submitting a PR, you agree to license your contribution under the
project's licenses: MIT for code, CC-BY-4.0 for documentation (see LICENSE).
No copyright assignment is required.

## What is not accepted

- **Renames of entities** (operations, codes, modules) without a
  justification from the principles of Part I. A rename is not an
  "improvement" — it is a revision of a decision.
- **Taste-only edits** — style, example architecture, section order without a
  substantive reason.
- **Levels 7+** — the level numbering is exhausted; new topics are new
  documents on axis B (Roman-numbered parts), not new levels (see
  `docs/meta/spec-levels.md`, § 4–6).
- **"For the future" language extensions** — the language grows by decisions,
  not by wish lists. Every extension goes through an issue with a
  justification.

---

## Summary

Simple edits — straight away. Spec edits — an issue first. Both language
versions — at the same time. Canonical sources — do not duplicate. The
specification outweighs the code. Everything else is the ordinary GitHub
flow.

*This file is edited and extended as the project grows.*
