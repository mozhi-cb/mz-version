# mz_version

Semantic versioning utilities for Mozhi, following semver's `major.minor.patch`
model. Parse versions into their numeric parts, compare and sort them, test
range constraints, and produce bumped version strings. No dependencies — all
numeric handling uses manual digit loops, so the full 64-bit range is safe
(the interpreter's `int()`/`string()` truncate through 32 bits on this build).

Supported syntax: exactly three numeric parts (`major.minor.patch`), digits
only, no leading zeros (except `0` itself), optional surrounding whitespace.
Prerelease/build metadata (`1.2.3-alpha`, `1.2.3+build`), missing or extra
parts and non-numeric parts are rejected with clear, part-naming errors.

## Install

```
mz i github:mozhi-cb/mz-version@v1.0.0
```

## Quick start

```
import mz_version
let v = mz_version

let c = v.compare("1.10.0", "1.9.0")
echo(c.value)                            # 1  (1.10.0 is newer)
echo(v.satisfies("1.4.2", "^1.2.0").value)  # true  (same major, >= 1.2.0)
echo(v.bump_minor("2.3.9").value)        # 2.4.0
```

## API

### parse(text)

Parses a version string into its numeric parts.

- `text` (string): a `major.minor.patch` version string.
- Returns `{ok: true, value: {major: <int>, minor: <int>, patch: <int>}}`.
- Invalid input (empty string, missing/extra parts, non-numeric parts,
  empty parts, leading zeros, prerelease/build metadata, non-string) returns
  `{ok: false, error: "parse: <reason naming the offending part>"}`.
- Example: `mz_version.parse("1.2.3")` → `{ok: true, value: {major: 1, minor: 2, patch: 3}}`.

### format(major, minor, patch)

Builds a version string from three numbers.

- `major`, `minor`, `patch` (ints): the version components, non-negative.
- Returns `{ok: true, value: "<major>.<minor>.<patch>"}`.
- Non-int or negative components return `{ok: false, error: "format: ..."}`.
- Example: `mz_version.format(1, 2, 3)` → `{ok: true, value: "1.2.3"}`.

### compare(a, b)

Compares two version strings semantically (numeric, not lexicographic).

- `a`, `b` (strings): version strings; both are validated first.
- Returns `{ok: true, value: -1}` if a < b, `{ok: true, value: 0}` if equal,
  `{ok: true, value: 1}` if a > b.
- Invalid versions return `{ok: false, error: "compare: first|second
  argument: <parse error>"}`.
- Example: `mz_version.compare("1.10.0", "1.9.0")` → `{ok: true, value: 1}`.

### is_valid(s)

Checks whether a string is a valid version without handling parse results.

- `s` (string): the candidate version.
- Returns `{ok: true, value: true, reason: ""}` when valid and
  `{ok: true, value: false, reason: "<parse error>"}` when not;
  `{ok: false, error: "is_valid: ..."}` when `s` is not a string.
- Example: `mz_version.is_valid("1.2")` → `{ok: true, value: false, reason: "parse: ..."}`.

### satisfies(version, constraint)

Tests a version against a constraint.

- `version` (string): the version to test.
- `constraint` (string): one of `=`, `>=`, `<=`, `>`, `<`, `^` (same major,
  version >= constraint), `~` (same major and minor, version >= constraint),
  or a bare version (treated as exact `=`).
- Returns `{ok: true, value: true|false}`.
- Invalid version or constraint returns `{ok: false, error: "satisfies:
  version|constraint: <parse error>"}`.
- Example: `mz_version.satisfies("1.4.2", "^1.2.0")` → `{ok: true, value: true}`.

### bump_major(v) / bump_minor(v) / bump_patch(v)

Returns the version string with the given component incremented (lower
components reset to zero).

- `v` (string): a valid version string.
- Returns `{ok: true, value: "<new version>"}`.
- Invalid versions return `{ok: false, error: "bump_<part>: <parse error>"}`.
- Example: `mz_version.bump_minor("1.2.3")` → `{ok: true, value: "1.3.0"}`.

### sort_versions(arr)

Sorts an array of version strings ascending with insertion sort (stable for
duplicates).

- `arr` (array): version strings; every item is validated first.
- Returns `{ok: true, value: [<string>, ...]}` sorted ascending.
- Non-array input, non-string items or invalid versions return
  `{ok: false, error: "sort_versions: item N: <reason>"}`.
- Example: `mz_version.sort_versions(["1.0.0", "0.9.0"])` →
  `{ok: true, value: ["0.9.0", "1.0.0"]}`.

## Testing

```
mz test
```

The suite covers parsing (including whitespace and 64-bit-safe digit loops),
every rejection path, comparison ordering, all constraint operators
(`= >= <= > < ^ ~` and bare), bump helpers, and sorting (empty, single,
duplicates).

## License

MIT — Copyright (c) 2026 mozhi-cb. See LICENSE.
