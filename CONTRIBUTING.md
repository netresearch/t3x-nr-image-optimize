<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->
# Contributing

Thank you for considering a contribution to **nr_image_optimize**.

## Getting Started

1. Fork the repository and clone your fork.
2. Install dependencies:
   ```bash
   composer install
   ```
3. Create a feature branch from `main`:
   ```bash
   git checkout -b feature/your-feature main
   ```

## Development

### Coding Standards

This project follows [PSR-12](https://www.php-fig.org/psr/psr-12/) and enforces style via PHP-CS-Fixer:

```bash
make cgl          # Check code style (dry-run)
make cgl-fix      # Auto-fix code style
```

### Static Analysis

PHPStan at level 10, Rector, and Fractor are used for static analysis:

```bash
make phpstan      # Run PHPStan
make rector       # Run Rector dry-run
make fractor      # Run Fractor dry-run
```

### Testing

```bash
make test         # Run unit, functional and acceptance tests
make test-fuzz    # Run fuzz tests
```

> **Note:** `make test` runs the PHPUnit suites only. `composer ci:test`
> additionally runs lint, PHPStan, Rector, Fractor and the code style check,
> but not the functional tests.
>
> CI runs the fuzz tests on every pull request (`checks.yml`). You can run
> them locally with `make test-fuzz`.

### Full CI Check

Run all checks locally before submitting:

```bash
composer ci:test
```

## Pull Requests

1. **Open an issue first** to discuss your proposed change.
2. Keep PRs focused on a single concern.
3. Ensure all CI checks pass before requesting review.
4. Follow the pull request template.

## Reporting Issues

- Use the [bug report template](https://github.com/lufox-digital/t3x-nr-image-optimize/issues/new?template=bug_report.md) for bugs.
- Use the [feature request template](https://github.com/lufox-digital/t3x-nr-image-optimize/issues/new?template=feature_request.md) for enhancements.

## Security

For security vulnerabilities, please follow the [Security Policy](SECURITY.md). Do **not** open public issues.

[docs/SECURITY-ASSURANCE.md](docs/SECURITY-ASSURANCE.md) describes what the
extension protects against and what it does not, its trust boundaries, and
the code and tests behind each claim.

## Governance and policies

This extension follows the organisation-wide Lufox policies:

- [Governance](https://github.com/lufox-digital/.github/blob/main/GOVERNANCE.md):
  ownership, roles, how decisions are made and conflicts resolved.
- [Roadmap](https://github.com/lufox-digital/.github/blob/main/ROADMAP.md):
  planned and excluded work for the next twelve months.
- [Handling of dependency and code analysis findings](https://github.com/lufox-digital/.github/blob/main/SECURITY.md#handling-of-dependency-and-code-analysis-findings):
  which vulnerability, licence and static-analysis findings must be fixed,
  by when, and how exceptions are recorded.
- [Secret management](https://github.com/lufox-digital/.github/blob/main/SECURITY.md#secret-management):
  where CI and release credentials are stored, who may use them, how
  committed secrets are detected, and when secrets are rotated.
- [Access roster](https://github.com/lufox-digital/.github/blob/main/docs/access-roster.md):
  the people and teams with administrative or write access to this
  repository.

Checks that run on every pull request in this repository:

- `.github/workflows/checks.yml`: Composer Audit (fails on any advisory for
  an installed package) and Opengrep SAST, both through
  `typo3-ci-workflows`' `security.yml` (which Opengrep findings block a
  pull request is set by the organisation's
  [static analysis rule](https://github.com/lufox-digital/.github/blob/main/SECURITY.md#static-analysis-sast));
  Dependency Review (fails on newly added dependencies with a vulnerability
  of severity high or higher); PHP License Audit (`license-check.yml`, fails
  when a Composer dependency declares `SSPL`, `BSL` or `BUSL`, or an `SSPL-`
  or `BUSL-` identifier of any version, such as `SSPL-1.0` or `BUSL-1.1`;
  `BSL-1.0` passes); CodeQL for the
  JavaScript, the TypeScript and the workflow files (CodeQL has no PHP
  analysis; PHPStan and Opengrep cover the PHP code); Betterleaks secret
  scanning; zizmor for the workflow files; the fuzz tests (the `fuzzy`
  suite in `Build/phpunit.xml`); the pull request quality check. Its
  `All security checks` job fails unless every one of these jobs succeeded
  or was skipped.
- `.github/workflows/check-template-drift.yml`: compares the files of the
  organisation's `typo3-extension` template in `lufox-digital/.github` with
  this repository's copies and fails when one is missing or behaves
  differently (YAML files are compared as parsed documents, so a
  difference only in comments, key order or whitespace is reported as a
  notice). Files listed under `intentional-drift` in
  `.github/template.yaml`, and that file itself, are not compared.
- `.github/workflows/ci.yml`: PHP lint, code style, PHPStan (level 10,
  `Build/phpstan.neon`, including the architecture rules in
  `Tests/Architecture/`), Rector, unit, functional (SQLite) and acceptance
  tests on PHP 8.2 to 8.6 with TYPO3 13.4 and 14.3, and the documentation
  rendering of `Documentation/`.
- `.github/workflows/harness-verify.yml`: `Build/Scripts/verify-harness.sh`.

## License

By contributing, you agree that your contributions will be licensed under the [GPL-3.0-or-later](LICENSE) license.

## Commit Signing

All commits must be cryptographically signed and carry a DCO sign-off: `git commit -S --signoff`. The `require-signed-commits` ruleset on the default branch enforces the signature (the "Verified" badge on GitHub); the DCO check enforces the `Signed-off-by` trailer — these are two different things and both are required. Quickest setup is SSH signing: register your SSH key as a *signing key* on your GitHub account, then `git config --global gpg.format ssh && git config --global user.signingkey ~/.ssh/<key>.pub`.
