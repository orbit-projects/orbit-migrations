# Orbit Migrations: development

This package declares support for `>=3.11,<3.15` in `pyproject.toml`. That declaration is distinct from evidence that hosted CI ran.

Use the checks for each language manifest present in this repository:

### Python package

```bash
python -m pip install -e '.[dev]' build
pytest
ruff check src tests
ruff format --check src tests
mypy
python -m pip install --upgrade 'setuptools>=84.1.0'
python -m pip_audit --skip-editable --progress-spinner off
```

Optional SDKs and live-service tests are described by the package README. Do not run an opt-in live test against a shared or production service unless its own documentation explicitly supports that use.

## Release readiness

Before publishing a release, verify the exact source revision, SQL contract compatibility, and
artifacts:

- Require hosted Python 3.11–3.14 CI, dependency audit, and wheel/source builds on the candidate
  commit. Inspect the distributions for the expected public modules, metadata, and license.
- Check compatible `orbit-sql` versions and ensure this package still adds no database driver,
  ORM, or web framework to its runtime dependencies. Test the documented install combination with
  the intended SQL provider.
- Preserve deterministic coverage for ordered positive versions, duplicate/changed/missing history,
  bounded history size, atomic migration plus history recording, rollback on failure and
  cancellation, repeated application, and sanitized errors.
- Review operations guidance for deployment sequencing, transactional DDL behavior in each
  supported provider, and the single-runner boundary. The runner serializes only within one
  instance; it does not coordinate multiple processes or acquire distributed migration locks.
- Confirm forward-only behavior, no automatic discovery or downgrade claim, alpha status, changelog,
  and release metadata. Exercise recovery from failed migrations using disposable databases, not a
  production schema.

## Contribution expectations

Add focused regression coverage for behavior changes. Update the README and relevant guide when a contract, configuration option, security property, lifecycle rule, or operational assumption changes. Report the exact versions and services exercised; local checks do not imply hosted CI or release validation.
