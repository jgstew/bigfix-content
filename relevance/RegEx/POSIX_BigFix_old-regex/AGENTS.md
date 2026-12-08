# AGENTS.md: plain `regex` (POSIX) in BigFix client relevance

Guidance for writing the original `regex` / `case insensitive regex`
inspectors in BigFix **client** relevance so they behave the same on Windows,
Linux and macOS. These inspectors exist on every client version (8.0+) and use
POSIX Extended (ERE) syntax, but **the engine behind them differs by OS**.

## The three regex families

| Inspector | Doc | Clients | Engine | Cross-platform |
|---|---|---|---|---|
| `regex`, `case insensitive regex` | **this file** | all (8.0+) | Windows: Boost; UNIX: **OS native** | differs by OS: use the portable subset below |
| `posix regex` | [../POSIX_BigFix_new-posix-regex/AGENTS.md](../POSIX_BigFix_new-posix-regex/AGENTS.md) | 11.0.3+ | Boost 1.78 on every OS | identical on the tested OSes |
| `perl regex`, `case insensitive perl regex` | [../PERL_BigFix_new-perl-regex/AGENTS.md](../PERL_BigFix_new-perl-regex/AGENTS.md) | Windows 10.0.8+, UNIX 11.0.0+ | Boost | identical apart from non-ASCII `.` |

The engines come from the
[BigFix regular expression reference](https://developer.bigfix.com/relevance/reference/regular-expression.html).
From 11.0.3 on UNIX, `regex` deliberately keeps the OS-native library for
backward compatibility with 10.x.

**Use this file** when the content must run on any client version, or when
you're reading or maintaining existing `regex` content. If every target client
is new enough, `posix regex` or `perl regex` behave the same everywhere and
need fewer workarounds.

## Tested matrix

Real qna runs on 2026-12-07:

| Platform | qna version |
|---|---|
| macOS arm64 (local) | 10.0.16.61 |
| macOS x86_64 | 10.0.16.61 and 11.0.7.61 |
| Linux (Debian 12) | 10.0.16.61 and 11.0.7.61 |
| Windows | 10.0.16.61 and 11.0.7.61 |

Results were identical across versions on each OS, except where a cell says
otherwise.

| Feature | Example | macOS | Linux | Windows | Portable? |
|---|---|---|---|---|---|
| Literal text, `.`, `*`, `+`, `?` | `ab+c` | yes | yes | yes | **yes** |
| Alternation, groups | `(cat\|dog)s?` | yes | yes | yes | **yes** |
| Anchors | `^abc$` | yes | yes | yes | **yes** |
| Intervals | `x{2,3}`, `[0-9]{4}` | yes | yes | yes | **yes** |
| Bracket expressions | `[A-Za-z0-9_-]`, `[^.]` | yes | yes | yes | **yes** |
| POSIX classes | `[[:digit:]]`, `[[:space:]]`, `[[:alnum:]]`, `[[:upper:]]` | yes | yes | yes | **yes** |
| Backslash-escaped metachar | `a\+b`, `a\.b` | yes | yes | yes | **yes** (but prefer `[+]`, `[.]`) |
| `\d` | `\d` | silently false | silently false | yes | **no**: use `[0-9]` |
| `\s` | `a\sb` | silently false | yes | yes | **no**: use `[[:space:]]` |
| `\w` | `\w+` | silently false | yes | yes | **no**: use `[[:alnum:]_]` |
| `\b` word boundary | `\bcat\b` | silently false | yes | yes | **no**: see *Word boundaries* |
| BSD word boundary | `[[:<:]]cat[[:>:]]` | yes | **error** | yes | **no** |
| Backreference | `^(a)\1$` | wrong (false) | yes | **error** | **no** |
| Lazy quantifier | `a.*?b` | **error** | yes | **error** | **no**: use a negated class |
| Non-capturing group | `(?:ab)+` | error | error | error | **no**: use `(ab)+` |
| Inline flags | `(?i)abc` | error | error | error | **no**: use `case insensitive regex` |
| Lookahead / lookbehind | `a(?=b)` | error | error | error | **no** |
| Empty alternative | `x(a\|)y` | **error** | yes | 11.0.7 yes, 10.0.16 **error** | **no**: use `x(a)?y` |
| Leftmost-longest | see below | native (`E\|F`) | native (`E\|F`) | Boost (`DE\|F`) | **no**: avoid patterns where it matters |
| Subject with non-ASCII text | `"é abc"` | **error** on one host (see below) | yes | yes | mostly |

"Silently false" means no error: the match simply fails. This is the most
dangerous outcome, because the relevance looks fine and returns wrong answers.

The leftmost-longest row uses the reference's own example:

```
concatenation "|" of parenthesized parts of first match (regex "^D?(.+)(F)") of "DEFG"
// macOS, Linux (native): E|F      Windows (Boost): DE|F
```

## The portable subset (rules)

1. **No backslash shorthands.** Never use `\d`, `\s`, `\w` or `\b`. Use
   `[0-9]`, `[[:space:]]`, `[[:alnum:]_]` and the boundary pattern below.
2. **No Perl syntax.** Never use `(?:…)`, `(?i)`, `(?=…)`, `(?!…)`,
   `(?<=…)`, lazy quantifiers (`*?`, `+?`, `??`) or backreferences (`\1`).
   If you need them, use [Perl regex](../PERL_BigFix_new-perl-regex/AGENTS.md).
3. **Use plain capturing groups for grouping.** `(ab)+`, not `(?:ab)+`.
4. **Use a negated class instead of a lazy match.** Write `"[^"]*"`, not `".*?"`.
5. **Write optional parts with `?`, not an empty alternative.** `x(a)?y`, not `x(a|)y`.
6. **Prefer bracket literals to backslash escapes.** `[.]`, `[+]`, `[*]`,
   `[$]`, `[?]` are unambiguous everywhere and easier to read inside relevance
   strings.
7. **Get case-insensitivity from the inspector**, not from the pattern:
   `case insensitive regex "…"`.
8. **Don't depend on which alternative or group length wins.** The native
   engines and Boost disagree on leftmost-longest. Anchor or tighten the
   pattern so that only one way to match exists.
9. **Escape relevance-string characters.** A `"` inside the pattern is
   `%22` and a literal `%` is `%25`. Relevance strings have no backslash
   escapes, so `\` passes through to the regex engine unchanged.

## Word boundaries

There is no `regex` boundary syntax that works on all three OSes. Match the
neighboring character (or the start/end of the string) explicitly:

```
(^|[^[:alnum:]_])WORD([^[:alnum:]_]|$)
```

The pattern above is verified to match `a cat sat` and `cat` and to reject
`concat` on all three OSes. It consumes the neighboring character, so use it
to test for or count occurrences, not to extract the bare word. For
extraction, capture the word and take `parenthesized part 2`:

```
parenthesized part 2 of first match (regex "(^|[^[:alnum:]_])(cat)([^[:alnum:]_]|$)") of "a cat sat"   // "cat"
```

## Inspectors

All of these work on every tested platform:

```
exists matches (regex "[0-9]{3}") of "abc 123"                     // True
number of matches (regex "(^|[^0-9])[0-9]+") of "1 22 333"        // 3 (see the counting note below)
parenthesized part 1 of first match (regex "a(b+)c") of "xabbcx"   // "bb"
number of matches (regexes ("a"; "b")) of "ab"                     // regexes = several patterns at once
exists matches (case insensitive regex "ABC") of "xabcx"           // True
```

- `matches (regex …) of X` works on strings and directly on file `lines` /
  `locked lines`; casting with `as string` makes no difference.
- `exists matches` stops at the first match.
- **`matches` returns one match per starting position, including overlapping
  ones and suffixes of earlier matches.** This happens on every OS, and with
  `posix regex` and `perl regex` too:

  ```
  matches (regex "[0-9]+") of "1 22 333"        // 1, 22, 2, 333, 33, 3  (6, not 3)
  number of matches (regex "aa") of "aaaa"      // 3, not 2
  ```

  To count real occurrences, make the pattern unable to start in the middle
  of a previous match: begin it with a boundary that **consumes** a
  character, such as `(^|[^0-9])[0-9]+` or `(^|[^[:alnum:]_])…`, or with a
  literal that can't repeat inside the match.
- **`first matches` is not a fix.** It returns at most one match (the first)
  **per subject string**, so it counts the strings that match, not the
  occurrences:

  ```
  number of first matches (regex "[0-9]+") of "1 22 333"            // 1
  number of first matches (regex "[0-9]+") of ("1 22"; "333")       // 2
  number of first matches (regexes ("a"; "b")) of "aabb"            // 2: one per pattern
  ```

  That makes it a cheap "how many lines or prompts contain this" count, which
  is usually what an audit wants.
- Each match is a substring with a `start` and an `end`. For example,
  `(start of it) of matches (regex "[0-9]+") of "1 22 333"` gives
  `0, 2, 3, 5, 6, 7`, which shows the overlap directly.
- A plural subject sums the counts:
  `number of matches (…) of <strings>` is the total over all the strings.

## Error behavior

- **A regex error fails the whole expression**, including every other part of
  a tuple or `;` list. Test each new pattern on its own first.
- **Inside `whose (…)` an error silently drops the item.** For example,
  `lines whose (exists matches (regex "…") of it)` simply skips the lines that
  error, so the count is too low and nothing reports it. A plural
  `number of matches (regex …) of <strings>` surfaces the error instead.
- **To trap the error and keep the rest of the output**, wrap the cast result:
  `((exists matches (regex "…") of "x") as string | "ERR")`.

## macOS non-ASCII limitation

On one macOS client (arm64, qna 10.0.16), **any** `regex` against a string
that contains a non-ASCII character (an em dash, emoji or accented letter)
failed with `Regex Error - Empty expression`, whatever the pattern:

```
exists matches (regex "emoji") of "dash — emoji"   // that host: error; elsewhere: True
```

Another macOS client (x86_64) on both 10.0.16 and 11.0.7 handled the same
input correctly. The cause wasn't identified; it may depend on the
architecture or on the locale qna runs under. Treat it as possible on any
macOS endpoint:

- When scanning real-world text (logs, JSON, user documents), the scan either
  errors or, inside `whose`, silently skips every line with non-ASCII text.
- On affected endpoints, `contains` / `starts with` string tests still work.
  Use them as a pre-filter where possible, and save regex for what they can't
  express. `posix regex` and `perl regex` (11.x) handled non-ASCII text on
  every tested OS.

## Examples

[examples.qna](examples.qna) holds runnable examples whose answer is the same
on macOS, Linux and Windows. The 10 cases that differ by OS are in
[examples_macos.qna](examples_macos.qna),
[examples_linux.qna](examples_linux.qna) and
[examples_windows.qna](examples_windows.qna), with each OS's real answer.
Every answer is real qna 11.0.7.61 output. Each `Q:` starts with a relevance
comment (`/* … */`) saying what it shows, and `E:` lines are the error qna
returned. Open the files in the Fixlet Debugger, or re-evaluate a `Q:` with
the commands below. If an answer changes on a newer client, update both the
example and this doc.

## Testing

Check syntax and lint first:

```bash
uvx bigfix-relevance-analyzer --dialect client "<expression>"
```

Then evaluate the expression on each OS with
[bigfix-remote-client-relevance](https://github.com/jgstew/bigfix-remote-client-relevance)
(no BES client install needed):

```bash
bigfix-remote-client-relevance --container debian:12 --qna-version 11.0.7.61 '<expression>'
```

```bash
bigfix-remote-client-relevance <windows-host> --user <user> '<expression>'
```

```bash
bigfix-remote-client-relevance <mac-host> --user <user> --become --qna-version 11.0.7.61 '<expression>'
```

Pin `--qna-version`, and confirm it with `version of client`. One macOS host
answered 10.0.16 when 11.0.7 was assumed.

For each pattern, test three things: a string that **should match**, a string
that **should not match**, and a string with **non-ASCII text**. A pattern
that comes back False on every input is suspect: it may be using a feature
that one engine silently ignores (`\d`, `\s`, `\w`, `\b`).

A probe that runs many features in one expression, with each one trapped so
that a single error doesn't hide the rest:

```
("wordb=" & ((exists matches (regex "\bcat\b") of "a cat sat") as string | "ERR")) & " ;; " &
("digit=" & ((exists matches (regex "\d") of "abc 5") as string | "ERR")) & " ;; " &
("portable=" & ((exists matches (regex "(^|[^[:alnum:]_])cat([^[:alnum:]_]|$)") of "a cat sat") as string | "ERR"))
```

## Worked example

A cross-platform test for a 16-digit card-number-shaped token, not embedded
in a longer run of digits or letters:

```
exists matches (case insensitive regex "(^|[^[:alnum:]_])[0-9]{4}[ -]?[0-9]{4}[ -]?[0-9]{4}[ -]?[0-9]{4}([^[:alnum:]_]|$)") of it
```

A common non-portable version, which is silently false on macOS:

```
exists matches (regex "\b\d{4}[ -]?\d{4}[ -]?\d{4}[ -]?\d{4}\b") of it
```

The same test where every client has the newer inspectors:

```
exists matches (posix regex "\b[0-9]{4}[ -]?[0-9]{4}[ -]?[0-9]{4}[ -]?[0-9]{4}\b") of it   // 11.0.3+
exists matches (perl regex "\b\d{4}[ -]?\d{4}[ -]?\d{4}[ -]?\d{4}\b") of it               // Windows 10.0.8+, UNIX 11.0.0+
```
