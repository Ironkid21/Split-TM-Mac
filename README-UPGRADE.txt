# Split TM Electron 44.12.2 upgrade

## Files to upload
1. `split-tm/package.json` -> repository path `split-tm/package.json`
2. `.github/workflows/build-macos.yml` -> repository path `.github/workflows/build-macos.yml`

The workflow regenerates `split-tm/package-lock.json` using npm from the pinned package.json, runs `npm ci`, verifies Electron is exactly 44.12.2, runs the requested checks, builds the universal macOS handoff, and uploads the regenerated lockfile as a separate Actions artifact.

## Important lockfile step
After the workflow completes, download the artifact named:
`split-tm-electron-44.12.2-package-lock`

Upload the contained `package-lock.json` to:
`split-tm/package-lock.json`

Commit that generated lockfile to GitHub. This makes future `npm ci` runs reproducible without regenerating the lock first.

## Workflow checks
- `npm ci`
- `npm ls electron` plus exact-version assertion
- `npm run verify`
- `npm run build`
- `npm run smoke`
- `npm run dist:mac:handoff`

The signing-handoff artifact is unsigned by design. Your organization must sign, notarize, and staple the final app before tester installation.
