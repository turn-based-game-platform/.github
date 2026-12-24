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

- From a feature branch to `develop`, in every repository; `main` takes a pull request from `develop` — a release.
  Its checks must pass — the build under the shared analyzers, the format gate, the tests; the web apps' also in three
  browser engines.
- It names its task: `Closes turn-based-game-platform/tbgp-deploy#12` when it finishes one, `Part of
  turn-based-game-platform/tbgp-deploy#12` when more is to come. The merge that closes a task puts it to done on the
  [board](https://github.com/orgs/turn-based-game-platform/projects/1).
- Commits follow Conventional Commits, one line each: `type(scope): description`, one behaviour per commit. One that
  makes a task names it by its number in the tracker: `feat(docker): TBGP-12: description`; so does the pull request's
  title.
- Tests come with the change; a fix comes with a test that failed before it.
- A change keeps its repository's approach — its README says how the repository is built.
- Every repository is licensed under the GNU AGPL v3; a contribution is made under it.
