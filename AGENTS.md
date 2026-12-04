<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->
<!-- FOR AI AGENTS - Human readability is a side effect, not a goal -->
<!-- Managed by agent: keep sections and order; edit content, not structure -->
<!-- Last updated: 2026-08-19 | Last verified: 2026-08-19 -->

# AGENTS.md
**Precedence:** the **closest `AGENTS.md`** to the files you're changing wins. Root holds global defaults only.

## Project

**`netresearch/nr-image-optimize`** — TYPO3 extension. Serves processed image variants (WebP/AVIF fallbacks, responsive `srcset`) by intercepting `/processed/*` URLs via PSR-15 middleware. Component map + data flow: `docs/ARCHITECTURE.md`.

- **PHP:** >=8.2
- **TYPO3 image library:** Intervention Image. `Classes/Service/ImageManagerFactory` auto-selects Imagick when available, falls back to GD.
- **Branch layout:**
  - `main` → TYPO3 13.4 LTS / 14.3 LTS (v2.x releases)
  - `TYPO3_12` → TYPO3 12.4 LTS (v1.x releases). Port relevant fixes here. Avoid LoggerAware dependencies — TYPO3_12 uses plain `error_log(sprintf(...))` to keep the dep surface narrow.
- **Changelog:** a feature or fix PR writes its entry as a fragment `changelog.d/<branch-slug>.<section>.md` ([format](changelog.d/README.md)) instead of editing `CHANGELOG.md`; `composer ci:test:changelog` checks the fragments, and CI runs it through `composer ci:test:php:cgl`.
- **Release process:** one release PR from `main` / `TYPO3_12` that on `main` first runs `composer changelog:collect` (moves the fragments into `## [Unreleased]`) and carries **both** the CHANGELOG/`Documentation/Changelog` entries **and** the version bumps (`ext_emconf.php`, `Documentation/guides.xml` `release=`, `composer.json` branch-alias on a minor/major) → merge → tag signed annotated on `main`'s post-merge HEAD (`git tag -s vX.Y.Z`) → push tag → the `release.yml` workflow creates the GitHub Release + TER upload + docs.typo3.org publish. The workflow **validates** the tag against `ext_emconf.php`, it does not bump anything — a tag pushed ahead of the bump fails the TER job after Packagist has already recorded the tag. **Never run `gh release create`** — it makes the release tag immutable and blocks re-publishing.

## Commands
<!-- AGENTS-GENERATED:START commands -->
| Task | Command | ~Time |
|------|---------|-------|
| Typecheck (PHPStan level 10) | `composer ci:test:php:phpstan` | ~15s |
| Lint (PHP syntax) | `composer ci:test:php:lint` | ~10s |
| Format (PHP-CS-Fixer, check) | `composer ci:test:php:cgl` | ~5s |
| Format (PHP-CS-Fixer, fix) | `composer ci:cgl` | ~5s |
| Rector (dry-run) | `composer ci:test:php:rector` | ~10s |
| Fractor (dry-run) | `composer ci:test:php:fractor` | ~5s |
| Unit tests | `composer ci:test:php:unit` | ~5s |
| Functional tests | `composer ci:test:php:functional` | ~30s |
| Acceptance tests | `composer ci:test:php:acceptance` | ~15s |
| Fuzz tests | `composer ci:test:php:fuzz` | ~10s |
| Mutation testing | `composer ci:test:php:mutation` | ~2m |
| Full CI bundle (lint+phpstan+rector+fractor+unit+acceptance+cgl) | `composer ci:test` | ~1m |

All scripts also work via `make` targets (see `make help`). The `make` targets use `Build/Scripts/runTests.sh` which runs inside a Docker PHP image — use `make` when your host PHP differs from CI or when Imagick isn't installed locally.
<!-- AGENTS-GENERATED:END commands -->

## Response Style
- Answer first, elaborate only if needed; lead with the answer on yes/no or status questions. No sycophantic openers. Match response length to task complexity.

## Workflow
1. **Before coding**: Read nearest `AGENTS.md` + check Golden Samples for the area you're touching
2. **After each change**: Run the smallest relevant check (lint → typecheck → single test)
3. **Before committing**: Run full test suite if changes affect >2 files or touch shared code
4. **Before claiming done**: Run verification and **show output as evidence** — never say "try again", "should work now", "tested", "verified", or "all green" without pasted command output in the same turn

## File Map
<!-- AGENTS-GENERATED:START filemap -->
```
Classes/         → PHP classes (PSR-4: Netresearch\NrImageOptimize\); Processor.php = main dispatcher for /processed/* URLs (see Classes/AGENTS.md for the per-file map)
Configuration/   → TYPO3 DI + middleware + icons (Services.yaml, RequestMiddlewares.php, Icons.php, Backend/)
Resources/       → Public JS/CSS + Private Fluid templates + Language labels
Tests/           → Unit, Functional, Acceptance, Architecture (phpat), Fuzz
Documentation/   → RST sources for docs.typo3.org
Build/           → Tooling configs (phpstan.neon, PHPUnit xml, .php-cs-fixer.dist.php, rector.php, fractor.php) + Scripts/runTests.sh + Scripts/verify-harness.sh
docs/            → docs/ARCHITECTURE.md (component map), docs/adr/ (ADRs), docs/exec-plans/
.github/         → GitHub Actions workflows (ci, checks, release, republish, labeler, community, auto-merge-deps, check-template-drift, harness-verify)
ext_emconf.php   → TYPO3 extension metadata (version, dependencies)
composer.json    → Composer metadata (authoritative version + PHP/TYPO3 constraints)
```
<!-- AGENTS-GENERATED:END filemap -->

## Golden Samples (follow these patterns)
<!-- AGENTS-GENERATED:START golden-samples -->
| For | Reference | Key patterns |
|-----|-----------|--------------|
| PSR-15 middleware | `Classes/Middleware/ProcessingMiddleware.php` | thin delegation, request matching |
| Request dispatcher | `Classes/Processor.php` | static-cache-per-public-path, logging at 400-branches, symlink-aware allowed-roots |
| Service (auto-wired) | `Classes/Service/ImageManagerFactory.php` | constructor-inject, `final readonly class`, exception contract |
| Event | `Classes/Event/VariantServedEvent.php` | immutable DTO, `final readonly class`, named-arg constructor |
| ViewHelper | `Classes/ViewHelpers/SourceSetViewHelper.php` | Fluid attribute handling, static cache for `getimagesize()` |
| Symfony command | `Classes/Command/AbstractImageCommand.php` | shared template method, `final` helpers |
| Unit test | `Tests/Unit/ProcessorTest.php` | reflection into `final` class, `#[CoversClass]` + `#[UsesClass]` attributes |
| Functional test | `Tests/Functional/ProcessorSymlinkedFileadminTest.php` | EFS-symlink fileadmin reproduction setup |
<!-- AGENTS-GENERATED:END golden-samples -->

## Heuristics (quick decisions)
<!-- AGENTS-GENERATED:START heuristics -->
| When | Do |
|------|-----|
| Adding class | Follow PSR-4 in `Classes/` (no `src/` here); controllers → `Classes/Controller/`, services → `Classes/Service/` |
| Committing | Use Conventional Commits (feat:, fix:, docs:, etc.) |
| Adding dependency | Ask first - we minimize deps |
| Unsure about pattern | Check Golden Samples above |
<!-- AGENTS-GENERATED:END heuristics -->

## Repository Settings
<!-- AGENTS-GENERATED:START repo-settings -->
- **Default branch:** `main`
- **Merge strategy:** merge
- **Required checks (rulesets):** `ci / Code Style`, `ci / Functional Tests SQLite (8.2, ^13.4)`, `ci / Functional Tests SQLite (8.2, ^14.3)`, `ci / Lint (8.2)`, `ci / PHPStan (8.2, ^13.4)`, `ci / PHPStan (8.2, ^14.3)`, `ci / Rector`, `ci / Unit Tests (8.2, ^13.4)`, `ci / Unit Tests (8.2, ^14.3)`, `security / Composer Audit`
- **Active rulesets:** CI Required Checks, Copilot review for default branch, global, require-signed-commits, t3x-baseline, t3x-pull-request
<!-- AGENTS-GENERATED:END repo-settings -->

## Boundaries

### Always Do
- Run `composer ci:test` before committing (bundles lint + phpstan + rector + fractor + unit + acceptance + cgl).
- **Sign commits** with `git commit -S --signoff` — `main` branch protection requires signed commits (GitHub rejects unsigned pushes).
- Use **Conventional Commits**: `feat:`, `fix:`, `chore:`, `ci:`, `docs:`, `test:`, `refactor:`. See `git log --oneline -20` for established style.
- **Atomic commits**: one logical change per commit; each commit builds and passes tests independently.
- Verify `pwd` resolves inside the intended worktree before editing — not `.bare/`, not `~/.claude/skills/…`, not `~/.claude/plugins/cache/…`.
- Port relevant fixes from `main` to `TYPO3_12` (v12.4 LTS). Use `error_log(sprintf(...))` there instead of PSR Logger.
- Force-push only with `--force-with-lease`.
- PHP 8.2+ syntax; PSR-12 + TYPO3 CGL (enforced via `composer ci:test:php:cgl`).

### Ask First
- Adding new dependencies; modifying CI/CD configuration; changing public API signatures
- Running full e2e test suites; repo-wide refactoring or rewrites
- Operations that touch >3 repos (produce a dry-run plan first)

### Never Do
- Commit secrets, credentials, or sensitive data.
- Commit `composer.lock` — TYPO3 extensions are libraries; CI resolves per-matrix-cell. The file is in `.gitignore`.
- Commit baseline PHPStan errors (`Build/phpstan-baseline.neon` is `ignoreErrors: []`). Fix findings or add a path-scoped `identifier`-based `ignoreErrors` entry with a comment explaining why.
- Run `gh release create` for releases — the `release.yml` workflow handles this and a manual release makes the tag permanently immutable on GitHub.
- Use `secrets: inherit` in reusable workflows — pass each secret explicitly (supply-chain guard).
- Edit installed skill/plugin cache paths (`~/.claude/skills/`, `~/.claude/plugins/cache/`, `**/.bare/**`) — edit the source worktree.
- Push directly to `main` or `TYPO3_12` — always via PR.
- Merge a PR before all review threads are resolved and CI is fully green (including annotations — check via `gh api repos/lufox-digital/t3x-nr-image-optimize/commits/<SHA>/check-runs`).
- Squash commits during merge — use merge commits to preserve signed-commit chain.
- Bump `ext_emconf.php` / `Documentation/guides.xml` outside a release PR — those versions change only as part of the release PR (see "Release process"), never in a feature PR.
- Re-point a tag that already exists. Delete-and-re-push burns the version: Packagist pins a stable version to the reference it first saw and blocks the change ([immutable versions](https://blog.packagist.com/immutable-versions-on-packagist/)), so the package keeps serving the old commit. Recovery is the next patch version, never a retag.

## Contributing (for AI agents)
- Understand the problem before submitting code: read the linked issue, understand *why*, not just *what*.
- Every PR explains trade-offs and links its issue. Respond to review feedback — drive-by PRs without follow-up will be closed.

## Codebase State
<!-- AGENTS-GENERATED:START codebase-state -->
- No `@deprecated` markers in `Classes/` as of this verification.
- Architecture enforcement: `phpat` via `Tests/Architecture/ArchitectureTest` (wired in `Build/phpstan.neon`); rules mirrored in `docs/ARCHITECTURE.md`.
- PHPStan: level 10, empty baseline (enforced clean). `Build/phpstan.neon` documents path-scoped ergebnis rule suppressions per [PR #99](https://github.com/lufox-digital/t3x-nr-image-optimize/pull/99) / [#100](https://github.com/lufox-digital/t3x-nr-image-optimize/pull/100).
- Implementation conventions (architecture/security/performance) live in `Classes/AGENTS.md`; test conventions in `Tests/AGENTS.md`.
<!-- AGENTS-GENERATED:END codebase-state -->

## Scoped AGENTS.md (MUST read when working in these directories)
<!-- AGENTS-GENERATED:START scope-index -->
- `./Classes/AGENTS.md` — TYPO3 extension following TYPO3 CGL and PSR-12
- `./Tests/AGENTS.md` — typo3-testing
- `./Documentation/AGENTS.md` — typo3-docs
- `./Resources/AGENTS.md` — Static resources, assets, templates, and configuration files
- `./.github/workflows/AGENTS.md` — GitHub Actions workflows and CI/CD automation
<!-- AGENTS-GENERATED:END scope-index -->
> **Agents**: When you read or edit files in a listed directory, you **must** load its AGENTS.md first. It contains directory-specific conventions that override this root file. When instructions conflict, the nearest `AGENTS.md` wins; explicit user prompts override files.
