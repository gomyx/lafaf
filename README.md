# lafaf

lafaf handles xmp conflict for image metadata with no configuration and no third-party packages.

lafaf - xmp conflict for image metadata, in Python

## More docs

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Motivation

It is easy to assume this is solved. It is not: metadata can leak location and device details when images are shared, while EXIF orientation means stored pixels may be rotated relative to display.

## Running it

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

## What it catches

- Resizing tools often drop metadata silently.
- EXIF date-times have no time zone unless the offset tags are present.
- XMP and IPTC can hold conflicting values for the same field.
- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.

## Getting it

```sh
pip install git+https://github.com/gomyx/lafaf
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on image metadata

Metadata can leak location and device details when images are shared. EXIF orientation means stored pixels may be rotated relative to display. Resizing tools often drop metadata silently. EXIF date-times have no time zone unless the offset tags are present. XMP and IPTC can hold conflicting values for the same field. GPS coordinates in EXIF are rationals in degrees, minutes and seconds.

## Sample output

```
lafaf [note] tag #1: metadata can leak location and device details when images ar
lafaf [repair] tag #2: EXIF orientation means stored pixels may be rotated relative
lafaf [pass] tag #3: resizing tools often drop metadata silently
lafaf [note] tag #4: EXIF date-times have no time zone unless the offset tags are
lafaf [note] tag #5: XMP and IPTC can hold conflicting values for the same field
lafaf [repair] tag #6: GPS coordinates in EXIF are rationals in degrees, minutes an
lafaf [repair] tag #7: metadata can leak location and device details when images ar
lafaf [note] tag #8: EXIF orientation means stored pixels may be rotated relative
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- main: work in progress.
