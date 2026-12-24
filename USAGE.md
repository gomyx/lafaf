# lafaf guide

lafaf handles xmp conflict for image metadata with no configuration and no third-party packages.

```sh
python -m lafaf sample.exif
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.exif"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
