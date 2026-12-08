# AGENTS.md: Perl regex in BigFix client relevance

Guidance for the `perl regex` family of inspectors in BigFix **client**
relevance. Perl regex is the newer, more capable engine (PCRE-style syntax via
Boost), but it is **not available on every client version**.

## The three regex families

| Inspector | Doc | Clients | Engine | Cross-platform |
|---|---|---|---|---|
| `regex`, `case insensitive regex` | [../POSIX_BigFix_old-regex/AGENTS.md](../POSIX_BigFix_old-regex/AGENTS.md) | all (8.0+) | Windows: Boost; UNIX: OS native | differs by OS |
| `posix regex` | [../POSIX_BigFix_new-posix-regex/AGENTS.md](../POSIX_BigFix_new-posix-regex/AGENTS.md) | 11.0.3+ | Boost 1.78 on every OS | identical on the tested OSes |
| `perl regex`, `case insensitive perl regex` | **this file** | Windows 10.0.8+, UNIX 11.0.0+ | Boost | identical apart from non-ASCII `.` |

## When to use Perl regex

Use `perl regex` when **every** target endpoint runs a client that has it
(see *Availability*) and you need what POSIX can't do: `\d`/`\s`/`\w`/`\b` on
every OS, non-capturing groups, lookaround, lazy quantifiers, inline flags, or
consistent behavior across OSes.

If you only need `\d`/`\b`-style POSIX features with one behavior everywhere,
[`posix regex`](../POSIX_BigFix_new-posix-regex/AGENTS.md) (11.0.3+) is enough. If the
content must also run on older clients, either guard the perl branch with a
version check (see *Guarding on older clients*) or stay with the portable
plain-`regex` subset in [../POSIX_BigFix_old-regex/AGENTS.md](../POSIX_BigFix_old-regex/AGENTS.md).

## Inspectors

| Inspector | Returns |
|---|---|
| `perl regex <string>`, `perl regular expression <string>` | `regular expression` |
| `perl regexes <string>`, `perl regular expressions <string>` | `regular expression` (plural) |
| `case insensitive perl regex <string>` (and the `regular expression` / plural forms) | `regular expression` |
| `perl regex escape of <string>` (and `perl regex escapes`) | `string`, with the metacharacters backslash-escaped |

The match inspectors are the same as for POSIX (`matches`, `first match`,
`first matches`, `parenthesized part(s)`, `start` / `end` of a match). Their
quirks are listed below.

## Availability

From the
[BigFix regular expression reference](https://developer.bigfix.com/relevance/reference/regular-expression.html):

| Client | `perl regex` | Engine |
|---|---|---|
| Windows 10.0.7 or earlier | no | n/a |
| Windows 10.0.8 – 10.x | yes | Boost 1.36.0 |
| Windows 11.0.0+ | yes | Boost 1.78.0 |
| UNIX (Linux, macOS, Solaris) 10.x | **no** | n/a |
| UNIX 11.0.0+ (AIX from 11.0.3) | yes | Boost 1.78.0 |
| Solaris SPARC, Tiny Core Linux | **no** (any version) | n/a |

The reference also notes that perl regex is available on Solaris only on x86
and x64.

Verified with real qna runs on 2026-12-07:

| Platform | qna | `perl regex` |
|---|---|---|
| macOS (arm64, x86_64) | 10.0.16.61 | `The operator "perl regex" is not defined.` |
| macOS (x86_64) | 11.0.7.61 | yes |
| Linux (Debian 12) | 10.0.16.61 | not defined |
| Linux (Debian 12) | 11.0.7.61 | yes |
| Windows | 10.0.16.61 | yes (Boost 1.36) |
| Windows | 11.0.7.61 | yes |

## Feature support

All of the following were verified on macOS, Linux and Windows 11.0.7 with
identical results. The last column covers Windows 10.0.16 (Boost 1.36).

| Feature | Example | 11.0.7 (all OSes) | Windows 10.0.16 |
|---|---|---|---|
| Shorthands | `\d`, `\s`, `\w` | yes | yes |
| Word boundary | `\bcat\b` | yes | yes |
| Non-capturing group | `^(?:ab)+$` | yes | yes |
| Inline flags | `(?i)abc`, `(?x) a b c` | yes | yes |
| Lookahead / lookbehind | `a(?=b)`, `(?<![0-9])[0-9]+` | yes | yes |
| Lazy quantifier | `%22(.*?)%22` on `"a" "b"` gives `a` | yes | yes |
| Backreference | `^(a)\1$` | yes | yes |
| Atomic group | `(?>a+)b` | yes | yes |
| Named group | `(?<n>b+)` | yes | **error** |
| Possessive quantifier | `a++b` | yes | **error** |
| String anchors | `\Aabc\z` | yes | yes |
| POSIX classes | `[[:digit:]]` | yes | yes |
| Non-ASCII subject | `ab` in `"x — ab"` | yes | yes |
| Unicode properties | `\p{L}` | **no** (false) | no |
| `(*UTF8)` verb | `(*UTF8)^.$` | **error** | error |

For portability across perl versions, avoid named groups and possessive
quantifiers. Use numbered groups with `parenthesized part N`, and atomic
groups `(?>…)`.

### Non-ASCII text

Perl regex matches against text with non-ASCII characters on every tested
platform. Plain `regex` on one macOS client does not; see
[../POSIX_BigFix_old-regex/AGENTS.md](../POSIX_BigFix_old-regex/AGENTS.md#macos-non-ascii-limitation).
Character semantics differ by OS, though:

```
number of matches (perl regex "^.$") of "é"   // macOS 11.0.7: 1; Linux, Windows: 0
```

On Linux and Windows, `.` matches a **byte**, so a multi-byte UTF-8 character
counts as several. Don't rely on `.` or `{n}` to count non-ASCII characters,
and don't rely on Unicode classes (`\p{…}`).

## Match inspector quirks

### Overlapping matches

As with POSIX, `matches` returns one match per starting position, including
suffixes of earlier matches:

```
matches (perl regex "[0-9]+") of "1 22 333"   // 1, 22, 2, 333, 33, 3  (6, not 3)
```

**Lookbehind and `\b` do not fix this.** `(?<![0-9])[0-9]+` and `\b[0-9]+`
still return 6. Each later search apparently starts fresh on the rest of the
string, so the assertion can't see the digit before it. Only a boundary that
**consumes** the preceding character gives true counts:

```
number of matches (perl regex "(^|[^0-9])[0-9]+") of "1 22 333"   // 3
```

Lookbehind does work for **extraction** with `first match`:

```
parenthesized part 1 of first match (perl regex "(?<![0-9])([0-9]{3})(?![0-9])") of "1234 567"   // "567"
```

### first matches

`first matches` returns at most one match **per subject string** (per
pattern, with `perl regexes`), so `number of first matches (…) of <lines>`
counts the lines that match:

```
number of first matches (perl regex "[0-9]+") of "1 22 333"          // 1
number of first matches (perl regexes ("a"; "b")) of "aabb"          // 2
```

## Escaping

- Inside a relevance string, `"` is `%22` and `%` is `%25`. Backslashes pass
  through unchanged, so `\d` is written as `\d`.
- To match literal text taken from data, escape it with `perl regex escape`:

  ```
  exists matches (perl regex (perl regex escape of "a.b")) of "xa.bx"   // True
  perl regex escape of "a.b*c"                                         // a\.b\*c
  ```

## Matching text stored inside JSON

When the lines you scan are JSON (`.jsonl` logs, transcripts, API dumps), the
text inside a JSON string carries **literal escape sequences**. A newline is
the two characters `\n`, a tab is `\t`, and a quote is `\"`. To the regex
engine, `\n` followed by a word is just more word characters, so `\b` sees no
boundary:

```
"config\npassword=Sup3rS3cret"     // stored as: config \ n password=…
                                   // "npassword" is one word to \b
```

Use a left boundary that also accepts a preceding JSON escape:

```
(?:(?<![A-Za-z0-9_])|(?<=\\[nrt]))WORD(?![A-Za-z0-9_])
```

`\\` in the pattern is one literal backslash, and relevance passes it through
unchanged. The same applies to quotes around JSON keys and values: allow an
optional `\\%22` (an escaped `\"`) wherever a quote can appear.

Verified on macOS, Linux and Windows 11.0.7:

```
number of first matches (perl regex "\bpassword\s*[:=]") of "config\npassword=Sup3rS3cret"                                  // 0: missed
number of first matches (perl regex "(?:(?<![A-Za-z0-9_])|(?<=\\[nrt]))password\s*[:=]") of "config\npassword=Sup3rS3cret"   // 1
number of first matches (perl regex "(?:(?<![A-Za-z0-9_])|(?<=\\[nrt]))password\s*[:=]") of "mypassword=Sup3rS3cret"         // 0: still a boundary
number of first matches (perl regex "password\s*[:=]") of "{\%22password\%22: \%22hunter22\%22}"                             // 0: the \" is in the way
number of first matches (perl regex "(?:(?<![A-Za-z0-9_])|(?<=\\[nrt]))password(?:\\%22)?\s*[:=]\s*(?:\\%22)?[^\s\\]{6,}") of "{\%22password\%22: \%22hunter22\%22}"   // 1
```

The JSON itself also adds false positives:

- **UUIDs look like numbers.** A UUID fragment such as `12345678-2222-3333`
  matches a loose 16-digit card pattern, and JSON logs are full of UUIDs. Two
  fixes: reject matches next to `-<hex>` with `(?<![0-9A-Fa-f]-)` …
  `(?![A-Za-z0-9_]|-[0-9A-Fa-f])`, and require consistent separators with a
  backreference: `\d{4}([ -]?)\d{4}\1\d{4}\1\d{4}`.
- **Value patterns must stop at a backslash.** Use `[^\s\\]` instead of
  `\S`, so a value doesn't run on into the next `\n` or `\"`.

## Guarding on older clients

On a client without perl regex, `perl regex` is an **undefined operator**.
Error trapping doesn't catch it:

```
(exists matches (perl regex "a") of "a") | false
// Linux 10.0.16: The operator "perl regex" is not defined.
```

An `if … then … else` version check **does** protect it, because the branch
that isn't taken is never bound:

```
if (version of client >= "11.0") then (exists matches (perl regex "a") of "a") else false
// Linux 10.0.16: False    Linux 11.0.7: True
```

For mixed fleets, put the POSIX-portable pattern in the `else` branch:

```
(if (version of client >= "11.0" or (windows of operating system and version of client >= "10.0.8"))
 then (exists matches (perl regex "\b\d{3}-\d{2}-\d{4}\b") of it)
 else (exists matches (regex "(^|[^[:alnum:]_])[0-9]{3}-[0-9]{2}-[0-9]{4}([^[:alnum:]_]|$)") of it)
) of "ssn 123-45-6789 x"
```

This returned True on Linux 10.0.16 and 11.0.7, Windows 10.0.16 and 11.0.7,
and macOS 10.0.16.

## Error behavior

- An invalid perl pattern (for example `a(`) is a regex error at evaluation
  time. It fails the whole expression, unless you trap it with `| …` or it
  sits inside `whose`, which silently drops the item.
- An undefined operator (`perl regex` on an old client) fails at bind time.
  Only an untaken `if` branch avoids it.
- `case insensitive posix regex` (see
  [../POSIX_BigFix_new-posix-regex/AGENTS.md](../POSIX_BigFix_new-posix-regex/AGENTS.md)) is listed in the reference from 11.0.3, but
  it was **not defined** on any tested 11.0.7 client. Don't use it, and don't
  assume every documented inspector exists.

## Examples

[examples.qna](examples.qna) holds runnable examples whose answer is the same
on macOS, Linux and Windows. The one case that differs (`.` against a
multi-byte character) is in [examples_macos.qna](examples_macos.qna),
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

Pin `--qna-version` explicitly. The qna a host uses by default may be older
than you expect: one macOS host answered 10.0.16 when 11.0.7 was assumed. Check
with `version of client`.

To also confirm the guard, run the expression on a client without perl regex,
such as `--container debian:12 --qna-version 10.0.16.61`.
