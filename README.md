# GatherTV Hub

Official public distribution repository for GatherTV installers, signed Runtime
packages, and the official media extension catalog. Application source code and
build scripts are maintained privately elsewhere.

## Repository Contents

- `extension-catalog.json` on `main`: Ed25519-signed official extension catalog
  index covering source bundles, signed Runtime APKs / Archives, player
  components, and asset bundles.
- Versioned GitHub Releases: immutable release assets, including GatherTV
  Android APK/AAB, iOS IPA, Windows/macOS/Linux installers, signed Runtime
  APKs, catalog snapshots, and `SHA256SUMS`.

## Verification & Distribution Policy

- Every catalog update is signed with an Ed25519 publishing key authorized by
  GatherTV's offline root key (`keyAuthorizations`), carries a monotonic
  `sequence` and UTC `expiresAt`, and pins every artifact to an immutable
  versioned HTTPS Release URL and SHA-256 digest.
- Legacy `runtime-manifest.json` has been superseded by
  `extension-catalog.json`. The runtime distribution Worker validates the
  signed catalog directly and serves backward-compatible manifest responses.
- Published Release assets are immutable; new versions are published under new
  tags after digest verification.
