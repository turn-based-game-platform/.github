# Changelog

All notable changes to the platform's shared pipelines are documented here: in `.github/workflows`, `process-pr.yml` and
`process-main.yml`, which every process of the platform — each service and both backends-for-frontend — calls by its
commit, and `release-version.yml` and `image-release.yml`, which the web apps call the same way.

The version tags of this repository (`vX.Y.Z`, signed by the organization's owner) version these pipelines alone. The
profile and the community files (`profile/`, `SECURITY.md`, `CONTRIBUTING.md`, the issue forms, the pull request
template) take effect from the default branch and carry no version.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html): a major version is one a caller
must act on, a minor one adds what a caller may use, a patch changes nothing a caller relies on.

## [Unreleased]

## [2.1.0] - 2026-12-23

The release of an image stands apart from a process's gate, so the web apps, which no .NET SDK builds, are released the
same way. A process's caller changes nothing.

### Added

- **`image-release.yml` — the release of a version already checked,** for everything the platform ships as an image
  (`contents: write`, `packages: write`, `id-token: write`, `attestations: write`): the image to GHCR, its attestation,
  the version's tag, the release page. Inputs: `version`, `previous` and `tagged` — what the version's check wrote;
  `image` — a name of its own instead of the repository's; `dockerfile`; `package-feeds` — whether the build reads the
  NuGet feeds; `extra-image` and `extra-image-context`.
- **`release-version.yml` — the check of a version kept in a `package.json`** (`contents: read`), by the same script, on
  a merge to `main` and on a pull request to it.

### Changed

- **`process-main.yml` hands the version it checked to `image-release.yml`:** the images, the tag and the page are made
  there. Its inputs and the rights a caller grants stay the same; the images' attestations name that workflow as their
  signer.

## [2.0.0] - 2026-12-23

A caller acts on this version: its pull request's checks name the process's project, and its release grants the rights
of the build's attestation.

### Changed

- **`process-pr.yml` takes the input `project`** — the project whose `VersionPrefix` is the version, as the release
  takes it — and on a pull request to `main` checks the version its merge would release, as the release does: a merge
  to `main` cannot be taken back. **Breaking**: a caller passes `project`.
- **`process-main.yml` runs in three jobs:** `verify` — the version and the gate, its token reading only; `publish` —
  the images, their attestation and the version's tag; `page` — the release page. **Breaking**: a caller's job grants
  `id-token: write` and `attestations: write` beside `contents: write` and `packages: write`.
- **The version's check is one script, `.github/scripts/release-version.sh`,** which both pipelines check out at their
  own commit (`job.workflow_sha`) and run from no other. Besides a version already tagged and one without its section,
  it stops a version not above the last release and one whose section before is not the last release: GitHub keeps one
  pending run of a release and drops the one before it for the next, so a release that never ran is run first.
- **A release cut short after its tag finishes on a run again of the same commit:** its images and tag stand, so only
  a missing page is made; another commit with that version stops.

### Added

- **The build's attestation of every image** (`actions/attest`, a provenance the run signs with its own identity, kept
  by GitHub): that the image is this workflow's build of this commit — `gh attestation verify oci://<image>@<digest>
  --owner <organization>`.
- **A time limit on every job** (`timeout-minutes`): a hung step ends there, not at GitHub's six hours.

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

[Unreleased]: https://github.com/turn-based-game-platform/.github/compare/v2.1.0...HEAD
[2.1.0]: https://github.com/turn-based-game-platform/.github/compare/v2.0.0...v2.1.0
[2.0.0]: https://github.com/turn-based-game-platform/.github/compare/v1.0.0...v2.0.0
[1.0.0]: https://github.com/turn-based-game-platform/.github/releases/tag/v1.0.0
