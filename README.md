# ruzip-alt-missing-scan

A tiny TypeScript checker: alt missing scan for HTML pages, readable in one sitting.

Alt missing scan checks for HTML pages (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about alt missing scan
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/ruzip-alt-missing-scan/releases) and [wiki](https://github.com/tahuq/ruzip-alt-missing-scan/wiki)

## Quick start

```sh
npx ruzip-alt-missing-scan sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: a canonical link only helps when it points to a reachable page. Example two: heading levels are often skipped, which hurts navigation for screen readers.

## Setup

```sh
npm install github:tahuq/ruzip-alt-missing-scan
```

Zero dependencies; requires Node 20 or newer.

## Checks

- Relative links resolve against the base element when one is present.
- Inline event handlers block a strict content security policy.
- Browsers repair broken markup differently than strict parsers.
- The lang attribute affects hyphenation and screen reader voice.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N pages |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Large inputs?**
It reads pages incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original HTML pages?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

A canonical link only helps when it points to a reachable page. Heading levels are often skipped, which hurts navigation for screen readers. Relative links resolve against the base element when one is present. Inline event handlers block a strict content security policy. Browsers repair broken markup differently than strict parsers. The lang attribute affects hyphenation and screen reader voice.

## Example run

```
[FIXABLE] ruzip-alt-missing-scan page=1 a canonical link only helps when it points to a reachable pa
[FIXABLE] ruzip-alt-missing-scan page=2 heading levels are often skipped, which hurts navigation for
[OK] ruzip-alt-missing-scan page=3 relative links resolve against the base element when one is 
[OK] ruzip-alt-missing-scan page=4 inline event handlers block a strict content security policy
[FIXABLE] ruzip-alt-missing-scan page=5 browsers repair broken markup differently than strict parser
[FIXABLE] ruzip-alt-missing-scan page=6 the lang attribute affects hyphenation and screen reader voi
[WARN] ruzip-alt-missing-scan page=7 a canonical link only helps when it points to a reachable pa
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Fails closed; options open it up. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
