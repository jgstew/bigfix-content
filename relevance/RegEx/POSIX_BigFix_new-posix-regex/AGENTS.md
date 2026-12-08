# AGENTS.md: `posix regex` (Boost POSIX) in BigFix client relevance

Guidance for the newer `posix regex` inspector in BigFix **client** relevance.
It uses POSIX Extended syntax like the original `regex`, but runs the **same
Boost 1.78 engine on every OS**. It behaves consistently across OSes, and it
needs a client from 11.0.3 on.

## The three regex families

| Inspector | Doc | Clients | Engine | Cross-platform |
|---|---|---|---|---|
| `regex`, `case insensitive regex` | [../POSIX_BigFix_old-regex/AGENTS.md](../POSIX_BigFix_old-regex/AGENTS.md) | all (8.0+) | Windows: Boost; UNIX: OS native | differs by OS |
| `posix regex` | **this file** | 11.0.3+ | Boost 1.78 on every OS | identical on the tested OSes |
| `perl regex`, `case insensitive perl regex` | [../PERL_BigFix_new-perl-regex/AGENTS.md](../PERL_BigFix_new-perl-regex/AGENTS.md) | Windows 10.0.8+, UNIX 11.0.0+ | Boost | identical apart from non-ASCII `.` |

**`posix regex` is not an alias of `regex`.** On UNIX, plain `regex` keeps the
OS-native library for backward compatibility. The
[BigFix regular expression reference](https://developer.bigfix.com/relevance/reference/regular-expression.html)
says `posix regex` was added "for fully POSIX compliance needs". Only on
Windows do the two share an engine (Boost). The reference's leftmost-longest
example shows the difference:

```
concatenation "|" of parenthesized parts of first match (regex "^D?(.+)(F)") of "DEFG"
// macOS, Linux: E|F      Windows: DE|F
concatenation "|" of parenthesized parts of first match (posix regex "^D?(.+)(F)") of "DEFG"
// every OS: DE|F
```

**Use this file** when every target client is 11.0.3 or newer and you want
POSIX syntax with one behavior everywhere. For Perl syntax (lookaround, lazy
quantifiers, `(?:…)`, inline flags), see
[../PERL_BigFix_new-perl-regex/AGENTS.md](../PERL_BigFix_new-perl-regex/AGENTS.md). For content that must run
on older clients, see [../POSIX_BigFix_old-regex/AGENTS.md](../POSIX_BigFix_old-regex/AGENTS.md).

## Inspectors

| Inspector | Status |
|---|---|
| `posix regex <string>`, `posix regular expression <string>` | works on 11.0.7 (macOS, Linux, Windows) |
| `posix regexes`, `posix regular expressions` (plural) | works |
| `posix regex escape of <string>` | works: `posix regex escape of "a.b*c"` gives `a\.b\*c` |
| `case insensitive posix regex <string>` | documented from 11.0.3, but **not defined** on any tested 11.0.7 client |

The match inspectors are the same as for every regex family: `matches`,
`first match`, `first matches`, `parenthesized part(s)`, `start` / `end`.

## Availability

| Client | `posix regex` |
|---|---|
| Any OS, before 11.0.3 | **not defined** |
| Any OS, 11.0.3+ | yes (Boost 1.78) |
| Solaris SPARC, Tiny Core Linux | **no** (any version) |

Per the reference it is available on Solaris only on x86 and x64.

Verified with real qna runs on 2026-12-07:

| Platform | qna | `posix regex` |
|---|---|---|
| macOS (arm64, x86_64) | 10.0.16.61 | `The operator "posix regex" is not defined.` |
| macOS (x86_64) | 11.0.7.61 | yes |
| Linux (Debian 12) | 10.0.16.61 | not defined |
| Linux (Debian 12) | 11.0.7.61 | yes |
| Windows | 10.0.16.61 | not defined |
| Windows | 11.0.7.61 | yes |

## Feature support

Identical results on macOS, Linux and Windows 11.0.7:

| Feature | Example | Result |
|---|---|---|
| Literals, `.`, `*`, `+`, `?`, alternation, groups, anchors, intervals | `^x{2,3}$` | yes |
| Bracket expressions and POSIX classes | `[^.]`, `[[:digit:]]`, `[[:space:]]` | yes |
| Shorthands | `\d`, `\s`, `\w` | **yes** (unlike plain `regex` on macOS) |
| Word boundary | `\bcat\b` (rejects `concat`) | **yes** |
| BSD word boundary | `[[:<:]]cat[[:>:]]` | yes |
| Empty alternative | `x(a\|)y` | yes |
| Leftmost-longest | `^D?(.+)(F)` on `DEFG` | `DE\|F` (Boost) |
| Non-ASCII subject | `"é abc"` | yes |
| Backreference | `^(a)\1$` | **error** |
| Non-capturing group | `(?:ab)+` | **error** |
| Inline flags | `(?i)abc` | **error** |
| Lookahead / lookbehind | `a(?=b)` | **error** |
| Lazy quantifier | `a.*?b` | **error** |

If you need any of the rows marked error, use
[Perl regex](../PERL_BigFix_new-perl-regex/AGENTS.md).

### Non-ASCII text

Non-ASCII subjects match on every OS, but `.` counts differently:

```
number of matches (posix regex "^.$") of "é"   // macOS: 1; Linux, Windows: 0
```

On Linux and Windows, `.` matches one **byte**, so a multi-byte UTF-8
character doesn't fit a single `.`. Don't rely on `.` or `{n}` to count
non-ASCII characters.

## Case-insensitive matching

There is no working case-insensitive `posix regex`: the
`case insensitive posix regex` operator is undefined, and `(?i)` is an error.
Lowercase the subject and write the pattern in lowercase:

```
exists matches (posix regex "abc") of ("xABCx" as lowercase)   // True
```

## Counting matches

The counting behavior is the same as for plain `regex`. `matches` returns one
match per starting position, including suffixes of earlier matches, and
`first matches` returns one per subject string:

```
number of matches (posix regex "[0-9]+") of "1 22 333"               // 6
number of matches (posix regex "(^|[^0-9])[0-9]+") of "1 22 333"     // 3: a consuming boundary gives true counts
number of first matches (posix regex "[0-9]+") of "1 22 333"         // 1
```

`\b` alone does not prevent the suffix matches. See the plain `regex` doc's
*Inspectors* section for details.

## Escaping

- Inside a relevance string, `"` is `%22` and `%` is `%25`. Backslashes pass
  through unchanged.
- To match literal text taken from data:

  ```
  exists matches (posix regex (posix regex escape of "a.b")) of "xa.bx"   // True
  ```

## Guarding on older clients

On a client before 11.0.3, `posix regex` is an **undefined operator**. That
fails the whole expression, and `| …` error trapping does not catch it. An
`if … then … else` version check does, because the branch that isn't taken is
never bound. Put a portable plain-`regex` fallback in the `else` branch:

```
if (version of client >= "11.0.3")
then (exists matches (posix regex "\d") of "a5")
else (exists matches (regex "[0-9]") of "a5")
// True on Linux 10.0.16, Windows 10.0.16 and Linux 11.0.7
```

## Worked example

A card-number-shaped token with real word boundaries:

```
exists matches (posix regex "\b[0-9]{4}[ -]?[0-9]{4}[ -]?[0-9]{4}[ -]?[0-9]{4}\b") of it
// "x 4111 1111 1111 1111 y": True      "x 41111111111111112 y": False   (macOS, Linux, Windows 11.0.7)
```

The plain-`regex` equivalent, which also works on older clients, is in
[../POSIX_BigFix_old-regex/AGENTS.md](../POSIX_BigFix_old-regex/AGENTS.md#worked-example).

## Examples

[examples.qna](examples.qna) holds runnable examples whose answer is the same
on macOS, Linux and Windows. The 2 cases that differ (plain `regex` for
comparison, and `.` against a multi-byte character) are in
[examples_macos.qna](examples_macos.qna),
[examples_linux.qna](examples_linux.qna) and
[examples_windows.qna](examples_windows.qna). Every answer is real qna
11.0.7.61 output. Each `Q:` starts with a relevance comment (`/* … */`) saying
what it shows, and `E:` lines are the error qna returned. Open the files in
the Fixlet Debugger, or re-evaluate a `Q:` with the commands below. If an
answer changes on a newer client, update both the example and this doc.

## Testing

```bash
uvx bigfix-relevance-analyzer --dialect client "<expression>"
```

```bash
bigfix-remote-client-relevance --container debian:12 --qna-version 11.0.7.61 '<expression>'
```

```bash
bigfix-remote-client-relevance <windows-host> --user <user> '<expression>'
```

```bash
bigfix-remote-client-relevance <mac-host> --user <user> --become --qna-version 11.0.7.61 '<expression>'
```

Pin `--qna-version` and confirm it with `version of client`. A host's default
qna may be older than 11.0.3, and then every `posix regex` fails as undefined.
To confirm a guard works, also run against `--qna-version 10.0.16.61`.
