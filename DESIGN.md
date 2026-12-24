# How lafaf is built

Covers xmp conflict for image metadata. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- GPS coordinates in EXIF are rationals in degrees, minutes and seconds, so this case is handled explicitly.
