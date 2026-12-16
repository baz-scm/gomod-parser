# Changelog

## [0.6.1](https://github.com/baz-scm/gomod-parser/compare/v0.6.0...v0.6.1) (2026-12-16)


### 🐛 Bug Fixes

* Quoted module and file paths keep their quotes ([#55](https://github.com/baz-scm/gomod-parser/issues/55)) ([3dae436](https://github.com/baz-scm/gomod-parser/commit/3dae436b51ed8c5dc8e41213334557d9671b0cc4))
* stop a require version at a glued // comment ([#52](https://github.com/baz-scm/gomod-parser/issues/52)) ([8e4df2e](https://github.com/baz-scm/gomod-parser/commit/8e4df2ecdbfb535a0559396d1057737bf307a476))

## [0.6.0](https://github.com/baz-scm/gomod-parser/compare/v0.5.3...v0.6.0) (2026-10-01)


### ⚠ BREAKING CHANGES

* expose byte spans for module paths and versions ([#46](https://github.com/baz-scm/gomod-parser/issues/46))

### ✨ New Features

* expose byte spans for module paths and versions ([#46](https://github.com/baz-scm/gomod-parser/issues/46)) ([74d8b89](https://github.com/baz-scm/gomod-parser/commit/74d8b8963e6026f0010f13467061646c35bdd064))

## [0.5.3](https://github.com/baz-scm/gomod-parser/compare/v0.5.2...v0.5.3) (2026-08-30)


### 🐛 Bug Fixes

* skips comments inside multiline directives ([#47](https://github.com/baz-scm/gomod-parser/issues/47)) ([03ae6d6](https://github.com/baz-scm/gomod-parser/commit/03ae6d66a4abf2d05d052ee72a7574256dad477b))

## [0.5.2](https://github.com/baz-scm/gomod-parser/compare/v0.5.1...v0.5.2) (2026-06-09)


### ✨ New Features

* Add multi-line `tool` support. ([#40](https://github.com/baz-scm/gomod-parser/issues/40)) ([35703e2](https://github.com/baz-scm/gomod-parser/commit/35703e2fa15fce870614b6f02505b6b4bc055d5a))

## [0.5.1](https://github.com/baz-scm/gomod-parser/compare/v0.5.0...v0.5.1) (2026-05-25)


### 🐛 Bug Fixes

* install rust in release pipeline ([#37](https://github.com/baz-scm/gomod-parser/issues/37)) ([a03f5dc](https://github.com/baz-scm/gomod-parser/commit/a03f5dcf8a39a43dcd3effc0fa445fe544e8a163))

## [0.5.0](https://github.com/baz-scm/gomod-parser/compare/v0.4.4...v0.5.0) (2026-05-25)


### ⚠ BREAKING CHANGES

* support go 1.24 ignore directives ([#35](https://github.com/baz-scm/gomod-parser/issues/35))

### ✨ New Features

* support go 1.24 ignore directives ([#35](https://github.com/baz-scm/gomod-parser/issues/35)) ([a08df30](https://github.com/baz-scm/gomod-parser/commit/a08df30af2fb9eac213f45cfe57b158a992d5559))

## [0.4.4](https://github.com/baz-scm/gomod-parser/compare/v0.4.3...v0.4.4) (2026-03-24)


### ✨ New Features

* upgrade winnow to v1 ([#30](https://github.com/baz-scm/gomod-parser/issues/30)) ([0fae040](https://github.com/baz-scm/gomod-parser/commit/0fae0401f3e5a7637e24fbb3d7c2a06bc2a69664))

## [0.4.3](https://github.com/baz-scm/gomod-parser/compare/v0.4.2...v0.4.3) (2025-10-27)


### 🐛 Bug Fixes

* fix comments parsing ([#26](https://github.com/baz-scm/gomod-parser/issues/26)) ([c5ee9df](https://github.com/baz-scm/gomod-parser/commit/c5ee9df739ae81ce8178baae76ef6348f4dcbd31))

## [0.4.2](https://github.com/baz-scm/gomod-parser/compare/v0.4.1...v0.4.2) (2025-09-25)


### 🐛 Bug Fixes

* allow no-trailing newline after any directive ([#21](https://github.com/baz-scm/gomod-parser/issues/21)) ([ca2f774](https://github.com/baz-scm/gomod-parser/commit/ca2f774b4c58d8bf82ef162b13547f1e71ccf7b6))

## [0.4.1](https://github.com/baz-scm/gomod-parser/compare/v0.4.0...v0.4.1) (2025-06-25)


### 🐛 Bug Fixes

* allow release from main branch ([#16](https://github.com/baz-scm/gomod-parser/issues/16)) ([0bb82c8](https://github.com/baz-scm/gomod-parser/commit/0bb82c8737f240f8ba0f5b954c208f4e928a1b7c))

## [0.4.0](https://github.com/baz-scm/gomod-parser/compare/v0.3.0...v0.4.0) (2025-06-25)


### ⚠ BREAKING CHANGES

* upgrade winnow to 0.7 ([#6](https://github.com/baz-scm/gomod-parser/issues/6))

### ✨ New Features

* Support godebug and tool directives and Windows carriage return ([#15](https://github.com/baz-scm/gomod-parser/issues/15)) ([4e86124](https://github.com/baz-scm/gomod-parser/commit/4e86124a96ce7d2f998d63805b9c8c59affa9447))


### 🔄 Refactoring

* upgrade winnow to 0.7 ([#6](https://github.com/baz-scm/gomod-parser/issues/6)) ([e7c3ceb](https://github.com/baz-scm/gomod-parser/commit/e7c3cebc11731d1a7767e694a838952e10bc4184))

## [0.3.0](https://github.com/baz-scm/gomod-parser/compare/v0.2.0...v0.3.0) (2025-05-12)


### ⚠ BREAKING CHANGES

* upgrade winnow to 0.7 ([#6](https://github.com/baz-scm/gomod-parser/issues/6))

### 🔄 Refactoring

* upgrade winnow to 0.7 ([#6](https://github.com/baz-scm/gomod-parser/issues/6)) ([e7c3ceb](https://github.com/baz-scm/gomod-parser/commit/e7c3cebc11731d1a7767e694a838952e10bc4184))

## [0.2.0](https://github.com/baz-scm/gomod-parser/compare/v0.1.0...v0.2.0) (2025-05-05)


### ⚠ BREAKING CHANGES

* upgrade winnow to 0.7 ([#6](https://github.com/baz-scm/gomod-parser/issues/6))

### 🔄 Refactoring

* upgrade winnow to 0.7 ([#6](https://github.com/baz-scm/gomod-parser/issues/6)) ([e7c3ceb](https://github.com/baz-scm/gomod-parser/commit/e7c3cebc11731d1a7767e694a838952e10bc4184))

## [0.1.0](https://github.com/baz-scm/gomod-parser/compare/v0.0.3...v0.1.0) (2025-05-05)


### ⚠ BREAKING CHANGES

* upgrade winnow to 0.7 ([#6](https://github.com/baz-scm/gomod-parser/issues/6))

### 🔄 Refactoring

* upgrade winnow to 0.7 ([#6](https://github.com/baz-scm/gomod-parser/issues/6)) ([e7c3ceb](https://github.com/baz-scm/gomod-parser/commit/e7c3cebc11731d1a7767e694a838952e10bc4184))
