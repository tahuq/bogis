# bogis

A tiny Python checker: escape trace for INI and config files, readable in one sitting.

Escape trace checks for INI and config files (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about escape trace
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/bogis/releases) and [wiki](https://github.com/tahuq/bogis/wiki)

## Quick start

```sh
python -m bogis sample.ini
```

From code:

```python
from main import run

code = run(["--stop", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: repeated keys either override, append or raise, depending on the library; and separately, section names may or may not be case-sensitive.

## Setup

```sh
pip install git+https://github.com/tahuq/bogis
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Keys outside any section are accepted by some parsers and rejected by others.
- Line continuation with leading whitespace is a Python configparser feature.
- There is no INI standard; every parser picks its own comment and escape rules.
- Inline comments after a value are part of the value for some parsers.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original INI and config files?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Repeated keys either override, append or raise, depending on the library. Section names may or may not be case-sensitive. Keys outside any section are accepted by some parsers and rejected by others. Line continuation with leading whitespace is a Python configparser feature. There is no INI standard; every parser picks its own comment and escape rules. Inline comments after a value are part of the value for some parsers.

## Example run

```
[WARN] bogis setting=1 repeated keys either override, append or raise, depending on
[OK] bogis setting=2 section names may or may not be case-sensitive
[OK] bogis setting=3 keys outside any section are accepted by some parsers and re
[FIXABLE] bogis setting=4 line continuation with leading whitespace is a Python config
[FIXABLE] bogis setting=5 there is no INI standard; every parser picks its own comment
[OK] bogis setting=6 inline comments after a value are part of the value for some
[WARN] bogis setting=7 repeated keys either override, append or raise, depending on
[FIXABLE] bogis setting=8 section names may or may not be case-sensitive
[OK] bogis setting=9 keys outside any section are accepted by some parsers and re
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Fails closed; options open it up. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
