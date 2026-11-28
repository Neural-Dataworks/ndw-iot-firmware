## What changed and why

<!-- One or two sentences. Link the issue if there is one. -->

## Checklist

- [ ] Opened against `dev` (only release merges go to `main`).
- [ ] CI passes: host tests and every board build.
- [ ] Binaries or `manifest.json` are not edited by hand; they are generated (`python3 scripts/build-manifest.py`).
- [ ] If the image changes, the `revision` in its `build.json` is bumped, so each released version is unique.
- [ ] `CHANGELOG.md` has an entry under **Unreleased**.
