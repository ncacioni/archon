## [4.4.2](https://github.com/ncacioni/archon/compare/v4.4.1...v4.4.2) (2026-06-02)

### Bug Fixes

* delegate scratchpad writes to Write tool instead of Bash ([1af7b83](https://github.com/ncacioni/archon/commit/1af7b83d782b9132ad9ba02908c9ee050df6aa07))

## [4.4.1](https://github.com/ncacioni/archon/compare/v4.4.0...v4.4.1) (2026-05-09)

### Bug Fixes

* correct stale module count and test suite count in docs ([2b77f63](https://github.com/ncacioni/archon/commit/2b77f6368b85b83ae3ce08a642080705fb997711))

## [4.4.0](https://github.com/ncacioni/archon/compare/v4.3.0...v4.4.0) (2026-05-09)

### Features

* apply Karpathy surgical-clarity principles to builder agents ([0f3a0c5](https://github.com/ncacioni/archon/commit/0f3a0c56fe886ce9f4b08615960bc802dcbb60b3))
* apply Karpathy surgical-clarity principles to builder agents ([3a51796](https://github.com/ncacioni/archon/commit/3a51796bdefc260fb44a4a9935eb55fe2210e2a5))

## [4.3.0](https://github.com/ncacioni/archon/compare/v4.2.0...v4.3.0) (2026-04-20)

### Features

* add trace.js post-execution observability with JSONL traces ([c32f4ca](https://github.com/ncacioni/archon/commit/c32f4cacfb55a434755e218647af564601b3c0a0))

## [4.2.0](https://github.com/ncacioni/archon/compare/v4.1.0...v4.2.0) (2026-04-20)

### Features

* add 5 runtime modules inspired by VANTAGE analysis ([7437495](https://github.com/ncacioni/archon/commit/7437495c6d176856a680ab058827a3363509581f))
* add v5 features — session continuity, hooks, swarm review, handoff schemas ([9ee8815](https://github.com/ncacioni/archon/commit/9ee88152d6d5061f868776cd95c099a66de04886))

### Bug Fixes

* improve pre-bash hook npm publish pattern to avoid false positives in heredocs ([c39faf2](https://github.com/ncacioni/archon/commit/c39faf27fa5430ac281f748b41606b675785b6ab))

## [4.1.0](https://github.com/ncacioni/archon/compare/v4.0.0...v4.1.0) (2026-03-29)

### Features

* add --local flag, archon upgrade command, and auto mode evaluation ([9672531](https://github.com/ncacioni/archon/commit/9672531541fa910241a66a7d55cc4db7e8328a00))

## [3.4.0](https://github.com/ncacioni/archon/compare/v3.3.0...v3.4.0) (2026-03-29)

### ⚠ BREAKING CHANGES

* commands now require config-loader.js resolve-all for agent
resolution. The agent-map.json contract replaces ad-hoc per-phase resolution.

Deterministic agent resolution:
- resolveAll() in config-loader.js resolves all pipeline agents in one call
- All 11 commands have Pre-phase: Agent Resolution writing agent-map.json
- Phases read from agent-map.json (single source of truth per pipeline run)

/audit command:
- New command: security → qa → architect → consolidated P0/P1/P2 report
- --framework flag audits Archon's own agents, skills, commands, toolkits
- Enables self-improving feedback loop

Mode transparency in /build:
- Phase 0 now reports mode, agents, and phases to user before proceeding
- For M+ tasks in solo mode, suggests team mode with expansion preview
- User can switch mode before pipeline continues

65 tests across 6 suites, 11 commands, 25 deny patterns.
Designed, built, and validated via full dogfooding pipeline.

Co-Authored-By: Claudryx

### Features

* v4 — deterministic agent resolution, /audit command, mode transparency ([2932909](https://github.com/ncacioni/archon/commit/293290988efa90f43540df8accc53e5c4558a064))

## [3.3.0](https://github.com/ncacioni/archon/compare/v3.2.0...v3.3.0) (2026-03-29)

### Features

* implement team mode with config-loader and Mode Resolution Protocol ([d14c8e7](https://github.com/ncacioni/archon/commit/d14c8e75939c6a7366f72644f7112f172c83d130))

## [3.2.0](https://github.com/ncacioni/archon/compare/v3.1.3...v3.2.0) (2026-03-29)

### Features

* self-audit improvements — fix 10 failing tests, revive toolkit system, harden security ([ef04a06](https://github.com/ncacioni/archon/commit/ef04a0621ffa15620212bb362b371c20226d6471))

## [3.1.3](https://github.com/ncacioni/archon/compare/v3.1.2...v3.1.3) (2026-03-29)

### Bug Fixes

* remove legacy toolkit indexes and clean up gitignore ([6324807](https://github.com/ncacioni/archon/commit/6324807dbf3807187293fb26baa0c1cc3370040c))

## [3.1.2](https://github.com/ncacioni/archon/compare/v3.1.1...v3.1.2) (2026-03-29)

### Bug Fixes

* bump Node.js to 22 in CI workflows ([a78b989](https://github.com/ncacioni/archon/commit/a78b9898319974d1a4aaf28efce875e11886d410))

## [3.1.1](https://github.com/ncacioni/archon/compare/v3.1.0...v3.1.1) (2026-03-27)

### Bug Fixes

* disable body/footer line length rules in commitlint ([79e154c](https://github.com/ncacioni/archon/commit/79e154c5c01970d89ed8d93301bb1482bbc60455))

## [3.1.0](https://github.com/ncacioni/archon/compare/v3.0.0...v3.1.0) (2026-03-27)

### Features

* add Dependabot and CodeQL security automation ([308d8cf](https://github.com/ncacioni/archon/commit/308d8cf365f0bf0520c036ec492a9a86c4923e2a))
* add semantic-release automation with conventional commits ([4d242b4](https://github.com/ncacioni/archon/commit/4d242b423a14218ea81cb1c76c83fc51815b743d))

### Bug Fixes

* disable subject-case rule and reset changelog for v3.0.0 baseline ([edc9ad7](https://github.com/ncacioni/archon/commit/edc9ad72def8e87e6ed0afaf0b3a826f2b266bc5))

# Changelog

All notable changes to this project will be documented in this file. This file is auto-generated by [semantic-release](https://github.com/semantic-release/semantic-release).
