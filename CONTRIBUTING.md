# Contributing

Thank you for considering a contribution.

## Branches

- `main` is production. CI publishes the binaries and `manifest.json` that the
  flasher reads from it, and tags the release. Nobody commits to it by hand.
- `dev` is the integration branch. **Open pull requests against `dev`.**

Create a branch from the latest `dev`, make your change, and open a pull request
into `dev`. Maintainers merge `dev` into `main` when it is time to release.

## Before you open a pull request

- Host tests: `cd src/host-tests && pio test -e native`. CI runs them, and then
  builds every board, on each pull request. Both must pass. A pull request
  build is a release candidate (`x.y.z-rc.<n>+sha`) attached to the run; it is
  never committed.
- Do not edit `builds/**/*.bin` or `manifest.json`; they are generated. Edit
  `builds/**/build.json` for what a build is, then run
  `python3 scripts/build-manifest.py` to check it.
- When a change alters an image, bump its `revision` in `build.json`: a
  released version must not change, so different binaries need a new revision.
- Add an entry under **Unreleased** in `CHANGELOG.md`.
- Behavior is specified in `openspec/specs/`; a behavior change starts as a
  change in `openspec/changes/`. See `AGENTS.md`.
- No key, credential or account data belongs in an image or in the repository.

## Reporting problems

Open an issue for bugs and requests. For a security vulnerability follow
[SECURITY.md](SECURITY.md) instead.
