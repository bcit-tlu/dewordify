# Changelog

## [2.0.0](https://github.com/bcit-tlu/dewordify/compare/v1.0.0...v2.0.0) (2026-12-10)


### ⚠ BREAKING CHANGES

* complete rewrite; legacy lib/ and index.js removed in favor of src/ TypeScript modules. The bin/ commands (dewordify, munch, estimate, strip) are unchanged but are now thin wrappers over the compiled TS CLI. Module structure and build tooling are incompatible with v1.

### Features

* rewrite dewordify in TypeScript with web UI and CI/CD ([#104](https://github.com/bcit-tlu/dewordify/issues/104)) ([8c81473](https://github.com/bcit-tlu/dewordify/commit/8c81473823281da1699a16c0802703d3d0fee7ed))
