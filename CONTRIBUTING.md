# Contributing

The platform is built in the open by one author; a report, an idea or a pull request is welcome.

## Reporting

- **A bug or an idea:** an issue in the platform's tracker,
  [`tbgp-deploy`](https://github.com/turn-based-game-platform/tbgp-deploy/issues/new/choose) — its forms ask for what is
  needed.
- **A security problem:** never a public issue — the [security policy](SECURITY.md).

## Building and running

The whole platform from its released images, the development stack, a service from source:
[try it](https://github.com/turn-based-game-platform/.github/blob/main/profile/README.md#try-it).

## A pull request

- From a feature branch: to `develop` in a service, a backend-for-frontend and the platform host, to `main` elsewhere.
  Its checks must pass — the build under the shared analyzers, the format gate, the tests.
- Commits follow Conventional Commits, one line each: `type(scope): description`, one behaviour per commit.
- Tests come with the change; a fix comes with a test that failed before it.
- A change keeps its repository's approach — its README says how the repository is built.
- Every repository is licensed under the GNU AGPL v3; a contribution is made under it.
