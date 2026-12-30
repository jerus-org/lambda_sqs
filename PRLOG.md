# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- deps: lock file maintenance(pr [#184])

## [0.3.8] - 2026-12-28

### Changed

- chore: replace yanked crate, toolkit 8.1.1
  (pr [#169])
- docs: add CLAUDE.md with agent rules
  (pr [#170])
- chore: add verify-signatures policy
  (pr [#171])
- chore-Update deny.toml(pr #175)
- chore-fail verify job on external contributors(pr [#178])
- ci-Remove actions secuirty check(pr #183)

### Fixed

- deps: update rust crate serde_json to v1.0.157 [security](pr [#174])
- deps: lock file maintenance(pr [#177])
- deps: update rust crate serde_json to 1.0.157(pr [#176])
- deps: update rust crate tokio to 1.55.0(pr [#182])
- deps: update dependency toolkit to v8.1.3(pr [#179])
- deps: update rust crate lambda_runtime to 1.5.1(pr [#180])
- deps: update rust crate serde to 1.0.230(pr [#181])

## [0.3.7] - 2026-10-25

### Fixed

- deps: lock file maintenance(pr [#162])
- deps: update rust crate tokio to v1.53.3 [security](pr [#163])
- deps: update rust crate serde_json to 1.0.154(pr [#165])
- deps: update dependency toolkit to v8.0.3(pr [#164])
- deps: update rust crate lambda_runtime to 1.5.0(pr [#166])
- deps: update rust crate tokio to 1.54.1(pr [#167])

## [0.3.6] - 2026-09-24

### Fixed

- deps: update dependency toolkit to v7.3.0(pr [#157])
- deps: lock file maintenance(pr [#156])
- deps: update dependency toolkit to v8(pr [#161])
- deps: lock file maintenance(pr [#158])
- deps: update rust crate lambda_runtime to 1.4.0(pr [#160])

## [0.3.5] - 2026-08-09

### Changed

- chore-remove redundant toolkit/label job(pr [#153])

### Fixed

- deps: update dependency toolkit to v6.6.2(pr [#150])
- deps: lock file maintenance(pr [#148])
- deps: update serde packages(pr [#149])
- deps: update rust crate lambda_runtime to 1.3.0(pr [#151])
- deps: update rust crate tokio to 1.53.1(pr [#152])
- deps: lock file maintenance(pr [#154])
- deps: update dependency toolkit to v7(pr [#155])

## [0.3.4] - 2026-07-01

### Changed

- ci-run sonarcloud security on main(pr [#144])

### Fixed

- deps: update dependency toolkit to v6.2.0(pr [#140])
- deps: update serde packages to 1.0.150(pr [#139])
- deps: update rust crate lambda_runtime to 1.2.1(pr [#141])
- deps: update dependency toolkit to v6.3.0(pr [#143])
- deps: update tokio packages to 1.52.3(pr [#142])
- deps: update dependency toolkit to v6.5.0(pr [#145])
- deps: update actions/checkout action to v7(pr [#146])
- deps: update fossa-contrib/fossa-action action to v4(pr [#147])

## [0.3.3] - 2026-03-27

### Changed

- chore-migrate CI to circleci-toolkit 6.0.0(pr [#137])

### Fixed

- deps: update rust crate lambda_runtime to 1.1.2(pr [#135])
- remove jq from tools verification(pr [#138])

## [0.3.2] - 2026-03-15

### Changed

- chore-pre-migration fixes(pr [#133])
- chore-workspace restructure and 3-file CI migration(pr [#134])

### Fixed

- deps: update rust crate lambda_runtime to 1.1.1(pr [#131])
- deps: update rust crate tokio to 1.50.0(pr [#132])

## [0.3.1] - 2026-02-28

### Added

- add security improvements to CI(pr [#129])

### Fixed

- deps: update dependency toolkit to v4.4.3(pr [#130])

### Security

- Dependencies: bump bytes from 1.9.0 to 1.11.1 in the cargo group across 1 directory(pr [#128])

## [0.3.0] - 2026-01-28

### Added

- BREAKING: migrate to circleci-toolkit v4.2.1(pr [#125])

### Fixed

- deps: update dependency toolkit to v3(pr [#124])
- deps: update rust crate lambda_runtime to 1.0.2(pr [#121])
- deps: update rust crate serde_json to 1.0.147(pr [#122])
- deps: update rust crate serde_json to 1.0.149(pr [#126])
- deps: update rust crate tokio to 1.49.0(pr [#127])

## [0.2.37] - 2025-11-28

### Fixed

- deps: update rust crate lambda_runtime to v1(pr [#120])
- deps: update dependency toolkit to v2.16.0(pr [#118])
- deps: update actions/checkout action to v6(pr [#119])

## [0.2.36] - 2025-10-28

### Fixed

- deps: update dependency toolkit to v2.13.5(pr [#115])
- deps: update rust crate serde to 1.0.228(pr [#116])
- deps: update rust crate tokio to 1.48.0(pr [#117])

## [0.2.35] - 2025-09-28

### Added

- add release-hook.sh script for automated changelog generation(pr [#112])

### Changed

- chore-rename CHANGELOG.md to PRLOG.md(pr [#110])
- chore-update release.toml to reference PRLOG.md instead of CHANGELOG.md(pr [#111])

### Fixed

- deps: update rust crate lambda_runtime to 0.14.4(pr [#113])
- deps: update serde packages(pr [#114])

### Security

- Dependencies: bump tracing-subscriber from 0.3.19 to 0.3.20 in the cargo group across 1 directory(pr [#109])

## [0.2.34] - 2025-08-28

### Fixed

- deps: update rust crate serde_json to 1.0.143(pr [#106])
- deps: update rust crate tokio to 1.47.1(pr [#107])
- deps: update actions/checkout action to v5(pr [#108])

## [0.2.33] - 2025-07-28

### Changed

- 💄 style(domain)-enhance readability with format string(pr [#100])
- 🔧 chore(config)-streamline renovate configuration(pr [#101])

### Fixed

- deps: update rust crate lambda_runtime to 0.14.3(pr [#102])
- deps: update rust crate serde_json to 1.0.141(pr [#103])
- deps: update dependency toolkit to v2.12.1(pr [#104])
- deps: update rust crate tokio to 1.46.1(pr [#105])

## [0.2.32] - 2025-06-28

### Security

- Dependencies: update rust crate tokio to 1.45.1(pr [#98])
- Dependencies: update rust crate lambda_runtime to 0.14.2(pr [#99])

## [0.2.31] - 2025-05-28

### Changed

- 🔧 chore(config)-update renovate schedule(pr [#96])

### Security

- Dependencies: update rust crate tokio to 1.45.0(pr [#97])

## [0.2.30] - 2025-05-03

### Security

- Dependencies: update dependency toolkit to v2.10.7(pr [#95])

## [0.2.29] - 2025-04-27

### Changed

- 👷 ci(circleci)-update toolkit orb version(pr [#93])
- 👷 ci(config)-add release-flag parameter to CircleCI config(pr [#94])

### Security

- Dependencies: update dependency toolkit to v2.8.1(pr [#92])

## [0.2.28] - 2025-04-12

### Security

- Dependencies: update rust crate tokio to v1.44.2 [security](pr [#89])
- Dependencies: update rust crate tokio to 1.44.2(pr [#91])

## [0.2.27] - 2025-03-22

### Security

- Dependencies: update dependency toolkit to v2.5.1(pr [#88])

## [0.2.26] - 2025-03-15

### Security

- Dependencies: update rust crate serde to 1.0.219(pr [#86])
- Dependencies: update rust crate tokio to 1.44.1(pr [#87])

## [0.2.25] - 2025-03-08

### Security

- Dependencies: update rust crate serde_json to 1.0.140(pr [#84])
- Dependencies: update dependency toolkit to v2.1.0(pr [#85])

## [0.2.24] - 2025-03-01

### Security

- Dependencies: update dependency toolkit to v2.0.13(pr [#83])

## [0.2.23] - 2025-02-22

### Security

- Dependencies: update serde packages(pr [#82])

## [0.2.22] - 2025-02-01

### Security

- Dependencies: update rust crate serde_json to 1.0.138(pr [#81])

## [0.2.21] - 2025-01-25

### Changed

- ci(circleci)-update configuration with new parameter(pr [#75])
- chore(config)-migrate renovate config(pr [#78])
- 👷 ci(circleci): update CI workflow with version management(pr [#79])
- 👷 ci(circleci): fix incorrect workflow indentation(pr [#80])

### Security

- Dependencies: update dependency toolkit to v2(pr [#74])
- Dependencies: update dependency toolkit to v2.0.4(pr [#76])
- Dependencies: update rust crate serde_json to 1.0.137(pr [#77])

## [0.2.20] - 2025-01-11

### Security

- Dependencies: update rust crate serde_json to 1.0.135(pr [#72])
- Dependencies: update rust crate tokio to 1.43.0(pr [#73])

## [0.2.19] - 2025-01-04

### Security

- Dependencies: update rust crate serde to 1.0.217(pr [#71])

## [0.2.18] - 2024-12-28

### Security

- Dependencies: update rust crate serde_json to 1.0.134(pr [#69])
- Dependencies: update dependency toolkit to v1.23.0(pr [#70])

## [0.2.17] - 2024-12-21

### Security

- Dependencies: update rust crate serde to 1.0.216(pr [#67])
- Dependencies: update dependency toolkit to v1.20.2(pr [#68])

## [0.2.16] - 2024-12-07

### Security

- Dependencies: update rust crate tokio to 1.42.0(pr [#66])

## [0.2.15] - 2024-11-23

### Security

- Dependencies: update rust crate serde_json to 1.0.133(pr [#65])

## [0.2.14] - 2024-11-16

### Security

- Dependencies: update rust crate serde to 1.0.215(pr [#64])

## [0.2.13] - 2024-11-09

### Changed

- ci(circleci)-update toolkit orb and add code coverage step to pipeline(pr [#63])

### Security

- Dependencies: update dependency toolkit to v1.16.1(pr [#60])
- Dependencies: update dependency toolkit to v1.18.0(pr [#62])
- Dependencies: update rust crate tokio to 1.41.1(pr [#61])

## [0.2.12] - 2024-11-02

### Security

- Dependencies: update dependency toolkit to v1.14.0(pr [#57])
- Dependencies: update rust crate serde to 1.0.214(pr [#58])
- Dependencies: update dependency toolkit to v1.15.0(pr [#59])

## [0.2.11] - 2024-10-26

### Security

- Dependencies: update rust crate serde_json to 1.0.131(pr [#52])
- Dependencies: update rust crate serde_json to 1.0.132(pr [#53])
- Dependencies: update rust crate serde to 1.0.211(pr [#54])
- Dependencies: update rust crate tokio to 1.41.0(pr [#55])
- Dependencies: update rust crate serde to 1.0.213(pr [#56])

## [0.2.10] - 2024-10-19

### Security

- Dependencies: update rust crate serde_json to 1.0.129(pr [#51])

## [0.2.9] - 2024-09-28

### Fixed

- update renovate config to enable jerus-org/circleci-toolkit and add sourceUrl(pr [#50])

## [0.2.8] - 2024-09-14

### Changed

- chore-update CircleCI config and renovate settings(pr [#47])

### Security

- Dependencies: update serde packages(pr [#48])
- Dependencies: update rust crate tokio to 1.40.0(pr [#49])

## [0.2.7] - 2024-08-03

### Changed

- ci-add bot-check context to workflows(pr [#46])

## [0.2.6] - 2024-07-27

### Changed

- ci-update jerus-org/circleci-toolkit orb version from 0.22.0 to 0.24.1(pr [#45])

### Security

- Dependencies: update rust crate lambda_runtime to 0.13.0(pr [#44])

## [0.2.5] - 2024-07-13

### Changed

- Migrate to circleci
- Enable missing doc check feature on nightly
- Minrust and typo
- chore-migrate to jerus-org(pr [#40])
- ci-upgrade jerus-org/circleci-toolkit from 0.20.0 to 0.21.0(pr [#41])
- ci-adopt all features of the toolkit and remove custom commands and jobs(pr [#42])
- ci-update jerus-org/circleci-toolkit version from 0.21.0 to 0.22.0(pr [#43])

### Security

- Dependencies: update rust crate lambda_runtime to 0.12.0(pr [#39])

## [0.2.4] - 2023-01-22

### Fixed

- Update rust crate lambda_runtime to 0.7.3

## [0.2.3] - 2022-05-14

### Changed

- Update dependencies

## [0.2.2] - 2022-05-14

### Added

- Return a vec of messages

### Changed

- Update dependencies

## [0.2.1] - 2022-01-24

### Changed

- FIX: error in repository string
- Update dependences

## [0.2.0] - 2021-09-22

### Added

- Collect batch of messages
- Convert batch of messages to vec of user provider struct

[#39]: https://github.com/jerusdp/lambda_sqs/pull/39
[#40]: https://github.com/jerus-org/lambda_sqs/pull/40
[#41]: https://github.com/jerus-org/lambda_sqs/pull/41
[#42]: https://github.com/jerus-org/lambda_sqs/pull/42
[#43]: https://github.com/jerus-org/lambda_sqs/pull/43
[#44]: https://github.com/jerus-org/lambda_sqs/pull/44
[#45]: https://github.com/jerus-org/lambda_sqs/pull/45
[#46]: https://github.com/jerus-org/lambda_sqs/pull/46
[#47]: https://github.com/jerus-org/lambda_sqs/pull/47
[#48]: https://github.com/jerus-org/lambda_sqs/pull/48
[#49]: https://github.com/jerus-org/lambda_sqs/pull/49
[#50]: https://github.com/jerus-org/lambda_sqs/pull/50
[#51]: https://github.com/jerus-org/lambda_sqs/pull/51
[#52]: https://github.com/jerus-org/lambda_sqs/pull/52
[#53]: https://github.com/jerus-org/lambda_sqs/pull/53
[#54]: https://github.com/jerus-org/lambda_sqs/pull/54
[#55]: https://github.com/jerus-org/lambda_sqs/pull/55
[#56]: https://github.com/jerus-org/lambda_sqs/pull/56
[#57]: https://github.com/jerus-org/lambda_sqs/pull/57
[#58]: https://github.com/jerus-org/lambda_sqs/pull/58
[#59]: https://github.com/jerus-org/lambda_sqs/pull/59
[#60]: https://github.com/jerus-org/lambda_sqs/pull/60
[#62]: https://github.com/jerus-org/lambda_sqs/pull/62
[#63]: https://github.com/jerus-org/lambda_sqs/pull/63
[#61]: https://github.com/jerus-org/lambda_sqs/pull/61
[#64]: https://github.com/jerus-org/lambda_sqs/pull/64
[#65]: https://github.com/jerus-org/lambda_sqs/pull/65
[#66]: https://github.com/jerus-org/lambda_sqs/pull/66
[#67]: https://github.com/jerus-org/lambda_sqs/pull/67
[#68]: https://github.com/jerus-org/lambda_sqs/pull/68
[#69]: https://github.com/jerus-org/lambda_sqs/pull/69
[#70]: https://github.com/jerus-org/lambda_sqs/pull/70
[#71]: https://github.com/jerus-org/lambda_sqs/pull/71
[#72]: https://github.com/jerus-org/lambda_sqs/pull/72
[#73]: https://github.com/jerus-org/lambda_sqs/pull/73
[#74]: https://github.com/jerus-org/lambda_sqs/pull/74
[#75]: https://github.com/jerus-org/lambda_sqs/pull/75
[#76]: https://github.com/jerus-org/lambda_sqs/pull/76
[#77]: https://github.com/jerus-org/lambda_sqs/pull/77
[#78]: https://github.com/jerus-org/lambda_sqs/pull/78
[#79]: https://github.com/jerus-org/lambda_sqs/pull/79
[#80]: https://github.com/jerus-org/lambda_sqs/pull/80
[#81]: https://github.com/jerus-org/lambda_sqs/pull/81
[#82]: https://github.com/jerus-org/lambda_sqs/pull/82
[#83]: https://github.com/jerus-org/lambda_sqs/pull/83
[#84]: https://github.com/jerus-org/lambda_sqs/pull/84
[#85]: https://github.com/jerus-org/lambda_sqs/pull/85
[#86]: https://github.com/jerus-org/lambda_sqs/pull/86
[#87]: https://github.com/jerus-org/lambda_sqs/pull/87
[#88]: https://github.com/jerus-org/lambda_sqs/pull/88
[#89]: https://github.com/jerus-org/lambda_sqs/pull/89
[#91]: https://github.com/jerus-org/lambda_sqs/pull/91
[#92]: https://github.com/jerus-org/lambda_sqs/pull/92
[#93]: https://github.com/jerus-org/lambda_sqs/pull/93
[#94]: https://github.com/jerus-org/lambda_sqs/pull/94
[#95]: https://github.com/jerus-org/lambda_sqs/pull/95
[#96]: https://github.com/jerus-org/lambda_sqs/pull/96
[#97]: https://github.com/jerus-org/lambda_sqs/pull/97
[#98]: https://github.com/jerus-org/lambda_sqs/pull/98
[#99]: https://github.com/jerus-org/lambda_sqs/pull/99
[#100]: https://github.com/jerus-org/lambda_sqs/pull/100
[#101]: https://github.com/jerus-org/lambda_sqs/pull/101
[#102]: https://github.com/jerus-org/lambda_sqs/pull/102
[#103]: https://github.com/jerus-org/lambda_sqs/pull/103
[#104]: https://github.com/jerus-org/lambda_sqs/pull/104
[#105]: https://github.com/jerus-org/lambda_sqs/pull/105
[#106]: https://github.com/jerus-org/lambda_sqs/pull/106
[#107]: https://github.com/jerus-org/lambda_sqs/pull/107
[#108]: https://github.com/jerus-org/lambda_sqs/pull/108
[#109]: https://github.com/jerus-org/lambda_sqs/pull/109
[#110]: https://github.com/jerus-org/lambda_sqs/pull/110
[#111]: https://github.com/jerus-org/lambda_sqs/pull/111
[#112]: https://github.com/jerus-org/lambda_sqs/pull/112
[#113]: https://github.com/jerus-org/lambda_sqs/pull/113
[#114]: https://github.com/jerus-org/lambda_sqs/pull/114
[#115]: https://github.com/jerus-org/lambda_sqs/pull/115
[#116]: https://github.com/jerus-org/lambda_sqs/pull/116
[#117]: https://github.com/jerus-org/lambda_sqs/pull/117
[#120]: https://github.com/jerus-org/lambda_sqs/pull/120
[#118]: https://github.com/jerus-org/lambda_sqs/pull/118
[#119]: https://github.com/jerus-org/lambda_sqs/pull/119
[#124]: https://github.com/jerus-org/lambda_sqs/pull/124
[#121]: https://github.com/jerus-org/lambda_sqs/pull/121
[#122]: https://github.com/jerus-org/lambda_sqs/pull/122
[#125]: https://github.com/jerus-org/lambda_sqs/pull/125
[#126]: https://github.com/jerus-org/lambda_sqs/pull/126
[#127]: https://github.com/jerus-org/lambda_sqs/pull/127
[#128]: https://github.com/jerus-org/lambda_sqs/pull/128
[#129]: https://github.com/jerus-org/lambda_sqs/pull/129
[#130]: https://github.com/jerus-org/lambda_sqs/pull/130
[#133]: https://github.com/jerus-org/lambda_sqs/pull/133
[#134]: https://github.com/jerus-org/lambda_sqs/pull/134
[#131]: https://github.com/jerus-org/lambda_sqs/pull/131
[#132]: https://github.com/jerus-org/lambda_sqs/pull/132
[#137]: https://github.com/jerus-org/lambda_sqs/pull/137
[#135]: https://github.com/jerus-org/lambda_sqs/pull/135
[#138]: https://github.com/jerus-org/lambda_sqs/pull/138
[#140]: https://github.com/jerus-org/lambda_sqs/pull/140
[#139]: https://github.com/jerus-org/lambda_sqs/pull/139
[#141]: https://github.com/jerus-org/lambda_sqs/pull/141
[#143]: https://github.com/jerus-org/lambda_sqs/pull/143
[#142]: https://github.com/jerus-org/lambda_sqs/pull/142
[#144]: https://github.com/jerus-org/lambda_sqs/pull/144
[#145]: https://github.com/jerus-org/lambda_sqs/pull/145
[#146]: https://github.com/jerus-org/lambda_sqs/pull/146
[#147]: https://github.com/jerus-org/lambda_sqs/pull/147
[#150]: https://github.com/jerus-org/lambda_sqs/pull/150
[#153]: https://github.com/jerus-org/lambda_sqs/pull/153
[#148]: https://github.com/jerus-org/lambda_sqs/pull/148
[#149]: https://github.com/jerus-org/lambda_sqs/pull/149
[#151]: https://github.com/jerus-org/lambda_sqs/pull/151
[#152]: https://github.com/jerus-org/lambda_sqs/pull/152
[#154]: https://github.com/jerus-org/lambda_sqs/pull/154
[#155]: https://github.com/jerus-org/lambda_sqs/pull/155
[#157]: https://github.com/jerus-org/lambda_sqs/pull/157
[#156]: https://github.com/jerus-org/lambda_sqs/pull/156
[#161]: https://github.com/jerus-org/lambda_sqs/pull/161
[#158]: https://github.com/jerus-org/lambda_sqs/pull/158
[#160]: https://github.com/jerus-org/lambda_sqs/pull/160
[#162]: https://github.com/jerus-org/lambda_sqs/pull/162
[#163]: https://github.com/jerus-org/lambda_sqs/pull/163
[#165]: https://github.com/jerus-org/lambda_sqs/pull/165
[#164]: https://github.com/jerus-org/lambda_sqs/pull/164
[#166]: https://github.com/jerus-org/lambda_sqs/pull/166
[#167]: https://github.com/jerus-org/lambda_sqs/pull/167
[#169]: https://github.com/jerus-org/lambda_sqs/pull/169
[#170]: https://github.com/jerus-org/lambda_sqs/pull/170
[#171]: https://github.com/jerus-org/lambda_sqs/pull/171
[#174]: https://github.com/jerus-org/lambda_sqs/pull/174
[#177]: https://github.com/jerus-org/lambda_sqs/pull/177
[#176]: https://github.com/jerus-org/lambda_sqs/pull/176
[#178]: https://github.com/jerus-org/lambda_sqs/pull/178
[#182]: https://github.com/jerus-org/lambda_sqs/pull/182
[#179]: https://github.com/jerus-org/lambda_sqs/pull/179
[#180]: https://github.com/jerus-org/lambda_sqs/pull/180
[#181]: https://github.com/jerus-org/lambda_sqs/pull/181
[#184]: https://github.com/jerus-org/lambda_sqs/pull/184
[Unreleased]: https://github.com/jerus-org/lambda_sqs/compare/v0.3.8...HEAD
[0.3.8]: https://github.com/jerus-org/lambda_sqs/compare/v0.3.7...v0.3.8
[0.3.7]: https://github.com/jerus-org/lambda_sqs/compare/v0.3.6...v0.3.7
[0.3.6]: https://github.com/jerus-org/lambda_sqs/compare/v0.3.5...v0.3.6
[0.3.5]: https://github.com/jerus-org/lambda_sqs/compare/v0.3.4...v0.3.5
[0.3.4]: https://github.com/jerus-org/lambda_sqs/compare/v0.3.3...v0.3.4
[0.3.3]: https://github.com/jerus-org/lambda_sqs/compare/v0.3.2...v0.3.3
[0.3.2]: https://github.com/jerus-org/lambda_sqs/compare/v0.3.1...v0.3.2
[0.3.1]: https://github.com/jerus-org/lambda_sqs/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/jerus-org/lambda_sqs/compare/v0.2.37...v0.3.0
[0.2.37]: https://github.com/jerus-org/lambda_sqs/compare/v0.2.36...v0.2.37
[0.2.36]: https://github.com/jerus-org/lambda_sqs/compare/v0.2.35...v0.2.36
[0.2.35]: https://github.com/jerus-org/lambda_sqs/compare/v0.2.34...v0.2.35
[0.2.34]: https://github.com/jerus-org/lambda_sqs/compare/v0.2.33...v0.2.34
[0.2.33]: https://github.com/jerus-org/lambda_sqs/compare/v0.2.32...v0.2.33
[0.2.32]: https://github.com/jerus-org/lambda_sqs/compare/v0.2.31...v0.2.32
[0.2.31]: https://github.com/jerus-org/lambda_sqs/compare/v0.2.30...v0.2.31
[0.2.30]: https://github.com/jerus-org/lambda_sqs/compare/v0.2.29...v0.2.30
[0.2.29]: https://github.com/jerus-org/lambda_sqs/compare/v0.2.28...v0.2.29
[0.2.28]: https://github.com/jerus-org/lambda_sqs/compare/v0.2.27...v0.2.28
[0.2.27]: https://github.com/jerus-org/lambda_sqs/compare/v0.2.26...v0.2.27
[0.2.26]: https://github.com/jerus-org/lambda_sqs/compare/v0.2.25...v0.2.26
[0.2.25]: https://github.com/jerus-org/lambda_sqs/compare/v0.2.24...v0.2.25
[0.2.24]: https://github.com/jerus-org/lambda_sqs/compare/v0.2.23...v0.2.24
[0.2.23]: https://github.com/jerus-org/lambda_sqs/compare/v0.2.22...v0.2.23
[0.2.22]: https://github.com/jerus-org/lambda_sqs/compare/v0.2.21...v0.2.22
[0.2.21]: https://github.com/jerus-org/lambda_sqs/compare/v0.2.20...v0.2.21
[0.2.20]: https://github.com/jerus-org/lambda_sqs/compare/v0.2.19...v0.2.20
[0.2.19]: https://github.com/jerus-org/lambda_sqs/compare/v0.2.18...v0.2.19
[0.2.18]: https://github.com/jerus-org/lambda_sqs/compare/v0.2.17...v0.2.18
[0.2.17]: https://github.com/jerus-org/lambda_sqs/compare/v0.2.16...v0.2.17
[0.2.16]: https://github.com/jerus-org/lambda_sqs/compare/v0.2.15...v0.2.16
[0.2.15]: https://github.com/jerus-org/lambda_sqs/compare/v0.2.14...v0.2.15
[0.2.14]: https://github.com/jerus-org/lambda_sqs/compare/v0.2.13...v0.2.14
[0.2.13]: https://github.com/jerus-org/lambda_sqs/compare/v0.2.12...v0.2.13
[0.2.12]: https://github.com/jerus-org/lambda_sqs/compare/v0.2.11...v0.2.12
[0.2.11]: https://github.com/jerus-org/lambda_sqs/compare/v0.2.10...v0.2.11
[0.2.10]: https://github.com/jerus-org/lambda_sqs/compare/v0.2.9...v0.2.10
[0.2.9]: https://github.com/jerus-org/lambda_sqs/compare/v0.2.8...v0.2.9
[0.2.8]: https://github.com/jerus-org/lambda_sqs/compare/v0.2.7...v0.2.8
[0.2.7]: https://github.com/jerus-org/lambda_sqs/compare/v0.2.6...v0.2.7
[0.2.6]: https://github.com/jerus-org/lambda_sqs/compare/v0.2.5...v0.2.6
[0.2.5]: https://github.com/jerus-org/lambda_sqs/compare/v0.2.4...v0.2.5
[0.2.4]: https://github.com/jerus-org/lambda_sqs/compare/v0.2.3...v0.2.4
[0.2.3]: https://github.com/jerus-org/lambda_sqs/compare/v0.2.2...v0.2.3
[0.2.2]: https://github.com/jerus-org/lambda_sqs/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/jerus-org/lambda_sqs/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/jerus-org/lambda_sqs/releases/tag/v0.2.0
