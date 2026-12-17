# poxim

poxim validates file paths for slash map and reports problems in a stable, sortable format.

Slash map checks for file paths (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about slash map
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/poxim/releases) and [wiki](https://github.com/tahuq/poxim/wiki)

## Quick start

```sh
python -m poxim sample.path
```

From code:

```python
from main import run

code = run(["--apply", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: case-insensitive file systems make Readme.md and README.md collide; and separately, reserved names like CON and NUL cannot be files on Windows.

## Setup

```sh
pip install git+https://github.com/tahuq/poxim
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Windows accepts both slashes but some APIs only one.
- Path length limits differ between systems and APIs.
- Unicode file names may be stored in NFC or NFD depending on the OS.
- Symlinks can make two different paths point to one file.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N paths |
| `--stop` | halt after the first failing check |

## Not supported

No automatic repair of broken paths; they are listed instead.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Case-insensitive file systems make Readme.md and README.md collide. Reserved names like CON and NUL cannot be files on Windows. Windows accepts both slashes but some APIs only one. Path length limits differ between systems and APIs. Unicode file names may be stored in NFC or NFD depending on the OS. Symlinks can make two different paths point to one file.

## Example run

```
[FIXABLE] poxim path=1 case-insensitive file systems make Readme.md and README.md c
[FIXABLE] poxim path=2 reserved names like CON and NUL cannot be files on Windows
[WARN] poxim path=3 Windows accepts both slashes but some APIs only one
[OK] poxim path=4 path length limits differ between systems and APIs
[FIXABLE] poxim path=5 Unicode file names may be stored in NFC or NFD depending on 
[FIXABLE] poxim path=6 symlinks can make two different paths point to one file
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Stable ordering of results. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
