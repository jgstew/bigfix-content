# Regex in BigFix client relevance

BigFix client relevance has three regex inspector families. They differ in
syntax, in which clients have them, and in whether they behave the same on
every OS. Pick the family first, then read that folder's AGENTS.md before you
write or change a pattern.

| Folder | Inspectors | Clients | Use it when |
|---|---|---|---|
| [POSIX_BigFix_old-regex](POSIX_BigFix_old-regex/AGENTS.md) | `regex`, `case insensitive regex` | all | The content must run on any client version, or you are maintaining existing `regex` content. Behavior differs by OS, so stick to the portable subset. |
| [POSIX_BigFix_new-posix-regex](POSIX_BigFix_new-posix-regex/AGENTS.md) | `posix regex` | 11.0.3+ | Every target client is 11.0.3+ and you want POSIX syntax that behaves the same on every OS. |
| [PERL_BigFix_new-perl-regex](PERL_BigFix_new-perl-regex/AGENTS.md) | `perl regex`, `case insensitive perl regex` | Windows 10.0.8+, UNIX 11.0.0+ | You need Perl features: lookaround, lazy quantifiers, `(?:…)`, inline flags. |

Each folder also has runnable `examples.qna` files (Fixlet Debugger format) with
real qna 11.0.7 answers, plus per-OS files for the cases that differ by OS.

Rules that apply to all three:

- On a client that lacks `posix regex` or `perl regex`, the operator is
  undefined and the whole expression fails. Guard it with
  `if (version of client >= "…") then … else …`; `| …` error trapping does
  not catch an undefined operator.
- `matches` counts overlapping matches: `[0-9]+` on `"1 22 333"` gives 6, not
  3. Use `first matches` to count matching strings, or start the pattern with
  a boundary that consumes a character.
- Test every pattern on each target OS and client version with a real qna run
  before you rely on it.
