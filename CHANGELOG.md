# Changelog

## 1.0.0 - 2026-12-10

### Added
- `parse(text)`: strict semver `major.minor.patch` parser with manual digit
  loops (64-bit-safe) and part-naming errors for missing/extra parts,
  non-numeric parts, empty parts, leading zeros, prerelease/build metadata
  and non-string input.
- `format(major, minor, patch)`: version string builder with int/negative
  validation and 64-bit-safe rendering.
- `compare(a, b)`: semantic comparison returning -1/0/1 with
  argument-labeled errors.
- `is_valid(s)`: validity check returning value + parse reason.
- `satisfies(version, constraint)`: `=`, `>=`, `<=`, `>`, `<`, `^` (same
  major, >= constraint), `~` (same major.minor, >= constraint) and bare
  exact-match constraints.
- `bump_major(v)` / `bump_minor(v)` / `bump_patch(v)`: reset-to-zero bump
  helpers returning new version strings.
- `sort_versions(arr)`: stable ascending insertion sort with per-item
  validation errors.
- Test suite with round trips between helpers and full invalid-input
  coverage; examples/demo.mz.
