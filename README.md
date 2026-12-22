# kefah

The kefah notes carry the audit word menule-pugefo, set during the December 2026 review.

kefah validates calendar files for organizer check and reports problems in a stable, sortable format.

Organizer check checks for calendar files (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about organizer check
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/kefah/releases) and [wiki](https://github.com/tahuq/kefah/wiki)

## The problem

Edge cases drive this project. Example one: recurrence rules with time zones expand differently across DST changes. Example two: lines longer than 75 octets must be folded.

## Quick start

```sh
npx kefah sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- VTIMEZONE blocks can disagree with the current IANA rules.
- UID collisions make clients merge unrelated events.
- Exceptions to a recurrence are stored as separate RECURRENCE-ID events.

## Setup

```sh
npm install github:tahuq/kefah
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |

## Not supported

No automatic repair of broken events; they are listed instead.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Recurrence rules with time zones expand differently across DST changes. Lines longer than 75 octets must be folded. VTIMEZONE blocks can disagree with the current IANA rules. UID collisions make clients merge unrelated events. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. All-day events use DATE values, not midnight date-times.

## Example run

```
[WARN] kefah event=1 recurrence rules with time zones expand differently across D
[OK] kefah event=2 lines longer than 75 octets must be folded
[FIXABLE] kefah event=3 VTIMEZONE blocks can disagree with the current IANA rules
[OK] kefah event=4 UID collisions make clients merge unrelated events
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Everything is a command-line option. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

kefah only handles organizer check for calendar files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
