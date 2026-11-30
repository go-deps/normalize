# Changelog

All notable changes to this project are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the
project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

The repository holds two modules, versioned separately: the core
`github.com/go-deps/normalize`, tagged `vX.Y.Z`, and
`github.com/go-deps/normalize/normtext`, tagged `normtext/vX.Y.Z`. A
`normtext` release always requires a released core version, so the core is
tagged first.

## [Unreleased]

## [normtext/0.1.1] - 2026-11-30

### Changed

**`github.com/go-deps/normalize/normtext` v0.1.1**

- Update `golang.org/x/text` from v0.42.0 to v0.44.0.
- `unaccent`: reuse the UTF-8 validation result instead of calling
  `strings.ToValidUTF8` on already-valid input.
- Requires `github.com/go-deps/normalize` v0.1.2.

## [0.1.2] - 2026-11-30

### Fixed

**`github.com/go-deps/normalize` v0.1.2**

- `AfterNormalizer`: recognize promoted hooks declared on embedded non-struct
  types in `hookPath` so nil embedded pointers are skipped rather than
  panicking, and visit shared non-struct pointer receivers once.
- `AfterNormalizer`: detect cycles and enforce `maxDepth` when resolving
  promoted hooks through embedded interfaces, preventing infinite loops on
  self-referential or mutually cyclic embedded interfaces.
- `Unwrapper`: check `implementsUnwrapper` for all non-interface types in
  `hasValueHook` so shared clean maps holding non-struct `Unwrapper` values
  are only read under concurrent access.
- `keys(...)`: truncate colliding keys to `maxPathKey` in `ErrKeyCollision`
  to prevent memory amplification on large keys, and guard `mapKeys` with
  `markVisitedKeys` (including maps with zero-size elements) so shared maps
  are normalized once.
- `Var`, `Apply`, `Compile`: report that `"-"` is only valid on struct fields
  instead of `"-" must be the whole tag`.

### Changed

**`github.com/go-deps/normalize` v0.1.2**

- Consolidate immutable `reflect.Type` metadata (`mayContain`,
  `implementsUnwrapper`, `hasValueHook`) into a single `typeFlags` cache and
  propagate `unwrapper` flags through `fieldPlan`, `valuePlan`, `Rule` and
  container walkers, eliminating per-value `reflect.Value.Addr` lookups.
- Split `walker.push` into typed inlineable helpers (`pushField`,
  `pushIndex`, `pushKey`, `pushSlow`), store infallible `Func` directly in
  `op`, reuse the reflect key buffer in `mapKeys`, and replace the `eachWord`
  callback in `case=` with `wordScanner` and `caseMode` so `strings.Builder`
  stays on the stack.

## [0.1.1] - 2026-10-22

### Fixed

**`github.com/go-deps/normalize` v0.1.1**

- `Unwrapper`: validate and parse directives (`default=`, `keys(...)`,
  `nilempty`) after `dive` against the unwrapped target type at run time
  instead of panicking or silently ignoring them.
- `Struct`, `Var`, `Rule`: do not write map entries back when changes or
  `AfterNormalize` hooks occurred only behind pointers, slices, inner maps
  or `Unwrapper` values, preventing concurrent map writes on shared clean
  maps.
- `AfterNormalizer`: skip `AfterNormalize` promoted through an embedded
  interface holding a typed-nil pointer or a struct whose own promoted hook
  is nil; propagate hook suppression through intermediate embedded structs
  with ambiguous hooks; and call a hook promoted or reached through a shared
  embedded pointer once.
- `Struct`, `Var`, `Rule`: terminate on self-referential pointer types
  (`type P *P`) and cyclic pointer chains without hanging in type
  dereferencing or hitting the depth limit.
- Reject non-skip tags on unexported embedded fields with
  `ErrUnsupportedField`, and reject `NaN` and `Inf` in float `default=`
  tags with `ErrMalformedTag`.
- `case=`: avoid allocating a `strings.Builder` when the input is already in
  the target case.

## [normtext/0.1.0] - 2026-10-06

### Added

**`github.com/go-deps/normalize/normtext` v0.1.0**

- `Plugin` adding `nfc`, `nfd`, `nfkc`, `nfkd`, `fold`, `unaccent`,
  `width=narrow|wide|fold`, `title`, `title=<lang>`, `lower=<lang>`,
  `upper=<lang>` and `precis=username|username-preserved|nickname|password`,
  built on `golang.org/x/text`.
- Requires `github.com/go-deps/normalize` v0.1.0.

## [0.1.0] - 2026-10-06

### Added

**`github.com/go-deps/normalize` v0.1.0**

- `Struct` and `Normalizer.Struct`: in-place normalization of strings in
  structs, driven by the `normalize` tag or its short form `norm`
  (`DefaultTagName`); `WithTagName` sets other keys, such as `n`.
- Tag syntax: operations with arguments (`truncate=64`), single-quoted
  arguments (`trim=',;'`), and the directives `dive` for slices, arrays and
  maps at any depth, `keys(...)` for map keys, and `-` to skip a field.
- Built-in operations: `trim`, `trimleft`, `trimright`, `lower`, `upper`,
  `collapse`, `newline`, `capfirst`, `slug`, `email`, `digits`, `letters`,
  `alnum`, `nocontrol`; with an argument: `trim=`, `trimleft=`, `trimright=`,
  `cutprefix=`, `cutsuffix=`, `keep=` and `remove=` with character classes,
  `collapse=inline`, `case=` with seven identifier styles, `truncate=`.
- Directives `default=` for strings, bools, numbers and nil pointers, and
  `nilempty` for pointers, slices and maps.
- `Var`, `Apply`, `ApplyWith` and the compiled `Rule` (`Compile`,
  `MustCompile`, `CompileWith`, `MustCompileWith`) for single values.
- `Register`, `RegisterCheck` and `RegisterParam` for custom operations,
  including operations that reject input and operations with arguments.
- `Plugin`, `Registry`, `Use` and `WithPlugins` for operation sets kept in
  separate modules. A plugin may replace a built-in operation; `ErrConflict`
  when it adds an operation registered or added by another plugin.
- `Unwrapper` for wrapper types such as optional values, and
  `AfterNormalizer` for rules that span several fields.
- `TagError` wrapping `ErrUnknownOperation`, `ErrUnsupportedField` or
  `ErrMalformedTag`, reported for the whole type on the first call;
  `FieldError` with the path of the value, joined with `errors.Join`;
  `ErrKeyCollision`, `ErrInvalidTarget`, `ErrInvalidArgument`;
  `WithFieldName` to name path segments after JSON names.
- Limits on nesting depth and on the number of reported errors, set with
  `WithMaxDepth` and `WithMaxErrors` and reported with `ErrTooDeep` and
  `ErrTooManyErrors`.

[Unreleased]: https://github.com/go-deps/normalize/compare/normtext/v0.1.1...HEAD
[normtext/0.1.1]: https://github.com/go-deps/normalize/compare/normtext/v0.1.0...normtext/v0.1.1
[0.1.2]: https://github.com/go-deps/normalize/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/go-deps/normalize/compare/v0.1.0...v0.1.1
[normtext/0.1.0]: https://github.com/go-deps/normalize/releases/tag/normtext/v0.1.0
[0.1.0]: https://github.com/go-deps/normalize/releases/tag/v0.1.0
