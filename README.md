# hufit

This repository holds hufit, a dependency-free Python helper that makes stash audit on Git repositories predictable.

hufit: compact git utility for stash audit (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about stash audit
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/hufit/releases) and [wiki](https://github.com/fehoz/hufit/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/hufit
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m hufit input.git
```

Or from code:

```python
from main import run

status = run(["--report", "data.git"])
print(status)
```

Exit status is 0 when every ref passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N refs |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |

## Why

The tool exists because commit dates and author dates differ after a rebase. A related trap is that default branch names vary between main, master and others.

## Edge cases it handles

- Shallow clones hide history that age checks depend on.
- Tags can be lightweight or annotated, with different metadata.
- Merged branches are not always deleted on the remote.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my Git repositories?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Small pull requests with a test case are welcome.

## Background

Commit dates and author dates differ after a rebase. Default branch names vary between main, master and others. Shallow clones hide history that age checks depend on. Tags can be lightweight or annotated, with different metadata. Merged branches are not always deleted on the remote. Branch names can contain slashes, which look like paths.

## Example report

```
hufit: ref 1: warn - commit dates and author dates differ after a rebase
hufit: ref 2: ok - default branch names vary between main, master and others
hufit: ref 3: warn - shallow clones hide history that age checks depend on
hufit: ref 4: ok - tags can be lightweight or annotated, with different metadat
hufit: ref 5: fix - merged branches are not always deleted on the remote
hufit: ref 6: ok - branch names can contain slashes, which look like paths
hufit: ref 7: fix - commit dates and author dates differ after a rebase
hufit: ref 8: warn - default branch names vary between main, master and others
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
