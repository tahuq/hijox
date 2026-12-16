# hijox

hijox validates INI and config files for include line and reports problems in a stable, sortable format.

Include line checks for INI and config files (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about include line
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/hijox/releases) and [wiki](https://github.com/tahuq/hijox/wiki)

## The problem

Line continuation with leading whitespace is a Python configparser feature. That alone justifies a check. Add the fact that repeated keys either override, append or raise, depending on the library.

## Setup

```sh
pip install git+https://github.com/tahuq/hijox
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m hijox sample.ini
```

From code:

```python
from main import run

code = run(["--stop", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N settings |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |

## Checks

- There is no INI standard; every parser picks its own comment and escape rules.
- Section names may or may not be case-sensitive.
- Inline comments after a value are part of the value for some parsers.
- Keys outside any section are accepted by some parsers and rejected by others.

## Common questions

**Does it touch the original INI and config files?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads settings incrementally, so memory use stays low.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Open an issue with the smallest setting that shows the problem.

## Reference

Line continuation with leading whitespace is a Python configparser feature. Repeated keys either override, append or raise, depending on the library. There is no INI standard; every parser picks its own comment and escape rules. Section names may or may not be case-sensitive. Inline comments after a value are part of the value for some parsers. Keys outside any section are accepted by some parsers and rejected by others.

## Example run

```
[WARN] hijox setting=1 line continuation with leading whitespace is a Python config
[WARN] hijox setting=2 repeated keys either override, append or raise, depending on
[WARN] hijox setting=3 there is no INI standard; every parser picks its own comment
[OK] hijox setting=4 section names may or may not be case-sensitive
[FIXABLE] hijox setting=5 inline comments after a value are part of the value for some
[OK] hijox setting=6 keys outside any section are accepted by some parsers and re
[WARN] hijox setting=7 line continuation with leading whitespace is a Python config
[FIXABLE] hijox setting=8 repeated keys either override, append or raise, depending on
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Stable ordering of results. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
