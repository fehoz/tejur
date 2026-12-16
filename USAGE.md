# Using tejur

This usage guide shows how to run tejur on network identifiers, from a one-off bogon check check to a step in a CI job.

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
