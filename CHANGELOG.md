# Changelog

## [0.1.2](https://github.com/rishitank/holocron/compare/v0.1.1...v0.1.2) (2026-12-24)


### 🐛 Bug Fixes

* **ci:** add actions:write permission to dispatch CI on release branch ([29fd9c5](https://github.com/rishitank/holocron/commit/29fd9c5473781216f998537c0b3adb10ae2faa4b))
* **ci:** set GH_REPO env so gh CLI works without checkout in release job ([bd36b29](https://github.com/rishitank/holocron/commit/bd36b2913cc6377d0d60e11d5d9d665149e70170))
* **ci:** use --admin bypass for release PRs ([f9c2d02](https://github.com/rishitank/holocron/commit/f9c2d021cc8d0c34a055b7a43aa3a0d7c5cb6f1a))
* **deps:** update dependency zod to v4 ([#86](https://github.com/rishitank/holocron/issues/86)) ([1130e06](https://github.com/rishitank/holocron/commit/1130e06c8d80e0760075a3cc687de2e65f9b9a7e))
* **release:** use auto-merge + CI dispatch instead of --admin bypass ([125402d](https://github.com/rishitank/holocron/commit/125402dff7ef70d340ce6e07ea3a5de2d846645b))


### 📚 Documentation

* correct install name, chunker description, and CI claim ([#58](https://github.com/rishitank/holocron/issues/58)) ([4f0386d](https://github.com/rishitank/holocron/commit/4f0386d6a2713c720ae7c1393015f0f3cff357b9))


### 🔧 CI/CD

* delete a PR's head branch after it merges, with an allowlist ([#95](https://github.com/rishitank/holocron/issues/95)) ([fee29ab](https://github.com/rishitank/holocron/commit/fee29abff02ca8915200efabb62e21349956b9df))
* **deps:** bump actions/checkout from 6 to 7 ([#46](https://github.com/rishitank/holocron/issues/46)) ([95784c0](https://github.com/rishitank/holocron/commit/95784c04abdbb0c0012f9fcbb804b82455fa7162))
* **deps:** bump actions/dependency-review-action from 4 to 5 ([#37](https://github.com/rishitank/holocron/issues/37)) ([a6eff2a](https://github.com/rishitank/holocron/commit/a6eff2aada13545358b689f77d0b95c542ff1f89))
* **deps:** bump actions/setup-node from 6 to 7 ([#54](https://github.com/rishitank/holocron/issues/54)) ([6301890](https://github.com/rishitank/holocron/commit/630189065cf21c70a96f0785b4bc7958a149ff1a))
* **deps:** Bump actions/upload-artifact from 6 to 7 ([#14](https://github.com/rishitank/holocron/issues/14)) ([e72981a](https://github.com/rishitank/holocron/commit/e72981a2647921c25c23cb73daf68b5bb24a0c1e))
* **deps:** Bump codecov/codecov-action from 5 to 6 ([#23](https://github.com/rishitank/holocron/issues/23)) ([17d197d](https://github.com/rishitank/holocron/commit/17d197d369477d1d8947efd1d99b5498479e4535))
* **deps:** bump codecov/codecov-action from 6 to 7 ([#43](https://github.com/rishitank/holocron/issues/43)) ([551cc7b](https://github.com/rishitank/holocron/commit/551cc7b05c89b0a9b8fc718b8df0a29b6aef7927))
* **deps:** bump googleapis/release-please-action from 4 to 5 ([#33](https://github.com/rishitank/holocron/issues/33)) ([75ec798](https://github.com/rishitank/holocron/commit/75ec798d92efa37c2ff5b653a817118291d66769))
* **deps:** Bump softprops/action-gh-release from 2 to 3 ([#28](https://github.com/rishitank/holocron/issues/28)) ([d29252d](https://github.com/rishitank/holocron/commit/d29252d0bc4b7a31163f46fd844e5bc7c149d5c5))
* remove auto-merge so nothing merges without review ([#124](https://github.com/rishitank/holocron/issues/124)) ([d90ec49](https://github.com/rishitank/holocron/commit/d90ec490ea44beda4e194f0a27b2a528af65ce3a))
* shared security scan, actionlint, house Renovate preset; upgrade simple-git 4 and vitest 4 ([#94](https://github.com/rishitank/holocron/issues/94)) ([f5a0814](https://github.com/rishitank/holocron/commit/f5a0814f8f9a0419a03e73b731ff71a3b24a76a9))

## [0.1.1](https://github.com/rishitank/holocron/compare/v0.1.0...v0.1.1) (2026-02-23)


### 🚀 Features

* benchmark suite + FTS5 file-path tokenization ([e224b46](https://github.com/rishitank/holocron/commit/e224b4695419ed989575ad18a555d756863ca9ab))
* Claude Code marketplace plugin — zero-install distribution via npx ([e5eb832](https://github.com/rishitank/holocron/commit/e5eb832fdf49ac85cb937d9e8d07bc4ecd73a908))
* complete MVP implementation with production hardening and benchmark suite ([4d03d7c](https://github.com/rishitank/holocron/commit/4d03d7cc97dfa9f32b6d2ad84d59176667846434))
* Engram-inspired memory architecture + FTS5 camelCase fix (schema v3) ([c70022f](https://github.com/rishitank/holocron/commit/c70022fb18453f88bda229e2d1a780ed11d1e8cb))
* rename darth-proxy → holocron ([7baf55e](https://github.com/rishitank/holocron/commit/7baf55e2aa49a959356fb34e6c6759cdfc026feb))


### 🐛 Bug Fixes

* exclude type-only and CLI entry-point files from coverage ([8771434](https://github.com/rishitank/holocron/commit/8771434d8c833561d152475ece16440926b90d95))
* extract PR number from release-please v4 JSON output ([9747fb4](https://github.com/rishitank/holocron/commit/9747fb40c84098b82714dc30602e2d6370746942))
* use gh pr merge --auto for release PR instead of direct merge ([f982927](https://github.com/rishitank/holocron/commit/f9829273f002e193a557fe01bb221142506b855b))
* zero lint errors — eslint strict-TypeScript compliance ([f8a4e21](https://github.com/rishitank/holocron/commit/f8a4e2107c3b19f0a84a109e29f73c46aa1b562f))


### ⚡ Performance

* replace OramaIndex+SqliteVectorStore with FTS5 hybrid store ([cfd5768](https://github.com/rishitank/holocron/commit/cfd576883a5373039e65fc7edfd3d046127afc24))


### 🔧 CI/CD

* add workflow_dispatch trigger to CI workflow ([17dc304](https://github.com/rishitank/holocron/commit/17dc304ab4c1a1f78a4419e13e9a9bc4f6214643))
* align with standard repo patterns (release-please, split CI jobs, branch ruleset) ([05e14fb](https://github.com/rishitank/holocron/commit/05e14fbae484790f0293c713c38d9ec36ade217f))
* automated releases via semantic-release + fix bin path in package.json ([4f15c15](https://github.com/rishitank/holocron/commit/4f15c150a019ee5a3bababc50e74582f9f804fb7))
* switch npm publishing to OIDC trusted publishing (no token required) ([a275372](https://github.com/rishitank/holocron/commit/a27537298e52cb8b04bd55572edeaf4d3be494e3))


### 📦 Build

* **deps-dev:** Bump @types/node from 22.19.11 to 25.3.0 ([#8](https://github.com/rishitank/holocron/issues/8)) ([f4b2f60](https://github.com/rishitank/holocron/commit/f4b2f60ea512627f045857d11ce4f3a59413ebfb))
* **deps:** Bump commander from 12.1.0 to 14.0.3 ([#5](https://github.com/rishitank/holocron/issues/5)) ([e912786](https://github.com/rishitank/holocron/commit/e9127863116c035e23b9ba8d2b5be6605bf818fb))
* **deps:** Bump simple-git from 3.31.1 to 3.32.2 ([#4](https://github.com/rishitank/holocron/issues/4)) ([04ef066](https://github.com/rishitank/holocron/commit/04ef0660d6b6088daada842f60061476b672fd54))

## 1.0.0 (2026-02-23)


### Features

* benchmark suite + FTS5 file-path tokenization ([e224b46](https://github.com/rishitank/holocron/commit/e224b4695419ed989575ad18a555d756863ca9ab))
* Claude Code marketplace plugin — zero-install distribution via npx ([e5eb832](https://github.com/rishitank/holocron/commit/e5eb832fdf49ac85cb937d9e8d07bc4ecd73a908))
* complete MVP implementation with production hardening and benchmark suite ([4d03d7c](https://github.com/rishitank/holocron/commit/4d03d7cc97dfa9f32b6d2ad84d59176667846434))
* Engram-inspired memory architecture + FTS5 camelCase fix (schema v3) ([c70022f](https://github.com/rishitank/holocron/commit/c70022fb18453f88bda229e2d1a780ed11d1e8cb))
* rename darth-proxy → holocron ([7baf55e](https://github.com/rishitank/holocron/commit/7baf55e2aa49a959356fb34e6c6759cdfc026feb))


### Performance Improvements

* replace OramaIndex+SqliteVectorStore with FTS5 hybrid store ([cfd5768](https://github.com/rishitank/holocron/commit/cfd576883a5373039e65fc7edfd3d046127afc24))
