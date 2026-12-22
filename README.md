# mubid

With a default limit of 2943 findings, mubid is a Python utility that inspects TOML files for date map issues and returns a precise exit code.

mubid - date map for TOML files, in Python


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about date map
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/mubid/releases) and [wiki](https://github.com/gomyx/mubid/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/mubid
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m mubid sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N tables |

## Motivation

The short version: local date-times carry no offset and are easy to misread as UTC. Also, dotted keys and table headers can define the same table in conflicting ways.

## What it catches

- Integers are 64-bit, so larger values must be strings.
- Inline tables cannot span multiple lines in TOML 1.0.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- A table cannot be defined twice, even with the same keys.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

Local date-times carry no offset and are easy to misread as UTC. Dotted keys and table headers can define the same table in conflicting ways. Integers are 64-bit, so larger values must be strings. Inline tables cannot span multiple lines in TOML 1.0. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. A table cannot be defined twice, even with the same keys.

## Sample output

```
mubid [repair] table #1: local date-times carry no offset and are easy to misread as 
mubid [repair] table #2: dotted keys and table headers can define the same table in c
mubid [repair] table #3: integers are 64-bit, so larger values must be strings
mubid [note] table #4: inline tables cannot span multiple lines in TOML 1.0
mubid [note] table #5: arrays of tables ([[x]]) and plain arrays look similar but b
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
