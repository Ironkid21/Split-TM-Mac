# Split TM 2.1.0 — Universal macOS Build

## Distribution

The macOS workflow now produces one unsigned universal DMG:

`Split-TM-2.1.0-mac-universal.dmg`

The app bundle contains both Intel (`x86_64`) and Apple Silicon (`arm64`) executable slices. Users download the same installer on either Mac type.

## Build behavior

- Electron Builder target: `dmg`
- Architecture: `universal`
- Separate x64 and arm64 DMGs: disabled
- Separate ZIP distribution artifact: disabled
- CI verifies the DMG contains a `Split TM.app` executable with both `x86_64` and `arm64` slices using `lipo`.
- TypeScript checks and the full Vitest suite run before packaging.

## Build locally on macOS

From the Split TM project directory:

```bash
npm ci
npm run verify
npm run dist:mac:unsigned
```

The output is written to `release/`.

## Signing and notarization

This workflow creates an unsigned testing build. For public distribution without Gatekeeper warnings, configure an Apple Developer ID Application certificate and notarization credentials in GitHub Actions secrets, then enable signing and notarization.

## Auto-update note

The ZIP target was removed from the user-facing build because this project currently does not include `electron-updater`/Squirrel.Mac update delivery. If automatic in-app updates are added later, revisit the ZIP update artifact requirement before changing the release targets.
