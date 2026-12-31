# STATUS

Last verified: 2026-12-31, Blood 0.0.28, `blood check` clean, `blood test --engine vm` → 6/6 passed.

## Verified
- `parse` of allow/deny/default lines with comments, blank lines, globs and quoted values.
- rejects unknown effects, matchers without `=`, unknown keys, bad `default` lines.
- `decide`: deny wins over allow; first allow wins; default deny (`default allow` supported); Decision carries the rule's line number (0 = default).
- `explain`: `allow by rule on line 1: claude:fs.read /srv/data/report.csv` / `deny (default): ...`.
- `glob_match`: literals, `*`, `?`, empty strings, multi-star patterns.

## Not done yet
- Conditions (time, rate limits, attributes), role indirection, policy diffs, JSON policy format.

## Pitfalls found
- `let mut x` is rejected by the parser ("old_syntax"); locals are mutable without `mut`.
- `try { f()? } catch { _ => v }` requires both arms to have the same type — return from the catch arm to escape.
- Rename of an open directory fails on Windows; rename the folder only after `cd` out of it.
