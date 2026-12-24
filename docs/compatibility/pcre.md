# PCRE dialect (`Dialect.pcre`): compatibility record

Applies to 0.9.0. Date: 2026-12-24.

`.pcre` is the pattern syntax of PCRE2, for `grep -P` and for programs that
take "Perl-compatible" patterns from their users. `.perl` is a different,
smaller dialect and is unchanged.

References: pcre2pattern(3) and pcre2unicode(3) of PCRE2 10.46, and the
observed behaviour of GNU grep 3.12 `-P`, which uses that release. No PCRE2 or
GNU source was read. During development, random patterns and hand-written
cases were compared with `grep -P`; the expected results are kept in
`src/pcre_tests.zig`, the comparison itself is not part of the suite.

## Supported

Everything pcre2pattern(3) describes for matching, apart from what is listed
under "Differences":

- All escapes, including `\K \R \X \N \C \h \v \o{} \x{} \N{U+} \c \Q..\E \G`
  and `\p \P` with general categories, scripts and script extensions, Bidi
  classes, the binary properties and `L& Xan Xps Xsp Xuc Xwd`.
- Classes with POSIX names, `[[:<:]]` and `[[:>:]]`.
- All group kinds: capture, named (duplicates with `(?J)`), branch reset,
  atomic, the four look-arounds, their non-atomic forms, variable-length
  look-behind, scan substring, script runs, option settings `(?imnsxxJUr^a)`,
  comments.
- Back-references, subroutine calls and recursion, conditionals (by group,
  name, recursion, `DEFINE`, `VERSION` or assertion).
- The backtracking verbs, and the settings at the start of a pattern
  (`(*UTF) (*UCP) (*CRLF)` and the other newline conventions, `(*BSR_*)`,
  `(*NOTEMPTY) (*NOTEMPTY_ATSTART) (*NO_START_OPT) (*LIMIT_MATCH=)
  (*CASELESS_RESTRICT) (*TURKISH_CASING)`).

## Options

`Options.utf8` is UTF mode; with `utf8` and `unicode` it is UCP as well. A
pattern can turn either on with `(*UTF)` and `(*UCP)`. `Options.pcre` holds
`dollar_endonly`, `ascii_digits` (GNU grep sets both) and `whole`, which makes
a match a whole word or the whole subject without changing what a recursion
refers to. With `whole = .word` the settings at the start of a pattern are
refused, as `grep -P -w` refuses them.

## Differences from PCRE2

- The Unicode data is 18.0.0; PCRE2 10.46 has 16.0.0.
- `\X` breaks between pairs of regional indicators, as pcre2pattern(3) says.
  PCRE2 10.46 keeps any number of them in one cluster.
- Limits are this library's: `Options.limits` (`max_repeat` is 1000 by
  default, PCRE2 allows 65535; `max_depth` 200, PCRE2 250), and
  `(*LIMIT_MATCH=)` counts this engine's steps. `(*LIMIT_DEPTH=)`,
  `(*LIMIT_HEAP=)`, `(*NO_JIT)`, `(*NO_AUTO_POSSESS)` and
  `(*NO_DOTSTAR_ANCHOR)` are accepted and have no effect. A recursion that
  consumes nothing ends in `StackLimitExceeded` or `StepLimitExceeded`.
- Callouts are accepted and ignored.
- PCRE2's auto-possessification is not copied. It can change a result, as in
  `a*(?:x)?+a`, which matches nothing in PCRE2 10.46 and `a` here.
- Where a verb stands ahead of the first character, the result depends on
  which start positions are tried. PCRE2 skips some by its own start-of-match
  optimisations; this engine does so only when the pattern is not an
  alternation and begins with one character. Other patterns may differ.
- Caseless back-references with `(*UCP)` but without UTF mode compare bytes
  above 127 exactly. Caseless back-references ignore `(?r)` and
  `(*TURKISH_CASING)`.
- In a repeated group, an iteration that matches nothing may be followed by
  another one that PCRE2 would not try (`((?(1)b))+`).
- In a negative assertion, a `(*SKIP:NAME)` whose name was never marked is
  ignored; PCRE2 10.46 lets it end the assertion.
- A (*COMMIT) or other verb inside an atomic group is forgotten once the group
  has matched.
- No `RegexSet` (compile one `Regex` per pattern), and matching always
  backtracks when the pattern needs it, within `Limits`.
- With `-Dunicode_tables=false`, `\p` is refused and `\w`, `\X` and the rest
  work on ASCII and bytes.
