# bloodpolicy

[![Written in Blood](https://raw.githubusercontent.com/build-on-blood/brand-kit/main/bob-brand-kit/badges/written-in-blood.svg)](https://github.com/build-on-blood/awesome-blood)

A small capability policy engine for Blood. Policies are plain text; decisions are
explained — every answer names the rule that made it.

Zero dependencies, zero capabilities, no FFI. Pure Blood.

## Policy syntax

```
# comments start with #
allow  agent=claude  cap=fs.read   path=/srv/data/*
allow  agent=claude  cap=fs.write  path=/srv/data/reports/*
deny   agent=*       cap=fs.write  path=/srv/data/*
default deny
```

- `allow` / `deny` — the first token is the effect
- the rest are `key=value` matchers: `agent`, `cap`, `path` (a missing key means `*`)
- values are globs: `*` matches any run of bytes, `?` matches one byte
- a value may be wrapped in double quotes
- `default deny` (the default) or `default allow`
- a matching `deny` always wins over any `allow`
- otherwise the first matching `allow` wins
- otherwise the default applies

## API

```blood
let p = bloodpolicy.parse("allow agent=claude cap=fs.read path=/srv/data/*")?
let req = bloodpolicy.Request { agent: "claude", cap: "fs.read", path: "/srv/data/report.csv" }
bloodpolicy.allowed(bloodpolicy.decide(p, req))        // true
bloodpolicy.explain(p, req)
// "allow by rule on line 1: claude:fs.read /srv/data/report.csv"
```

- `parse(src) fails { PolicyError }` — rejects unknown effects, matchers without `=`,
  unknown keys and bad `default` lines, with the line number
- `decide(policy, request) -> Decision` (`Allow { rule }` / `Deny { rule }`; `rule == 0` means the default)
- `allowed(decision) -> bool`
- `explain(policy, request) -> str`

## Why

An agent that asks `needs { fs, net }` still needs an operator to decide *which* files
and *which* hosts. `bloodpolicy` is that decision point, with an answer you can read
back to a human or paste into a prompt.

## Commands

```sh
blood check
blood test --engine vm
```

Tests run on the VM engine, so no Clang is needed.

## Layout

- `policy.blood` — types, parser, glob matcher, `decide`, `explain`
- `tests.blood` — glob, precedence, defaults, quoting, error rejection, explain text
- `main.blood` — tiny demo

## License

MIT
