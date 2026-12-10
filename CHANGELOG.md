# Changelog

Meaningful changes to ALXPRGS shared standards, guidance, templates, and workflows are recorded here. This repository currently distributes reviewed snapshots by full commit SHA; no versioned releases have been published.

## [Unreleased]

### Added

- Canonical EC2 deployment driver, MP/SSO profiles, synchronization/check helper and shared regression tests; combines immutable transport verification with structured deployment results while retaining project runner and server contracts. See [delivery guide](deploy/ec2/README.md). Implementation: [implementation eabda2f](https://github.com/alxprgstech/.github/commit/eabda2ffe34c72e0f961bf72bf1d1654f2f5c8e0).

- Added a required standard for built-in administrator help in projects with an admin interface, including the `Alt+Shift+Q` overlay, platform fallback, Server/Service groups, verified procedures, and content maintenance. ([admin guide standard](standards/operations/ADMIN_GUIDE_STANDARD.md), [implementation](https://github.com/alxprgstech/.github/commit/1c2ff6f8618ab74e3dd9ee2465fe6ca9799db788))
- Added a reusable controlled data-reset security standard for projects that need destructive administrative cleanup, including server-side authorization, staged confirmations, recoverable backups, SSO step-up, idempotency, and failure handling. ([standard](standards/security/CONTROLLED_DATA_RESET.md), [implementation](https://github.com/alxprgstech/.github/commit/1c2ff6f8618ab74e3dd9ee2465fe6ca9799db788))
- Added a general operator CLI standard for current and future projects, requiring a safe `self-update` command separate from application deployment. ([operator CLI standard](standards/operations/OPERATOR_CLI.md), [implementation](https://github.com/alxprgstech/.github/commit/1c2ff6f8618ab74e3dd9ee2465fe6ca9799db788))
- Shared repository structure and the canonical ALXPRGS design language. ([implementation](https://github.com/alxprgstech/.github/commit/f3c5f958e3145792863c70a509af8b2524b02de2))
- Default contribution and private vulnerability-reporting policies. ([implementation](https://github.com/alxprgstech/.github/commit/4c05e8b21d1b8423ce6c2a869a1ca6cad321d43e))
- Engineering requirements for architecture, isolated testing, independent coverage, safe startup, versioning, and release traceability. ([implementation](https://github.com/alxprgstech/.github/commit/b4a09c6ad3f466ce46a5b59e4d0ece65d58f27b9))
- Security requirements for SSO, secrets, data retention, recovery, external services, and test-only payments. ([implementation](https://github.com/alxprgstech/.github/commit/e415ae561f5d25f323f441f731d3971f5a70a7b1))
- Agent instruction templates with pinned standards and project-specific adoption guidance. ([implementation](https://github.com/alxprgstech/.github/commit/27c328a4db110a1733df51e6aa1d465a8eb0d0c0))
- A scoped project design specification template. ([implementation](https://github.com/alxprgstech/.github/commit/c95fca3847fbc509d914a16dabaa51dd4e07f687))
- Bug and feature issue forms and a pull request template. ([implementation](https://github.com/alxprgstech/.github/commit/e2927be1515d73bf1b39c616341ddae55489e81d))
- A design reviewer profile and configurable reusable Linux quality workflow, with a caller template pinned to its implementation. ([workflow and reviewer](https://github.com/alxprgstech/.github/commit/fc6471722414f46da8212c253e73c8e4c17da712), [caller pin](https://github.com/alxprgstech/.github/commit/27900d962c8c79b82a33772f4e9256ef0d327025))

### Changed

- Уточнён приоритет собственной локальной среды для проверок; ALX-3 Workspace — ограниченный резерв для чатовых агентов, тяжёлые проверки только по отдельному разрешению. [Инженерный стандарт](standards/engineering/ENGINEERING.md), [шаблон AGENTS](templates/AGENTS.md).

- Сокращён инженерный стандарт, добавлен указатель применимости, самостоятельная работа агента, адресная проверка и контроль бюджета GitHub Actions; обязательная релизная приёмка сохранена. [Стандарт](standards/engineering/ENGINEERING.md).

- Updated project instructions, design-spec template, and adoption guidance to apply the administrator guide standard whenever a project has an administrative interface. ([implementation](https://github.com/alxprgstech/.github/commit/1c2ff6f8618ab74e3dd9ee2465fe6ca9799db788))
- Updated the visual style guide with read-only SSO and MP observations, removing fixed SSO-derived color examples and clarifying that both are optional, distinct references. ([design standard](standards/design/ALXPRGS_DESIGN_LANGUAGE_v1.md), [implementation](https://github.com/alxprgstech/.github/commit/1c2ff6f8618ab74e3dd9ee2465fe6ca9799db788))
- Translated project templates into Russian and aligned design guidance with product-specific visual choices; localized issue forms, the pull request template, quality workflow labels, engineering/security standards, organization profile, and design reviewer profile. ([templates](templates/), [implementation](https://github.com/alxprgstech/.github/commit/1c2ff6f8618ab74e3dd9ee2465fe6ca9799db788))
- Refocused the design language on optional visual style guidance, removing prescriptive product, workflow, architecture, and quality-gate requirements so services such as SSO and MP can retain distinct interfaces. ([design standard](standards/design/ALXPRGS_DESIGN_LANGUAGE_v1.md), [implementation](https://github.com/alxprgstech/.github/commit/1c2ff6f8618ab74e3dd9ee2465fe6ca9799db788))
- Clarified changelog and versioning applicability for shared standards, documentation, and templates; introduced this repository's changelog without inventing a released version. ([implementation](https://github.com/alxprgstech/.github/commit/08ca6acb89a06efbfa76a30c719cba62b119c9fc))
- Clarified that the quality wrapper's default configuration does not guarantee the behavior of project-supplied commands or prohibit inherited secrets technically. ([implementation](https://github.com/alxprgstech/.github/commit/08ca6acb89a06efbfa76a30c719cba62b119c9fc))

### Fixed

- Corrected metadata text contrast on canonical theme backgrounds and clarified that Lighthouse Performance has a release gate of at least 95 with a target of 100. ([implementation](https://github.com/alxprgstech/.github/commit/08ca6acb89a06efbfa76a30c719cba62b119c9fc))
- Aligned contribution guidance with issue-form requirements, made local-design-first reading explicit in agent instructions, and closed the organization profile's code block. ([implementation](https://github.com/alxprgstech/.github/commit/08ca6acb89a06efbfa76a30c719cba62b119c9fc))

[Unreleased]: https://github.com/alxprgstech/.github/commits/main
