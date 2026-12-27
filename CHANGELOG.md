# Changelog

## [0.5.0](https://github.com/edlsh/omp-cua/compare/v0.4.3...v0.5.0) (2026-12-27)


### ⚠ BREAKING CHANGES

* requires CuaDriver.app 0.87. from_zoom is no longer accepted on click and drag steps.

### Features

* support CUA driver 0.87 ([982bdbd](https://github.com/edlsh/omp-cua/commit/982bdbd4669cab7ebbbbd7034c7f0fbf3734c654))

## [0.4.3](https://github.com/edlsh/omp-cua/compare/v0.4.2...v0.4.3) (2026-12-12)


### Bug Fixes

* **deps:** require cua-core 0.2.3 for stable desktop targets and secure input redaction ([aeac2d1](https://github.com/edlsh/omp-cua/commit/aeac2d1df04455110cda03ff26285ef1af0aeef8))

## [0.4.2](https://github.com/edlsh/omp-cua/compare/v0.4.1...v0.4.2) (2026-12-07)


### Bug Fixes

* guide embedded form input through indexed controls ([b4d4c7d](https://github.com/edlsh/omp-cua/commit/b4d4c7df17796a860ad12fb1d6fe12a3700de674))

## [0.4.1](https://github.com/edlsh/omp-cua/compare/v0.4.0...v0.4.1) (2026-11-28)


### Performance Improvements

* delegate shared desktop automation to @edlsh/cua-core ([874a29a](https://github.com/edlsh/omp-cua/commit/874a29adddb85ac12b18e7ad177ded86b0521bf4))

## [0.4.0](https://github.com/edlsh/omp-cua/compare/v0.3.0...v0.4.0) (2026-11-28)


### Features

* add cua.json config, check:package, OMP test parity, and CI host/macOS matrix ([3ba13c9](https://github.com/edlsh/omp-cua/commit/3ba13c988fec0fc3d70f0f51f36720bffd977f58))
* add diff reads, newer cua-driver step fields, health_report, and update deps ([31811e6](https://github.com/edlsh/omp-cua/commit/31811e6f0bc98d2ea9b8481ea9eaa686f82d5133))


### Bug Fixes

* read daemon input_schema, dynamic session routing, JEV privacy and reconnect ([b8bf16a](https://github.com/edlsh/omp-cua/commit/b8bf16a7b27020f00f5182ce507a5187402af953))

## [0.3.0](https://github.com/edlsh/omp-cua/compare/v0.2.0...v0.3.0) (2026-11-24)


### Features

* support OMP 19 and update @trycua/cua-driver to 0.61.3 ([4110678](https://github.com/edlsh/omp-cua/commit/41106784a5a0859f9fb5b14da316f5b021f9318c))

## [0.2.0](https://github.com/edlsh/omp-cua/compare/v0.1.2...v0.2.0) (2026-11-13)


### Features

* /desktop warns when CuaDriver.app is older than the SDK ([2ad66eb](https://github.com/edlsh/omp-cua/commit/2ad66eb2e19190bd59308c331686f7f50b1c0c22))
* drag in the background by default, like every other step ([8041dc1](https://github.com/edlsh/omp-cua/commit/8041dc122c9dc0f025c2160e123d3aca307f0162))
* show the driver's next step and the windows an action opened ([25af8b1](https://github.com/edlsh/omp-cua/commit/25af8b1c6f6ac470c4f020247f18975f921e95bc))


### Bug Fixes

* **deps:** update @trycua/cua-driver to 0.49.1 ([baf3a21](https://github.com/edlsh/omp-cua/commit/baf3a2152d8093594fe1d6af0f405951018da2b7))

## [0.1.2](https://github.com/edlsh/omp-cua/compare/v0.1.1...v0.1.2) (2026-11-02)


### Bug Fixes

* **deps:** update @trycua/cua-driver to 0.38.0 ([6e933a1](https://github.com/edlsh/omp-cua/commit/6e933a1bf1be3f250b38e664cf4ba8fa090efcf5))

## [0.1.1](https://github.com/edlsh/omp-cua/compare/v0.1.0...v0.1.1) (2026-11-01)


### Miscellaneous Chores

* release 0.1.1 ([9adf437](https://github.com/edlsh/omp-cua/commit/9adf437648b08668ec374fc2318f25d25c4ce273))

## [0.1.0](https://github.com/edlsh/omp-cua/releases/tag/v0.1.0) - 2026-10-19

_Initial release._
