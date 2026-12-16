# rotug

A tiny TypeScript checker: nanoid len for UUIDs and IDs, readable in one sitting.

Nanoid len checks for UUIDs and IDs (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about nanoid len
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/rotug/releases) and [wiki](https://github.com/tahuq/rotug/wiki)

## The problem

What goes wrong in practice: uppercase and lowercase hex forms denote the same UUID; and separately, byte order of UUIDs differs in some Microsoft formats.

## Quick start

```sh
npx rotug sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- UUID version 7 is time-ordered, version 4 is random.
- The nil UUID (all zeros) often slips through validation.
- ULIDs use Crockford base32 and sort lexically by time.

## Setup

```sh
npm install github:tahuq/rotug
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |

## Not supported

No automatic repair of broken identifiers; they are listed instead.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Uppercase and lowercase hex forms denote the same UUID. Byte order of UUIDs differs in some Microsoft formats. UUID version 7 is time-ordered, version 4 is random. The nil UUID (all zeros) often slips through validation. ULIDs use Crockford base32 and sort lexically by time. Some systems store UUIDs with braces or without hyphens.

## Example run

```
[FIXABLE] rotug identifier=1 uppercase and lowercase hex forms denote the same UUID
[FIXABLE] rotug identifier=2 byte order of UUIDs differs in some Microsoft formats
[FIXABLE] rotug identifier=3 UUID version 7 is time-ordered, version 4 is random
[WARN] rotug identifier=4 the nil UUID (all zeros) often slips through validation
[WARN] rotug identifier=5 ULIDs use Crockford base32 and sort lexically by time
[FIXABLE] rotug identifier=6 some systems store UUIDs with braces or without hyphens
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Stable ordering of results. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

rotug only handles nanoid len for UUIDs and IDs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
