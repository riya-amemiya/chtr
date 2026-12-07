# Contributing to chtr

Please read [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) before opening an issue or
pull request.

## Setup

This repository uses [Bun](https://bun.sh).

```sh
bun install
```

## Checks

Pull requests to `main` run:

```sh
bun run ci
bun run build
bun test tests/unit
```

`bun run ci` runs oxlint and the oxfmt format check. `bun run lint` applies
oxlint fixes and oxfmt formatting.

## Tests

Unit tests live in `tests/unit` and run with `bun run test`. Browser tests run
with `bun run test:browser`. Add tests when the conversion of HTML to React
elements changes.

## Pull requests

Target `main` and fill in the pull request template. Mergify merges pull
requests through its merge queue once CI passes. Pull requests from
contributors also need an approving review from `riya-amemiya`; the
maintainer's own pull requests enter the queue when they carry the `approve`
label. Dependabot pull requests enter the queue once CI passes, without a
review.

## Security

Report vulnerabilities as described in [SECURITY.md](SECURITY.md). Do not open
a public issue for a security problem.
