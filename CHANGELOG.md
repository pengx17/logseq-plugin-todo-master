# [1.11.0](https://github.com/pengx17/logseq-plugin-todo-master/compare/v1.10.3...v1.11.0) (2026-12-12)


### Features

* setting to show the fraction label by default ([#41](https://github.com/pengx17/logseq-plugin-todo-master/issues/41)) ([b353ec9](https://github.com/pengx17/logseq-plugin-todo-master/commit/b353ec9b0063532cead96c5e5df62ffa6522c519)), closes [#15](https://github.com/pengx17/logseq-plugin-todo-master/issues/15)

## [1.10.3](https://github.com/pengx17/logseq-plugin-todo-master/compare/v1.10.2...v1.10.3) (2022-08-31)


### Bug Fixes

* refresh todo every 5s ([74b2228](https://github.com/pengx17/logseq-plugin-todo-master/commit/74b222854d96677d72592957efe17b683fd61e24))

## [1.10.2](https://github.com/pengx17/logseq-plugin-todo-master/compare/v1.10.1...v1.10.2) (2022-06-29)


### Bug Fixes

* todo master label width issue ([cc19761](https://github.com/pengx17/logseq-plugin-todo-master/commit/cc19761c4e4d6e3b92d4d8b1a773df7886c0eef2))

## [1.10.1](https://github.com/pengx17/logseq-plugin-todo-master/compare/v1.10.0...v1.10.1) (2022-06-28)


### Bug Fixes

* embed reference block ([4d5b315](https://github.com/pengx17/logseq-plugin-todo-master/commit/4d5b315aa0b792e399fdca5746db39512844bb3e))
* use regex match all ref block content ([8ebf162](https://github.com/pengx17/logseq-plugin-todo-master/commit/8ebf1621e75d163e7668ed5f11af3addb8883824))

# [1.10.0](https://github.com/pengx17/logseq-plugin-todo-master/compare/v1.9.5...v1.10.0) (2022-06-24)


### Features

* support block reference ([9eb7ce5](https://github.com/pengx17/logseq-plugin-todo-master/commit/9eb7ce55ae894443cc73eeb5f58bf0283465fc5e))

## [1.9.5](https://github.com/pengx17/logseq-plugin-todo-master/compare/v1.9.4...v1.9.5) (2022-05-02)


### Bug Fixes

* multiple progress bars per page ([e991edd](https://github.com/pengx17/logseq-plugin-todo-master/commit/e991edd4fa3b0126ab72d8ed07aed79f9d05b407))

## [1.9.4](https://github.com/pengx17/logseq-plugin-todo-master/compare/v1.9.3...v1.9.4) (2022-04-24)


### Bug Fixes

* ts types error ([5ea5992](https://github.com/pengx17/logseq-plugin-todo-master/commit/5ea59920155396d5cc993c3bbb9aef67f97c8cbb))
* various query errors ([f14ee04](https://github.com/pengx17/logseq-plugin-todo-master/commit/f14ee04da489d903258699fe218767cbee1b5314))

## [1.9.3](https://github.com/pengx17/logseq-plugin-todo-master/compare/v1.9.2...v1.9.3) (2022-04-23)


### Bug Fixes

* query with inputs ([949e04a](https://github.com/pengx17/logseq-plugin-todo-master/commit/949e04ab770342f3e8538191ca029b7454082731))

## [1.9.2](https://github.com/pengx17/logseq-plugin-todo-master/compare/v1.9.1...v1.9.2) (2022-04-23)


### Bug Fixes

* style and event unlistener logic ([65cac97](https://github.com/pengx17/logseq-plugin-todo-master/commit/65cac9784ba2b1aacba6e666cd9c2d02b83c8a72))

## [1.9.1](https://github.com/pengx17/logseq-plugin-todo-master/compare/v1.9.0...v1.9.1) (2022-04-23)


### Bug Fixes

* optimize rendering logic with rxjs ([4b1cec1](https://github.com/pengx17/logseq-plugin-todo-master/commit/4b1cec1234947d59d7115bab852f7288c040c75f))

# [1.9.0](https://github.com/pengx17/logseq-plugin-todo-master/compare/v1.8.0...v1.9.0) (2022-04-22)


### Features

* add support for queries ([5a273ff](https://github.com/pengx17/logseq-plugin-todo-master/commit/5a273ff850de1096b7688be9276a4e7161c1658c))

# [1.8.0](https://github.com/pengx17/logseq-plugin-todo-master/compare/v1.7.1...v1.8.0) (2022-03-28)


### Features

* track page todos implicitly ([2e29da5](https://github.com/pengx17/logseq-plugin-todo-master/commit/2e29da5312ae457c1a67b9f803876fb2906df086))

## [1.7.1](https://github.com/pengx17/logseq-plugin-todo-master/compare/v1.7.0...v1.7.1) (2022-02-24)


### Bug Fixes

* add bg color for todo/later ([3c908c3](https://github.com/pengx17/logseq-plugin-todo-master/commit/3c908c3ad6846a41ed985d4365d102656c771d84)), closes [#16](https://github.com/pengx17/logseq-plugin-todo-master/issues/16)

# [1.7.0](https://github.com/pengx17/logseq-plugin-todo-master/compare/v1.6.1...v1.7.0) (2022-02-23)


### Bug Fixes

* do not count current block ([627d9e5](https://github.com/pengx17/logseq-plugin-todo-master/commit/627d9e5d2c13bc331c73c3ecf0b8f13aa157a251))


### Features

* do not use uuid for block-ref ([809df1c](https://github.com/pengx17/logseq-plugin-todo-master/commit/809df1c6767bcf4a49c6cf90caa0352a7f9791e8)), closes [#9](https://github.com/pengx17/logseq-plugin-todo-master/issues/9)

## [1.6.1](https://github.com/pengx17/logseq-plugin-todo-master/compare/v1.6.0...v1.6.1) (2022-01-26)


### Reverts

* Revert "feat: always calculate block id based on renderer position" ([447132a](https://github.com/pengx17/logseq-plugin-todo-master/commit/447132a5dc21bad053ec8b4eae94f79e3df0f17c))
* Revert "fix: fallback to renderer block id for now" ([3727761](https://github.com/pengx17/logseq-plugin-todo-master/commit/3727761b9971127914eeac3802cf2c8404b2106c))

# [1.6.0](https://github.com/pengx17/logseq-plugin-todo-master/compare/v1.5.2...v1.6.0) (2022-01-26)


### Bug Fixes

* fallback to renderer block id for now ([1a526f0](https://github.com/pengx17/logseq-plugin-todo-master/commit/1a526f016b20caf8aae04af3c4b90cef5b07d87c))


### Features

* always calculate block id based on renderer position ([10e9b5b](https://github.com/pengx17/logseq-plugin-todo-master/commit/10e9b5b5c38af4dd369dd81e62f2744f39703a84))

## [1.5.1](https://github.com/pengx17/logseq-plugin-todo-master/compare/v1.5.0...v1.5.1) (2022-01-25)


### Bug Fixes

* fallback to renderer block id for now ([1a526f0](https://github.com/pengx17/logseq-plugin-todo-master/commit/1a526f016b20caf8aae04af3c4b90cef5b07d87c))

# [1.5.0](https://github.com/pengx17/logseq-plugin-todo-master/compare/v1.4.6...v1.5.0) (2022-01-25)


### Features

* always calculate block id based on renderer position ([10e9b5b](https://github.com/pengx17/logseq-plugin-todo-master/commit/10e9b5b5c38af4dd369dd81e62f2744f39703a84))

## [1.4.6](https://github.com/pengx17/logseq-plugin-todo-master/compare/v1.4.5...v1.4.6) (2021-12-12)


### Bug Fixes

* package logo ([72011eb](https://github.com/pengx17/logseq-plugin-todo-master/commit/72011ebf318ddd5447c4d911106fc5bacf104da6))

## [1.4.5](https://github.com/pengx17/logseq-plugin-todo-master/compare/v1.4.4...v1.4.5) (2021-12-12)


### Bug Fixes

* remove old unused code ([cc26bc2](https://github.com/pengx17/logseq-plugin-todo-master/commit/cc26bc2ac43ff40417f04cadadf60c1816738576))

## [1.4.4](https://github.com/pengx17/logseq-plugin-todo-master/compare/v1.4.3...v1.4.4) (2021-12-09)


### Bug Fixes

* compatibility issue with 0.5.2 ([5dc7787](https://github.com/pengx17/logseq-plugin-todo-master/commit/5dc7787588d77ab4e697417e70cb398373cd06b8))

## [1.4.3](https://github.com/pengx17/logseq-plugin-todo-master/compare/v1.4.2...v1.4.3) (2021-12-08)


### Bug Fixes

* hide progress bar if uuid is not found ([6fc759d](https://github.com/pengx17/logseq-plugin-todo-master/commit/6fc759dd4b3ef8a7324bd8b0a84d46746109dbc1))

## [1.4.2](https://github.com/pengx17/logseq-plugin-todo-master/compare/v1.4.1...v1.4.2) (2021-12-08)


### Bug Fixes

* remove decimals ([0148b2d](https://github.com/pengx17/logseq-plugin-todo-master/commit/0148b2d90d4dfddcd13fa339904c9e42619b621a))

## [1.4.1](https://github.com/pengx17/logseq-plugin-todo-master/compare/v1.4.0...v1.4.1) (2021-12-07)


### Bug Fixes

* base64 unicode issue ([80dd15a](https://github.com/pengx17/logseq-plugin-todo-master/commit/80dd15a11c27308acd512d3fa927d405504ccab6))

# [1.4.0](https://github.com/pengx17/logseq-plugin-todo-master/compare/v1.3.3...v1.4.0) (2021-12-07)


### Features

* allow the user to use {{renderer :todomaster}} without given the encoded ID ([aafa4a6](https://github.com/pengx17/logseq-plugin-todo-master/commit/aafa4a6384d072987656dd6adad1340023691e6e))

## [1.3.3](https://github.com/pengx17/logseq-plugin-todo-master/compare/v1.3.2...v1.3.3) (2021-12-01)


### Bug Fixes

* style fixes ([ee1da93](https://github.com/pengx17/logseq-plugin-todo-master/commit/ee1da93b344b1b2d6b772465aec8fc8a6d08cb6f))

## [1.3.2](https://github.com/pengx17/logseq-plugin-todo-master/compare/v1.3.1...v1.3.2) (2021-11-30)


### Bug Fixes

* progress bar blinking issue ([4f0ac46](https://github.com/pengx17/logseq-plugin-todo-master/commit/4f0ac46590ccb40685b54f158df31de09fbb8782))

## [1.3.1](https://github.com/pengx17/logseq-plugin-todo-master/compare/v1.3.0...v1.3.1) (2021-11-29)


### Bug Fixes

* update issue for page mode ([3cd34e7](https://github.com/pengx17/logseq-plugin-todo-master/commit/3cd34e780a799f1f1a4721baa6c744da324c27d1))

# [1.3.0](https://github.com/pengx17/logseq-plugin-todo-master/compare/v1.2.1...v1.3.0) (2021-11-29)


### Features

* add page mode ([26b8e9a](https://github.com/pengx17/logseq-plugin-todo-master/commit/26b8e9a9eb5f3c92ce09529d0de15f420a026bd8))

## [1.2.1](https://github.com/pengx17/logseq-plugin-todo-master/compare/v1.2.0...v1.2.1) (2021-11-29)


### Bug Fixes

* word wrap ([aaf3a65](https://github.com/pengx17/logseq-plugin-todo-master/commit/aaf3a6594864fb86ff00a2b4da23ee684545d3c9))

# [1.2.0](https://github.com/pengx17/logseq-plugin-todo-master/compare/v1.1.2...v1.2.0) (2021-11-29)


### Features

* use onMacroRendererSlotted instead ([662a857](https://github.com/pengx17/logseq-plugin-todo-master/commit/662a857c30eaa92532573dde20f2a6163764b4c7))

## [1.1.2](https://github.com/pengx17/logseq-plugin-todo-master/compare/v1.1.1...v1.1.2) (2021-09-04)


### Bug Fixes

* revert libs downgrade ([ff0385f](https://github.com/pengx17/logseq-plugin-todo-master/commit/ff0385fefd794394e27c1dc374b915e1c89d22d5))

## [1.1.1](https://github.com/pengx17/logseq-plugin-todo-master/compare/v1.1.0...v1.1.1) (2021-09-04)


### Bug Fixes

* downgrade @logseq/libs ([dbfc860](https://github.com/pengx17/logseq-plugin-todo-master/commit/dbfc860c38a190969dc082ca138efa46c9e1b8f5))

# [1.1.0](https://github.com/pengx17/logseq-plugin-todo-master/compare/v1.0.1...v1.1.0) (2021-09-04)


### Bug Fixes

* debug log ([3f35ac0](https://github.com/pengx17/logseq-plugin-todo-master/commit/3f35ac0a779790896685e7d478a70c3be15a5424))


### Features

* show TODO counts when hovering ([bac3451](https://github.com/pengx17/logseq-plugin-todo-master/commit/bac3451cf1e593ef14b9c5f5cda090a1a13a86d8))

## [1.0.1](https://github.com/pengx17/logseq-plugin-todo-master/compare/v1.0.0...v1.0.1) (2021-09-04)


### Bug Fixes

* optimize logic ([a22af64](https://github.com/pengx17/logseq-plugin-todo-master/commit/a22af645af1c4e01ad2593987811a0dbbbc07423))

# 1.0.0 (2021-09-03)


### Bug Fixes

* draft version ([462b033](https://github.com/pengx17/logseq-plugin-todo-master/commit/462b033b8b3f317e19aee2dce459e3127c3af6ec))

# 1.0.0 (2021-09-03)

### Bug Fixes

- build ([fd35d6c](https://github.com/pengx17/logseq-plugin-todo-master/commit/fd35d6c098e030920da26a65c734940a27b604df))
- deps ([7ad5f35](https://github.com/pengx17/logseq-plugin-todo-master/commit/7ad5f351a645029823c3ab4cc04db2476948943a))
- useAppVisible hook ([0f3ad46](https://github.com/pengx17/logseq-plugin-todo-master/commit/0f3ad46e2fe8f9326e796fb50f8f32d5c66d9bf8))

### Features

- enable HMR ([7ff7100](https://github.com/pengx17/logseq-plugin-todo-master/commit/7ff7100552180c6d14f3df37a449b704da29270d))
