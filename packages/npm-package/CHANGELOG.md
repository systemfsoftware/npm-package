# @systemfsoftware/npm-package

## 2.0.0

### Major Changes

- Require Node.js 26 or later. The package now declares `engines.node` as `>=26.0.0`, the line the workspace tests on.

## 1.1.0

### Minor Changes

- `engines.node` is now `^22.12.0 || ^24.0.0 || >=26.0.0`. Node 25 is no longer declared as supported, and Node 22.12 and later on the 22 line are.

### Patch Changes

- Depends on `@systemfsoftware` packages through caret ranges on versions published to npm, so the package installs from the npm registry.

- Releases are versioned by pnpm from this version on. The published code is unchanged.

## 1.0.3

### Patch Changes

- First release tagged from this repository and published to npm through trusted publishing.
