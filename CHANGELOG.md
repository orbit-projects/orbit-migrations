# Changelog

Notable user-facing changes are recorded here.

## Unreleased

- Add an explicit forward-only runner for ordered asynchronous migrations over the `orbit-sql`
  contract, recording each successful migration in the same transaction as its callback.
- Validate bounded version/name history and fail closed on drift or gaps. Deployment tooling owns
  single-runner coordination, provider lifecycle, and database-specific recovery policy.
