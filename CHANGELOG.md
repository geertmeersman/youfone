# Changelog

## [v1.1.2](https://github.com/geertmeersman/youfone/tree/v1.1.2) (2026-12-08)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v1.1.1...v1.1.2)

**Closed issues:**

- Integration fails with "error importing platform config\_flow" [\#292](https://github.com/geertmeersman/youfone/issues/292)

**Merged pull requests:**

- fix: replace deprecated UNDEFINED with Undefined from homeassistant.helpers.typing [\#294](https://github.com/geertmeersman/youfone/pull/294) ([geertmeersman](https://github.com/geertmeersman))

## [v1.1.1](https://github.com/geertmeersman/youfone/tree/v1.1.1) (2026-11-24)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v1.1.0...v1.1.1)

**Merged pull requests:**

- fix: config\_flow import, reauth flow, auth error handling and debug log redaction [\#293](https://github.com/geertmeersman/youfone/pull/293) ([geertmeersman](https://github.com/geertmeersman))

## [v1.1.0](https://github.com/geertmeersman/youfone/tree/v1.1.0) (2026-11-22)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v1.0.1...v1.1.0)

**Closed issues:**

- Update naar 1.01 geeft foutmelding in Home Assistant [\#284](https://github.com/geertmeersman/youfone/issues/284)
- HACS becomes Marketplace without managed support for Python [\#283](https://github.com/geertmeersman/youfone/issues/283)

**Merged pull requests:**

- fix: blocking event loop in start\_session and sim\_roaming unavailable from stale cache [\#291](https://github.com/geertmeersman/youfone/pull/291) ([geertmeersman](https://github.com/geertmeersman))
- feat\(roaming\): inline client, add SIM\_ROAMING support [\#290](https://github.com/geertmeersman/youfone/pull/290) ([geertmeersman](https://github.com/geertmeersman))
- ci: combine PR workflows into single pr.yml [\#289](https://github.com/geertmeersman/youfone/pull/289) ([geertmeersman](https://github.com/geertmeersman))
- chore: remove redundant DISCORD\_WEBHOOK from step-level env [\#288](https://github.com/geertmeersman/youfone/pull/288) ([geertmeersman](https://github.com/geertmeersman))
- fix: use env var for Discord webhook conditional [\#287](https://github.com/geertmeersman/youfone/pull/287) ([geertmeersman](https://github.com/geertmeersman))
- chore: remove Discord references from README [\#286](https://github.com/geertmeersman/youfone/pull/286) ([geertmeersman](https://github.com/geertmeersman))
- chore: skip Discord notification if webhook secret is not set [\#285](https://github.com/geertmeersman/youfone/pull/285) ([geertmeersman](https://github.com/geertmeersman))
- fix: add maintainer badges and full changelog link to release template [\#282](https://github.com/geertmeersman/youfone/pull/282) ([geertmeersman](https://github.com/geertmeersman))
- fix: get version from draft release instead of semver-action [\#281](https://github.com/geertmeersman/youfone/pull/281) ([geertmeersman](https://github.com/geertmeersman))

## [v1.0.1](https://github.com/geertmeersman/youfone/tree/v1.0.1) (2026-10-23)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v1.0.0...v1.0.1)

**Closed issues:**

- Does the date usage reset to 0 on the 1st at midnight? [\#264](https://github.com/geertmeersman/youfone/issues/264)

**Merged pull requests:**

- fix: let release-drafter determine version via semver-increment, remove semver-action [\#280](https://github.com/geertmeersman/youfone/pull/280) ([geertmeersman](https://github.com/geertmeersman))
- fix: add Release prefix to release name template [\#279](https://github.com/geertmeersman/youfone/pull/279) ([geertmeersman](https://github.com/geertmeersman))
- fix: migrate release-drafter to new format, remove deprecated version-resolver [\#278](https://github.com/geertmeersman/youfone/pull/278) ([geertmeersman](https://github.com/geertmeersman))
- fix: add semver-increment patch to Maintenance and Documentation categories [\#277](https://github.com/geertmeersman/youfone/pull/277) ([geertmeersman](https://github.com/geertmeersman))
- chore: only trigger release drafter on custom\_components changes [\#275](https://github.com/geertmeersman/youfone/pull/275) ([geertmeersman](https://github.com/geertmeersman))
- chore: update release drafter template, remove beta release and dev-current workflows [\#274](https://github.com/geertmeersman/youfone/pull/274) ([geertmeersman](https://github.com/geertmeersman))
- feat: add workflow to auto-label PRs without custom\_components changes as skip-changelog [\#273](https://github.com/geertmeersman/youfone/pull/273) ([geertmeersman](https://github.com/geertmeersman))
- docs: add downloads \(latest release\) badge to README [\#272](https://github.com/geertmeersman/youfone/pull/272) ([geertmeersman](https://github.com/geertmeersman))
- chore: add local brand assets [\#271](https://github.com/geertmeersman/youfone/pull/271) ([geertmeersman](https://github.com/geertmeersman))
- chore: add semver fallback for missing tags in release workflows [\#270](https://github.com/geertmeersman/youfone/pull/270) ([geertmeersman](https://github.com/geertmeersman))
- fix: remove httpx requirement from manifest.json [\#269](https://github.com/geertmeersman/youfone/pull/269) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump EndBug/add-and-commit from 10 to 11 [\#268](https://github.com/geertmeersman/youfone/pull/268) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump actions/stale from 10 to 11 [\#267](https://github.com/geertmeersman/youfone/pull/267) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore: update funding, issue templates, and workflows; remove depreca… [\#266](https://github.com/geertmeersman/youfone/pull/266) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump actions/checkout from 6 to 7 [\#265](https://github.com/geertmeersman/youfone/pull/265) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump actions/dependency-review-action from 4 to 5 [\#263](https://github.com/geertmeersman/youfone/pull/263) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump actions/github-script from 8 to 9 [\#262](https://github.com/geertmeersman/youfone/pull/262) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump hugo19941994/delete-draft-releases from 2.0.0 to 3.0.0 [\#261](https://github.com/geertmeersman/youfone/pull/261) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump EndBug/add-and-commit from 9 to 10 [\#260](https://github.com/geertmeersman/youfone/pull/260) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump release-drafter/release-drafter from 6 to 7 [\#259](https://github.com/geertmeersman/youfone/pull/259) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump actions/upload-artifact from 6 to 7 [\#258](https://github.com/geertmeersman/youfone/pull/258) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump actions/upload-artifact from 5 to 6 [\#257](https://github.com/geertmeersman/youfone/pull/257) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump actions/checkout from 5 to 6 [\#256](https://github.com/geertmeersman/youfone/pull/256) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump actions/upload-artifact from 4 to 5 [\#255](https://github.com/geertmeersman/youfone/pull/255) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore: archived ruff-actions replaced [\#254](https://github.com/geertmeersman/youfone/pull/254) ([geertmeersman](https://github.com/geertmeersman))
- chore\(release\): improved release workflow [\#253](https://github.com/geertmeersman/youfone/pull/253) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.14.0 to 0.14.1 [\#252](https://github.com/geertmeersman/youfone/pull/252) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump colorlog from 6.9.0 to 6.10.1 [\#251](https://github.com/geertmeersman/youfone/pull/251) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.13.3 to 0.14.0 [\#249](https://github.com/geertmeersman/youfone/pull/249) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump github/codeql-action from 3 to 4 [\#248](https://github.com/geertmeersman/youfone/pull/248) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.13.2 to 0.13.3 [\#247](https://github.com/geertmeersman/youfone/pull/247) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.13.1 to 0.13.2 [\#246](https://github.com/geertmeersman/youfone/pull/246) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.13.0 to 0.13.1 [\#245](https://github.com/geertmeersman/youfone/pull/245) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.12.12 to 0.13.0 [\#244](https://github.com/geertmeersman/youfone/pull/244) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.12.11 to 0.12.12 [\#243](https://github.com/geertmeersman/youfone/pull/243) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump actions/github-script from 7 to 8 [\#242](https://github.com/geertmeersman/youfone/pull/242) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump actions/stale from 9 to 10 [\#241](https://github.com/geertmeersman/youfone/pull/241) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump actions/setup-python from 5 to 6 [\#240](https://github.com/geertmeersman/youfone/pull/240) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.12.10 to 0.12.11 [\#239](https://github.com/geertmeersman/youfone/pull/239) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.12.9 to 0.12.10 [\#238](https://github.com/geertmeersman/youfone/pull/238) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.12.8 to 0.12.9 [\#237](https://github.com/geertmeersman/youfone/pull/237) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump actions/checkout from 4 to 5 [\#236](https://github.com/geertmeersman/youfone/pull/236) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.12.7 to 0.12.8 [\#235](https://github.com/geertmeersman/youfone/pull/235) ([dependabot[bot]](https://github.com/apps/dependabot))

## [v1.0.0](https://github.com/geertmeersman/youfone/tree/v1.0.0) (2025-08-06)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.13.0...v1.0.0)

**Merged pull requests:**

- chore: Pass config\_entry explicitly to DataUpdateCoordinator to avoid C… [\#234](https://github.com/geertmeersman/youfone/pull/234) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): update pip requirement from \<25.2,\>=8.0.3 to \>=8.0.3,\<25.3 [\#233](https://github.com/geertmeersman/youfone/pull/233) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.12.5 to 0.12.7 [\#232](https://github.com/geertmeersman/youfone/pull/232) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.12.4 to 0.12.5 [\#231](https://github.com/geertmeersman/youfone/pull/231) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump hugo19941994/delete-draft-releases from 1.0.1 to 2.0.0 [\#230](https://github.com/geertmeersman/youfone/pull/230) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.12.3 to 0.12.4 [\#229](https://github.com/geertmeersman/youfone/pull/229) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.12.2 to 0.12.3 [\#228](https://github.com/geertmeersman/youfone/pull/228) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.12.1 to 0.12.2 [\#227](https://github.com/geertmeersman/youfone/pull/227) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.12.0 to 0.12.1 [\#226](https://github.com/geertmeersman/youfone/pull/226) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.11.13 to 0.12.0 [\#225](https://github.com/geertmeersman/youfone/pull/225) ([dependabot[bot]](https://github.com/apps/dependabot))
- fix: reduce to 1 commit when releasing [\#224](https://github.com/geertmeersman/youfone/pull/224) ([geertmeersman](https://github.com/geertmeersman))
- fix: sync dev-current workflow trigger [\#223](https://github.com/geertmeersman/youfone/pull/223) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.11.12 to 0.11.13 [\#222](https://github.com/geertmeersman/youfone/pull/222) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.11.2 to 0.11.12 [\#221](https://github.com/geertmeersman/youfone/pull/221) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): update pip requirement from \<25.1,\>=8.0.3 to \>=8.0.3,\<25.2 [\#215](https://github.com/geertmeersman/youfone/pull/215) ([dependabot[bot]](https://github.com/apps/dependabot))

## [v0.13.0](https://github.com/geertmeersman/youfone/tree/v0.13.0) (2025-03-24)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.12.6...v0.13.0)

**Closed issues:**

- cannot be processed as a number [\#195](https://github.com/geertmeersman/youfone/issues/195)
- Youfone integration interferes with other integrations [\#174](https://github.com/geertmeersman/youfone/issues/174)

**Merged pull requests:**

- fix: New options flow properties [\#211](https://github.com/geertmeersman/youfone/pull/211) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.9.9 to 0.11.2 [\#210](https://github.com/geertmeersman/youfone/pull/210) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.9.7 to 0.9.9 [\#207](https://github.com/geertmeersman/youfone/pull/207) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.8.6 to 0.9.7 [\#206](https://github.com/geertmeersman/youfone/pull/206) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): update pip requirement from \<24.4,\>=8.0.3 to \>=8.0.3,\<25.1 [\#202](https://github.com/geertmeersman/youfone/pull/202) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore: github sync dev-current workflow [\#198](https://github.com/geertmeersman/youfone/pull/198) ([geertmeersman](https://github.com/geertmeersman))
- chore: spellcheck [\#197](https://github.com/geertmeersman/youfone/pull/197) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.8.4 to 0.8.6 [\#196](https://github.com/geertmeersman/youfone/pull/196) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore: pre-commit [\#194](https://github.com/geertmeersman/youfone/pull/194) ([geertmeersman](https://github.com/geertmeersman))
- fix: pretty-format-json [\#193](https://github.com/geertmeersman/youfone/pull/193) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.8.3 to 0.8.4 [\#192](https://github.com/geertmeersman/youfone/pull/192) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.8.2 to 0.8.3 [\#191](https://github.com/geertmeersman/youfone/pull/191) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.8.0 to 0.8.2 [\#190](https://github.com/geertmeersman/youfone/pull/190) ([dependabot[bot]](https://github.com/apps/dependabot))
- fix: github workflow delete pre-releases on release [\#188](https://github.com/geertmeersman/youfone/pull/188) ([geertmeersman](https://github.com/geertmeersman))
- fix: beta release zip file [\#187](https://github.com/geertmeersman/youfone/pull/187) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.7.4 to 0.8.0 [\#186](https://github.com/geertmeersman/youfone/pull/186) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.7.3 to 0.7.4 [\#185](https://github.com/geertmeersman/youfone/pull/185) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.7.2 to 0.7.3 [\#184](https://github.com/geertmeersman/youfone/pull/184) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore: zip\_release for hacs [\#183](https://github.com/geertmeersman/youfone/pull/183) ([geertmeersman](https://github.com/geertmeersman))
- docs: release template [\#182](https://github.com/geertmeersman/youfone/pull/182) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.7.1 to 0.7.2 [\#181](https://github.com/geertmeersman/youfone/pull/181) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump colorlog from 6.8.2 to 6.9.0 [\#180](https://github.com/geertmeersman/youfone/pull/180) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): update pip requirement from \<24.3,\>=8.0.3 to \>=8.0.3,\<24.4 [\#179](https://github.com/geertmeersman/youfone/pull/179) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.7.0 to 0.7.1 [\#178](https://github.com/geertmeersman/youfone/pull/178) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.6.9 to 0.7.0 [\#177](https://github.com/geertmeersman/youfone/pull/177) ([dependabot[bot]](https://github.com/apps/dependabot))

## [v0.12.6](https://github.com/geertmeersman/youfone/tree/v0.12.6) (2024-10-15)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.12.5...v0.12.6)

**Merged pull requests:**

- fix: Enhanced sensor logic for improved availability and value checks related to SIM cards and usage statistics [\#176](https://github.com/geertmeersman/youfone/pull/176) ([geertmeersman](https://github.com/geertmeersman))

## [v0.12.5](https://github.com/geertmeersman/youfone/tree/v0.12.5) (2024-10-15)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.12.5-beta.5...v0.12.5)

**Merged pull requests:**

- fix: DATA\_ASYNC\_CLIENT\_YOUFONE httpx issue fix [\#175](https://github.com/geertmeersman/youfone/pull/175) ([geertmeersman](https://github.com/geertmeersman))

## [v0.12.5-beta.5](https://github.com/geertmeersman/youfone/tree/v0.12.5-beta.5) (2024-10-15)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.12.5-beta.2...v0.12.5-beta.5)

## [v0.12.5-beta.2](https://github.com/geertmeersman/youfone/tree/v0.12.5-beta.2) (2024-10-14)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.12.4...v0.12.5-beta.2)

## [v0.12.4](https://github.com/geertmeersman/youfone/tree/v0.12.4) (2024-10-08)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.12.3...v0.12.4)

**Merged pull requests:**

- fix: async for blocking file system operations [\#173](https://github.com/geertmeersman/youfone/pull/173) ([geertmeersman](https://github.com/geertmeersman))

## [v0.12.3](https://github.com/geertmeersman/youfone/tree/v0.12.3) (2024-10-07)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.12.3-beta.6...v0.12.3)

**Closed issues:**

- Youfone integration not working anymore [\#170](https://github.com/geertmeersman/youfone/issues/170)

**Merged pull requests:**

- fix: context.load\_verify\_locations httpx client [\#172](https://github.com/geertmeersman/youfone/pull/172) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.6.8 to 0.6.9 [\#171](https://github.com/geertmeersman/youfone/pull/171) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.6.7 to 0.6.8 [\#169](https://github.com/geertmeersman/youfone/pull/169) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.6.5 to 0.6.7 [\#168](https://github.com/geertmeersman/youfone/pull/168) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.6.4 to 0.6.5 [\#167](https://github.com/geertmeersman/youfone/pull/167) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.6.2 to 0.6.4 [\#166](https://github.com/geertmeersman/youfone/pull/166) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.5.1 to 0.6.2 [\#164](https://github.com/geertmeersman/youfone/pull/164) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): update pip requirement from \<24.2,\>=8.0.3 to \>=8.0.3,\<24.3 [\#159](https://github.com/geertmeersman/youfone/pull/159) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.5.0 to 0.5.1 [\#156](https://github.com/geertmeersman/youfone/pull/156) ([dependabot[bot]](https://github.com/apps/dependabot))

## [v0.12.3-beta.6](https://github.com/geertmeersman/youfone/tree/v0.12.3-beta.6) (2024-10-07)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.12.2...v0.12.3-beta.6)

**Closed issues:**

- Percentage of data usage looks incorrect [\#152](https://github.com/geertmeersman/youfone/issues/152)

## [v0.12.2](https://github.com/geertmeersman/youfone/tree/v0.12.2) (2024-07-02)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.12.1...v0.12.2)

**Merged pull requests:**

- fix: voice/data sensor value = calculated value [\#155](https://github.com/geertmeersman/youfone/pull/155) ([geertmeersman](https://github.com/geertmeersman))

## [v0.12.1](https://github.com/geertmeersman/youfone/tree/v0.12.1) (2024-07-02)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.12.0...v0.12.1)

**Merged pull requests:**

- fix: voice/data position, bump aioyoufone [\#154](https://github.com/geertmeersman/youfone/pull/154) ([geertmeersman](https://github.com/geertmeersman))

## [v0.12.0](https://github.com/geertmeersman/youfone/tree/v0.12.0) (2024-07-02)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.11.0...v0.12.0)

**Merged pull requests:**

- feat: bump aioyoufone, calculated percentage attribute and alert impr… [\#153](https://github.com/geertmeersman/youfone/pull/153) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.4.10 to 0.5.0 [\#151](https://github.com/geertmeersman/youfone/pull/151) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.4.9 to 0.4.10 [\#150](https://github.com/geertmeersman/youfone/pull/150) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): update pip requirement from \<24.1,\>=8.0.3 to \>=8.0.3,\<24.2 [\#149](https://github.com/geertmeersman/youfone/pull/149) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.4.8 to 0.4.9 [\#148](https://github.com/geertmeersman/youfone/pull/148) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.4.7 to 0.4.8 [\#147](https://github.com/geertmeersman/youfone/pull/147) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.4.5 to 0.4.7 [\#146](https://github.com/geertmeersman/youfone/pull/146) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.4.4 to 0.4.5 [\#145](https://github.com/geertmeersman/youfone/pull/145) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.4.3 to 0.4.4 [\#144](https://github.com/geertmeersman/youfone/pull/144) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.4.2 to 0.4.3 [\#143](https://github.com/geertmeersman/youfone/pull/143) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.4.1 to 0.4.2 [\#142](https://github.com/geertmeersman/youfone/pull/142) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.3.7 to 0.4.1 [\#141](https://github.com/geertmeersman/youfone/pull/141) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore: ignore type for vscode [\#140](https://github.com/geertmeersman/youfone/pull/140) ([geertmeersman](https://github.com/geertmeersman))

## [v0.11.0](https://github.com/geertmeersman/youfone/tree/v0.11.0) (2024-04-18)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.10.7...v0.11.0)

**Merged pull requests:**

- feat!: removed youfone BE, new Yoin integration available [\#139](https://github.com/geertmeersman/youfone/pull/139) ([geertmeersman](https://github.com/geertmeersman))

## [v0.10.7](https://github.com/geertmeersman/youfone/tree/v0.10.7) (2024-04-17)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.10.6...v0.10.7)

**Merged pull requests:**

- fix: youfone =\> yoin for BE [\#138](https://github.com/geertmeersman/youfone/pull/138) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.3.4 to 0.3.7 [\#137](https://github.com/geertmeersman/youfone/pull/137) ([dependabot[bot]](https://github.com/apps/dependabot))

## [v0.10.6](https://github.com/geertmeersman/youfone/tree/v0.10.6) (2024-03-25)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.10.5...v0.10.6)

**Merged pull requests:**

- fix: re-enable binary alarm sensors for BE [\#135](https://github.com/geertmeersman/youfone/pull/135) ([geertmeersman](https://github.com/geertmeersman))

## [v0.10.5](https://github.com/geertmeersman/youfone/tree/v0.10.5) (2024-03-25)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.10.4...v0.10.5)

**Merged pull requests:**

- fix: re-enable binary alarm sensors for BE [\#134](https://github.com/geertmeersman/youfone/pull/134) ([geertmeersman](https://github.com/geertmeersman))

## [v0.10.4](https://github.com/geertmeersman/youfone/tree/v0.10.4) (2024-03-25)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.10.3...v0.10.4)

**Merged pull requests:**

- fix: re-enable binary alarm sensors for BE [\#133](https://github.com/geertmeersman/youfone/pull/133) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.3.3 to 0.3.4 [\#132](https://github.com/geertmeersman/youfone/pull/132) ([dependabot[bot]](https://github.com/apps/dependabot))

## [v0.10.3](https://github.com/geertmeersman/youfone/tree/v0.10.3) (2024-03-23)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.10.2...v0.10.3)

**Merged pull requests:**

- fix: config flow [\#131](https://github.com/geertmeersman/youfone/pull/131) ([geertmeersman](https://github.com/geertmeersman))
- refactor: improve github workflows [\#130](https://github.com/geertmeersman/youfone/pull/130) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.3.2 to 0.3.3 [\#129](https://github.com/geertmeersman/youfone/pull/129) ([dependabot[bot]](https://github.com/apps/dependabot))
- docs: bug\_report markdown [\#128](https://github.com/geertmeersman/youfone/pull/128) ([geertmeersman](https://github.com/geertmeersman))
- refactor: markdown & config flow [\#127](https://github.com/geertmeersman/youfone/pull/127) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.3.0 to 0.3.2 [\#126](https://github.com/geertmeersman/youfone/pull/126) ([dependabot[bot]](https://github.com/apps/dependabot))

## [v0.10.2](https://github.com/geertmeersman/youfone/tree/v0.10.2) (2024-03-08)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.10.1...v0.10.2)

**Merged pull requests:**

- fix: aioyoufone client version [\#125](https://github.com/geertmeersman/youfone/pull/125) ([geertmeersman](https://github.com/geertmeersman))
- fix: NL remove async\_add\_executor\_job in config\_flow [\#124](https://github.com/geertmeersman/youfone/pull/124) ([geertmeersman](https://github.com/geertmeersman))

## [v0.10.1](https://github.com/geertmeersman/youfone/tree/v0.10.1) (2024-03-08)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.10.0...v0.10.1)

**Merged pull requests:**

- fix: device\_class monetary for price [\#123](https://github.com/geertmeersman/youfone/pull/123) ([geertmeersman](https://github.com/geertmeersman))

## [v0.10.0](https://github.com/geertmeersman/youfone/tree/v0.10.0) (2024-03-08)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.9.1...v0.10.0)

**Merged pull requests:**

- feat: subscription price sensor + bump aioyoufone [\#122](https://github.com/geertmeersman/youfone/pull/122) ([geertmeersman](https://github.com/geertmeersman))

## [v0.9.1](https://github.com/geertmeersman/youfone/tree/v0.9.1) (2024-03-07)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.9.0...v0.9.1)

**Merged pull requests:**

- fix: unit of measurement % [\#121](https://github.com/geertmeersman/youfone/pull/121) ([geertmeersman](https://github.com/geertmeersman))

## [v0.9.0](https://github.com/geertmeersman/youfone/tree/v0.9.0) (2024-03-07)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.8.0...v0.9.0)

**Closed issues:**

- My.Youfone.nl blocked [\#115](https://github.com/geertmeersman/youfone/issues/115)

**Merged pull requests:**

- feat: remaining\_days sensor NL [\#120](https://github.com/geertmeersman/youfone/pull/120) ([geertmeersman](https://github.com/geertmeersman))

## [v0.8.0](https://github.com/geertmeersman/youfone/tree/v0.8.0) (2024-03-06)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.7.0...v0.8.0)

**Merged pull requests:**

- feat: new Youfone API for NL [\#119](https://github.com/geertmeersman/youfone/pull/119) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.2.2 to 0.3.0 [\#118](https://github.com/geertmeersman/youfone/pull/118) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.2.1 to 0.2.2 [\#117](https://github.com/geertmeersman/youfone/pull/117) ([dependabot[bot]](https://github.com/apps/dependabot))

## [v0.7.0](https://github.com/geertmeersman/youfone/tree/v0.7.0) (2024-02-14)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.6.0...v0.7.0)

**Closed issues:**

- argument after \*\* must be a mapping, not YoufoneItem [\#106](https://github.com/geertmeersman/youfone/issues/106)

**Merged pull requests:**

- feat: improved update interval [\#116](https://github.com/geertmeersman/youfone/pull/116) ([geertmeersman](https://github.com/geertmeersman))
- refactor: lint [\#114](https://github.com/geertmeersman/youfone/pull/114) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.2.0 to 0.2.1 [\#113](https://github.com/geertmeersman/youfone/pull/113) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.1.14 to 0.2.0 [\#112](https://github.com/geertmeersman/youfone/pull/112) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): update pip requirement from \<23.4,\>=8.0.3 to \>=8.0.3,\<24.1 [\#111](https://github.com/geertmeersman/youfone/pull/111) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump release-drafter/release-drafter from 5 to 6 [\#110](https://github.com/geertmeersman/youfone/pull/110) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump colorlog from 6.8.0 to 6.8.2 [\#109](https://github.com/geertmeersman/youfone/pull/109) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.1.13 to 0.1.14 [\#108](https://github.com/geertmeersman/youfone/pull/108) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump actions/dependency-review-action from 3 to 4 [\#107](https://github.com/geertmeersman/youfone/pull/107) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.1.11 to 0.1.13 [\#105](https://github.com/geertmeersman/youfone/pull/105) ([dependabot[bot]](https://github.com/apps/dependabot))

## [v0.6.0](https://github.com/geertmeersman/youfone/tree/v0.6.0) (2024-01-09)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.5.5...v0.6.0)

**Merged pull requests:**

- fix: Youfoneitem casting fix [\#104](https://github.com/geertmeersman/youfone/pull/104) ([geertmeersman](https://github.com/geertmeersman))
- feat: store implemented and data+voice alarm binary sensors [\#103](https://github.com/geertmeersman/youfone/pull/103) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.1.9 to 0.1.11 [\#102](https://github.com/geertmeersman/youfone/pull/102) ([dependabot[bot]](https://github.com/apps/dependabot))

## [v0.5.5](https://github.com/geertmeersman/youfone/tree/v0.5.5) (2024-01-02)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.5.4...v0.5.5)

**Closed issues:**

- Not working. Ip temp blocked. [\#86](https://github.com/geertmeersman/youfone/issues/86)

**Merged pull requests:**

- fix: round to 1 decimal for percentages [\#101](https://github.com/geertmeersman/youfone/pull/101) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.1.8 to 0.1.9 [\#100](https://github.com/geertmeersman/youfone/pull/100) ([dependabot[bot]](https://github.com/apps/dependabot))
- fix: jsonpath removed [\#99](https://github.com/geertmeersman/youfone/pull/99) ([geertmeersman](https://github.com/geertmeersman))
- fix: remove requirements [\#98](https://github.com/geertmeersman/youfone/pull/98) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.1.7 to 0.1.8 [\#97](https://github.com/geertmeersman/youfone/pull/97) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump actions/upload-artifact from 3 to 4 [\#96](https://github.com/geertmeersman/youfone/pull/96) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump github/codeql-action from 2 to 3 [\#95](https://github.com/geertmeersman/youfone/pull/95) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.1.6 to 0.1.7 [\#94](https://github.com/geertmeersman/youfone/pull/94) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump actions/setup-python from 4.7.1 to 5.0.0 [\#93](https://github.com/geertmeersman/youfone/pull/93) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump actions/stale from 8 to 9 [\#92](https://github.com/geertmeersman/youfone/pull/92) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump heinrichreimer/github-changelog-generator-action from 2.3 to 2.4 [\#91](https://github.com/geertmeersman/youfone/pull/91) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump colorlog from 6.7.0 to 6.8.0 [\#90](https://github.com/geertmeersman/youfone/pull/90) ([dependabot[bot]](https://github.com/apps/dependabot))

## [v0.5.4](https://github.com/geertmeersman/youfone/tree/v0.5.4) (2023-11-28)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.5.3...v0.5.4)

**Closed issues:**

- \[Errno 111\] Connection refused [\#87](https://github.com/geertmeersman/youfone/issues/87)

**Merged pull requests:**

- fix: slow down http calls, mask sensitive fields and remove youcoin calls \(temporarily\) references \#86 [\#89](https://github.com/geertmeersman/youfone/pull/89) ([geertmeersman](https://github.com/geertmeersman))

## [v0.5.3](https://github.com/geertmeersman/youfone/tree/v0.5.3) (2023-11-28)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.5.2...v0.5.3)

**Merged pull requests:**

- fix: filter out password when debugging [\#88](https://github.com/geertmeersman/youfone/pull/88) ([geertmeersman](https://github.com/geertmeersman))

## [v0.5.2](https://github.com/geertmeersman/youfone/tree/v0.5.2) (2023-11-25)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.5.1...v0.5.2)

**Closed issues:**

- Sensor doesn't update automatically [\#73](https://github.com/geertmeersman/youfone/issues/73)

**Merged pull requests:**

- fix: move release zip & config flow fix [\#85](https://github.com/geertmeersman/youfone/pull/85) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.1.5 to 0.1.6 [\#84](https://github.com/geertmeersman/youfone/pull/84) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump actions/github-script from 6 to 7 [\#83](https://github.com/geertmeersman/youfone/pull/83) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump actions/upload-artifact from 2 to 3 [\#82](https://github.com/geertmeersman/youfone/pull/82) ([dependabot[bot]](https://github.com/apps/dependabot))
- fix: Release workflow - remove path from zip [\#81](https://github.com/geertmeersman/youfone/pull/81) ([geertmeersman](https://github.com/geertmeersman))
- fix: Release workflow - add zip artifact [\#80](https://github.com/geertmeersman/youfone/pull/80) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.1.4 to 0.1.5 [\#79](https://github.com/geertmeersman/youfone/pull/79) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.1.3 to 0.1.4 [\#78](https://github.com/geertmeersman/youfone/pull/78) ([dependabot[bot]](https://github.com/apps/dependabot))
- fix: Bump Python and HA [\#77](https://github.com/geertmeersman/youfone/pull/77) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.1.1 to 0.1.3 [\#76](https://github.com/geertmeersman/youfone/pull/76) ([dependabot[bot]](https://github.com/apps/dependabot))

## [v0.5.1](https://github.com/geertmeersman/youfone/tree/v0.5.1) (2023-10-24)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.5.0...v0.5.1)

**Merged pull requests:**

- fix: price int fix, references \#73 [\#75](https://github.com/geertmeersman/youfone/pull/75) ([geertmeersman](https://github.com/geertmeersman))

## [v0.5.0](https://github.com/geertmeersman/youfone/tree/v0.5.0) (2023-10-24)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.4.4...v0.5.0)

**Merged pull requests:**

- fix: random sleep moved to login, price numeric value fix [\#74](https://github.com/geertmeersman/youfone/pull/74) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.0.292 to 0.1.1 [\#72](https://github.com/geertmeersman/youfone/pull/72) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): update pip requirement from \<23.3,\>=8.0.3 to \>=8.0.3,\<23.4 [\#71](https://github.com/geertmeersman/youfone/pull/71) ([dependabot[bot]](https://github.com/apps/dependabot))

## [v0.4.4](https://github.com/geertmeersman/youfone/tree/v0.4.4) (2023-10-14)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.4.3...v0.4.4)

**Closed issues:**

- Youfone integration cannot start - exception expection value [\#57](https://github.com/geertmeersman/youfone/issues/57)
- Ip blocked. To many polls [\#55](https://github.com/geertmeersman/youfone/issues/55)

**Merged pull requests:**

- fix: sleep added between requests, trying to avoid IP blacklisting [\#70](https://github.com/geertmeersman/youfone/pull/70) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.0.291 to 0.0.292 [\#69](https://github.com/geertmeersman/youfone/pull/69) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump actions/setup-python from 4.7.0 to 4.7.1 [\#68](https://github.com/geertmeersman/youfone/pull/68) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.0.290 to 0.0.291 [\#67](https://github.com/geertmeersman/youfone/pull/67) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.0.287 to 0.0.290 [\#66](https://github.com/geertmeersman/youfone/pull/66) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump actions/checkout from 3 to 4 [\#65](https://github.com/geertmeersman/youfone/pull/65) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.0.286 to 0.0.287 [\#64](https://github.com/geertmeersman/youfone/pull/64) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.0.285 to 0.0.286 [\#63](https://github.com/geertmeersman/youfone/pull/63) ([dependabot[bot]](https://github.com/apps/dependabot))

## [v0.4.3](https://github.com/geertmeersman/youfone/tree/v0.4.3) (2023-08-24)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.4.2...v0.4.3)

**Merged pull requests:**

- fix: increased update interval to 1 hour & format to f-string conversion [\#62](https://github.com/geertmeersman/youfone/pull/62) ([geertmeersman](https://github.com/geertmeersman))
- fix: 418 issue, fixes \#57 [\#61](https://github.com/geertmeersman/youfone/pull/61) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.0.278 to 0.0.285 [\#60](https://github.com/geertmeersman/youfone/pull/60) ([dependabot[bot]](https://github.com/apps/dependabot))

## [v0.4.2](https://github.com/geertmeersman/youfone/tree/v0.4.2) (2023-07-17)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.4.2-beta.2...v0.4.2)

**Merged pull requests:**

- fix: skip if msisdn is None [\#54](https://github.com/geertmeersman/youfone/pull/54) ([geertmeersman](https://github.com/geertmeersman))

## [v0.4.2-beta.2](https://github.com/geertmeersman/youfone/tree/v0.4.2-beta.2) (2023-07-17)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.4.1...v0.4.2-beta.2)

## [v0.4.1](https://github.com/geertmeersman/youfone/tree/v0.4.1) (2023-07-17)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.4.0...v0.4.1)

**Closed issues:**

- Cannot setup integration [\#48](https://github.com/geertmeersman/youfone/issues/48)

**Merged pull requests:**

- fix: Youcoins NL url [\#53](https://github.com/geertmeersman/youfone/pull/53) ([geertmeersman](https://github.com/geertmeersman))

## [v0.4.0](https://github.com/geertmeersman/youfone/tree/v0.4.0) (2023-07-17)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.3.9-beta.15...v0.4.0)

**Merged pull requests:**

- build\(deps\): bump actions/setup-python from 4.6.1 to 4.7.0 [\#52](https://github.com/geertmeersman/youfone/pull/52) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.0.277 to 0.0.278 [\#51](https://github.com/geertmeersman/youfone/pull/51) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): update pip requirement from \<23.2,\>=8.0.3 to \>=8.0.3,\<23.3 [\#50](https://github.com/geertmeersman/youfone/pull/50) ([dependabot[bot]](https://github.com/apps/dependabot))
- fix: upgraded to http2, references \#48 [\#49](https://github.com/geertmeersman/youfone/pull/49) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.0.275 to 0.0.277 [\#47](https://github.com/geertmeersman/youfone/pull/47) ([dependabot[bot]](https://github.com/apps/dependabot))

## [v0.3.9-beta.15](https://github.com/geertmeersman/youfone/tree/v0.3.9-beta.15) (2023-07-15)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.3.9-beta.12...v0.3.9-beta.15)

## [v0.3.9-beta.12](https://github.com/geertmeersman/youfone/tree/v0.3.9-beta.12) (2023-07-15)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.3.9-beta.9...v0.3.9-beta.12)

## [v0.3.9-beta.9](https://github.com/geertmeersman/youfone/tree/v0.3.9-beta.9) (2023-07-15)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.3.9-beta.1...v0.3.9-beta.9)

## [v0.3.9-beta.1](https://github.com/geertmeersman/youfone/tree/v0.3.9-beta.1) (2023-07-15)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.3.8...v0.3.9-beta.1)

## [v0.3.8](https://github.com/geertmeersman/youfone/tree/v0.3.8) (2023-07-07)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.3.7...v0.3.8)

**Merged pull requests:**

- fix: ignore youcoins when the partner service is unavailable [\#46](https://github.com/geertmeersman/youfone/pull/46) ([geertmeersman](https://github.com/geertmeersman))

## [v0.3.7](https://github.com/geertmeersman/youfone/tree/v0.3.7) (2023-07-03)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.3.6...v0.3.7)

**Merged pull requests:**

- Feature: Create pt.json [\#45](https://github.com/geertmeersman/youfone/pull/45) ([ViPeR5000](https://github.com/ViPeR5000))
- docs: troubleshooting [\#44](https://github.com/geertmeersman/youfone/pull/44) ([geertmeersman](https://github.com/geertmeersman))
- docs: repo finally added to HACS [\#43](https://github.com/geertmeersman/youfone/pull/43) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.0.272 to 0.0.275 [\#42](https://github.com/geertmeersman/youfone/pull/42) ([dependabot[bot]](https://github.com/apps/dependabot))

## [v0.3.6](https://github.com/geertmeersman/youfone/tree/v0.3.6) (2023-06-15)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.3.5...v0.3.6)

**Merged pull requests:**

- refactor: workflows [\#41](https://github.com/geertmeersman/youfone/pull/41) ([geertmeersman](https://github.com/geertmeersman))
- refactor: workflows [\#40](https://github.com/geertmeersman/youfone/pull/40) ([geertmeersman](https://github.com/geertmeersman))
- fix: Add username change in config flow options [\#39](https://github.com/geertmeersman/youfone/pull/39) ([geertmeersman](https://github.com/geertmeersman))
- Create FUNDING.yml [\#38](https://github.com/geertmeersman/youfone/pull/38) ([geertmeersman](https://github.com/geertmeersman))
- Bump ruff from 0.0.270 to 0.0.272 [\#37](https://github.com/geertmeersman/youfone/pull/37) ([dependabot[bot]](https://github.com/apps/dependabot))

## [v0.3.5](https://github.com/geertmeersman/youfone/tree/v0.3.5) (2023-06-07)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.4.4-beta.15...v0.3.5)

## [v0.4.4-beta.15](https://github.com/geertmeersman/youfone/tree/v0.4.4-beta.15) (2023-06-07)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.4.4.beta.12...v0.4.4-beta.15)

**Merged pull requests:**

- fix: beta version fetcher [\#36](https://github.com/geertmeersman/youfone/pull/36) ([geertmeersman](https://github.com/geertmeersman))

## [v0.4.4.beta.12](https://github.com/geertmeersman/youfone/tree/v0.4.4.beta.12) (2023-06-07)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.3.4...v0.4.4.beta.12)

**Merged pull requests:**

- feat: Beta release drafter [\#35](https://github.com/geertmeersman/youfone/pull/35) ([geertmeersman](https://github.com/geertmeersman))
- fix: improve the genius youfone amount notation [\#34](https://github.com/geertmeersman/youfone/pull/34) ([geertmeersman](https://github.com/geertmeersman))
- docs: debugging docs in Readme [\#33](https://github.com/geertmeersman/youfone/pull/33) ([geertmeersman](https://github.com/geertmeersman))

## [v0.3.4](https://github.com/geertmeersman/youfone/tree/v0.3.4) (2023-06-06)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.3.3...v0.3.4)

**Merged pull requests:**

- fix: improve logging [\#32](https://github.com/geertmeersman/youfone/pull/32) ([geertmeersman](https://github.com/geertmeersman))

## [v0.3.3](https://github.com/geertmeersman/youfone/tree/v0.3.3) (2023-06-01)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.3.1...v0.3.3)

**Merged pull requests:**

- fix: Don't trust the Youfone percentage, calculate it! [\#31](https://github.com/geertmeersman/youfone/pull/31) ([geertmeersman](https://github.com/geertmeersman))

## [v0.3.1](https://github.com/geertmeersman/youfone/tree/v0.3.1) (2023-05-30)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.3.0...v0.3.1)

**Merged pull requests:**

- refactor: suggested\_display\_precision=0 [\#30](https://github.com/geertmeersman/youfone/pull/30) ([geertmeersman](https://github.com/geertmeersman))

## [v0.3.0](https://github.com/geertmeersman/youfone/tree/v0.3.0) (2023-05-30)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.2.3...v0.3.0)

**Documentation:**

- Update README.md [\#21](https://github.com/geertmeersman/youfone/pull/21) ([geertmeersman](https://github.com/geertmeersman))

**Merged pull requests:**

- Round % values & refactoring [\#29](https://github.com/geertmeersman/youfone/pull/29) ([geertmeersman](https://github.com/geertmeersman))
- Bump ruff from 0.0.265 to 0.0.270 [\#28](https://github.com/geertmeersman/youfone/pull/28) ([dependabot[bot]](https://github.com/apps/dependabot))
- Bump actions/setup-python from 4.6.0 to 4.6.1 [\#27](https://github.com/geertmeersman/youfone/pull/27) ([dependabot[bot]](https://github.com/apps/dependabot))
- Bump danielchabr/pr-labels-checker from 3.1 to 3.3 [\#25](https://github.com/geertmeersman/youfone/pull/25) ([dependabot[bot]](https://github.com/apps/dependabot))
- The missing point :-\) [\#24](https://github.com/geertmeersman/youfone/pull/24) ([geertmeersman](https://github.com/geertmeersman))

## [v0.2.3](https://github.com/geertmeersman/youfone/tree/v0.2.3) (2023-05-10)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.2.2...v0.2.3)

**Documentation:**

- Config flow: French language added & Youcoins sensors & Readme [\#20](https://github.com/geertmeersman/youfone/pull/20) ([geertmeersman](https://github.com/geertmeersman))

## [v0.2.2](https://github.com/geertmeersman/youfone/tree/v0.2.2) (2023-05-10)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.2.1...v0.2.2)

**Merged pull requests:**

- Config flow improvement for language option [\#19](https://github.com/geertmeersman/youfone/pull/19) ([geertmeersman](https://github.com/geertmeersman))

## [v0.2.1](https://github.com/geertmeersman/youfone/tree/v0.2.1) (2023-05-10)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.2.0...v0.2.1)

**Closed issues:**

- Youcoins are displayed as euro [\#17](https://github.com/geertmeersman/youfone/issues/17)

**Merged pull requests:**

- Fix Youcoin sensor type, fixes \#17 [\#18](https://github.com/geertmeersman/youfone/pull/18) ([geertmeersman](https://github.com/geertmeersman))
- Bump ruff from 0.0.263 to 0.0.265 [\#16](https://github.com/geertmeersman/youfone/pull/16) ([dependabot[bot]](https://github.com/apps/dependabot))
- Bump ruff from 0.0.262 to 0.0.263 [\#15](https://github.com/geertmeersman/youfone/pull/15) ([dependabot[bot]](https://github.com/apps/dependabot))
- Manually launch version & release workflow [\#14](https://github.com/geertmeersman/youfone/pull/14) ([geertmeersman](https://github.com/geertmeersman))

## [v0.2.0](https://github.com/geertmeersman/youfone/tree/v0.2.0) (2023-04-24)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.1.14...v0.2.0)

**Merged pull requests:**

- Bump actions/setup-python from 4.5.0 to 4.6.0 [\#13](https://github.com/geertmeersman/youfone/pull/13) ([dependabot[bot]](https://github.com/apps/dependabot))

## [v0.1.14](https://github.com/geertmeersman/youfone/tree/v0.1.14) (2023-04-24)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.1.13...v0.1.14)

**Merged pull requests:**

- Bump ruff from 0.0.261 to 0.0.262 [\#12](https://github.com/geertmeersman/youfone/pull/12) ([dependabot[bot]](https://github.com/apps/dependabot))

## [v0.1.13](https://github.com/geertmeersman/youfone/tree/v0.1.13) (2023-04-21)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.1.12...v0.1.13)

**Documentation:**

- Update bug\_report.md [\#11](https://github.com/geertmeersman/youfone/pull/11) ([geertmeersman](https://github.com/geertmeersman))

## [v0.1.12](https://github.com/geertmeersman/youfone/tree/v0.1.12) (2023-04-21)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.1.11...v0.1.12)

**Documentation:**

- Update README.md [\#10](https://github.com/geertmeersman/youfone/pull/10) ([geertmeersman](https://github.com/geertmeersman))

## [v0.1.11](https://github.com/geertmeersman/youfone/tree/v0.1.11) (2023-04-17)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.1.10...v0.1.11)

**Merged pull requests:**

- Round usage percentages [\#9](https://github.com/geertmeersman/youfone/pull/9) ([geertmeersman](https://github.com/geertmeersman))

## [v0.1.10](https://github.com/geertmeersman/youfone/tree/v0.1.10) (2023-04-17)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.1.9...v0.1.10)

**Merged pull requests:**

- Update pip requirement from \<23.1,\>=8.0.3 to \>=8.0.3,\<23.2 [\#7](https://github.com/geertmeersman/youfone/pull/7) ([dependabot[bot]](https://github.com/apps/dependabot))

## [v0.1.9](https://github.com/geertmeersman/youfone/tree/v0.1.9) (2023-04-17)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.1.8...v0.1.9)

**Merged pull requests:**

- Round usage percentages [\#8](https://github.com/geertmeersman/youfone/pull/8) ([geertmeersman](https://github.com/geertmeersman))

## [v0.1.8](https://github.com/geertmeersman/youfone/tree/v0.1.8) (2023-04-12)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.1.7...v0.1.8)

**Merged pull requests:**

- Client header improvements [\#6](https://github.com/geertmeersman/youfone/pull/6) ([geertmeersman](https://github.com/geertmeersman))

## [v0.1.7](https://github.com/geertmeersman/youfone/tree/v0.1.7) (2023-04-10)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.1.6...v0.1.7)

**Documentation:**

- Update README.md [\#5](https://github.com/geertmeersman/youfone/pull/5) ([geertmeersman](https://github.com/geertmeersman))

## [v0.1.6](https://github.com/geertmeersman/youfone/tree/v0.1.6) (2023-04-10)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.1.5...v0.1.6)

**Documentation:**

- Update README.md [\#4](https://github.com/geertmeersman/youfone/pull/4) ([geertmeersman](https://github.com/geertmeersman))

## [v0.1.5](https://github.com/geertmeersman/youfone/tree/v0.1.5) (2023-04-10)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.1.4...v0.1.5)

**Documentation:**

- Screenshots of config flow & options [\#3](https://github.com/geertmeersman/youfone/pull/3) ([geertmeersman](https://github.com/geertmeersman))

## [v0.1.4](https://github.com/geertmeersman/youfone/tree/v0.1.4) (2023-04-10)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.1.3...v0.1.4)

**Documentation:**

- Screenshots [\#2](https://github.com/geertmeersman/youfone/pull/2) ([geertmeersman](https://github.com/geertmeersman))

## [v0.1.3](https://github.com/geertmeersman/youfone/tree/v0.1.3) (2023-04-10)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.1.2...v0.1.3)

**Documentation:**

- Sensor screenshots [\#1](https://github.com/geertmeersman/youfone/pull/1) ([geertmeersman](https://github.com/geertmeersman))

## [v0.1.2](https://github.com/geertmeersman/youfone/tree/v0.1.2) (2023-04-10)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.1.1...v0.1.2)

## [v0.1.1](https://github.com/geertmeersman/youfone/tree/v0.1.1) (2023-04-10)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/v0.1.0...v0.1.1)

## [v0.1.0](https://github.com/geertmeersman/youfone/tree/v0.1.0) (2023-04-10)

[Full Changelog](https://github.com/geertmeersman/youfone/compare/07f70cebbe0d16decc14a94b1a3ffa37c809de7a...v0.1.0)



\* *This Changelog was automatically generated by [github_changelog_generator](https://github.com/github-changelog-generator/github-changelog-generator)*
