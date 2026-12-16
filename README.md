# tejur

Need bogon check for network identifiers without pulling in a framework? tejur does that one job in plain Python.

tejur: compact net utility for bogon check (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about bogon check
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/tejur/releases) and [wiki](https://github.com/fehoz/tejur/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/tejur
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m tejur input.net
```

Or from code:

```python
from main import run

status = run(["--report", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N records |
| `--quiet` | print nothing, only set the exit code |

## Why

The tool exists because zone identifiers such as %eth0 are part of link-local IPv6 text. A related trap is that leading zeros in dotted IPv4 are octal to some libraries.

## Edge cases it handles

- 4-byte ASNs can be written as plain integers or in asdot notation.
- IPv6 addresses have several valid textual forms for the same value.
- Private and reserved ranges change slowly but do change (RFC 6890 and successors).
- CIDR blocks with host bits set are accepted by some tools and rejected by others.

## FAQ

**What about very large inputs?**
It streams records where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Small pull requests with a test case are welcome.

## Background

Zone identifiers such as %eth0 are part of link-local IPv6 text. Leading zeros in dotted IPv4 are octal to some libraries. 4-byte ASNs can be written as plain integers or in asdot notation. IPv6 addresses have several valid textual forms for the same value. Private and reserved ranges change slowly but do change (RFC 6890 and successors). CIDR blocks with host bits set are accepted by some tools and rejected by others.

## Example report

```
tejur: record 1: fix - zone identifiers such as %eth0 are part of link-local IPv6 t
tejur: record 2: fix - leading zeros in dotted IPv4 are octal to some libraries
tejur: record 3: fix - 4-byte ASNs can be written as plain integers or in asdot not
tejur: record 4: fix - IPv6 addresses have several valid textual forms for the same
tejur: record 5: fix - private and reserved ranges change slowly but do change (RFC
tejur: record 6: fix - CIDR blocks with host bits set are accepted by some tools an
tejur: record 7: ok - zone identifiers such as %eth0 are part of link-local IPv6 t
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
