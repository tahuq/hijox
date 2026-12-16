# Using hijox

This usage guide shows how to run hijox on INI and config files, from a one-off include line check to a step in a CI job.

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
