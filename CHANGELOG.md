# Changelog

All notable changes to the platform's shared pipelines are documented here: `process-pr.yml` and `process-main.yml` in
`.github/workflows`, which every process of the platform — each service and both backends-for-frontend — calls by its
commit.

The version tags of this repository (`vX.Y.Z`, signed by the organization's owner) version these pipelines alone. The
profile and the community files (`profile/`, `SECURITY.md`, `CONTRIBUTING.md`, the issue forms, the pull request
template) take effect from the default branch and carry no version.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html): a major version is one a caller
must act on, a minor one adds what a caller may use, a patch changes nothing a caller relies on.

## [Unreleased]

## [1.0.0] - 2026-12-20

The first release: one pull request check and one release for every process, each process calling them by their commit.

### Added

- **`process-pr.yml` — the checks of a pull request** (no inputs; `contents: read`, `packages: read`): restore,
  gitleaks over the pull request's commits (the platform's text rules from the shared checks' package extending the
  repository's `.gitleaks.toml`, the image pinned by digest), the build in Release, the format gate
  (`dotnet format --verify-no-changes`: whitespace, style, analyzers), the tests — with the SDK the repository's
  `global.json` names. A caller's job is `checks`, so its check is `checks / build-test-format`.
- **`process-main.yml` — the release on a merge to `main`** (`contents: write`, `packages: write`): the gate again, the
  image to GHCR (tags: the version and `sha-<commit>`, never `latest`), the annotated tag `v<version>` on the merge
  commit naming every image it pushed by digest, a line each, and the version's release page from the repository's
  changelog section. A version already tagged, or one without a changelog section, stops the run before anything is
  published. Inputs: `project` — the project whose `VersionPrefix` is the version; `extra-image` and
  `extra-image-context` — an image released beside the process's own under the same version and the folder it is built
  from, given together or not at all.
- **No long-lived token:** the platform's packages are read with the run's own token (`packages: read`), never a
  personal access token kept as a secret.
- **Every action pinned by its commit**, its version in a comment; Dependabot proposes the next one by a pull request
  (`.github/dependabot.yml`).

[Unreleased]: https://github.com/turn-based-game-platform/.github/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/turn-based-game-platform/.github/releases/tag/v1.0.0
