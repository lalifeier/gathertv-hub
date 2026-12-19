# GatherTV Hub

Official public distribution repository for GatherTV installers, signed Runtime
packages, and the official media extension catalog. Application source code and
build/release scripts are maintained in the private GatherTV development
repository (`lalifeier/flutter_riverpod_repo`).

## Repository Contents

- `extension-catalog.json` on `main`: Ed25519-signed official extension catalog
  index covering source bundles, signed Runtime APKs / Archives, player
  components, and asset bundles.
- Versioned GitHub Releases: immutable, digest-pinned assets for published
  GatherTV app packages and signed Runtime packages. The current
  `runtime-release-2026-11-16-abi` release contains six signed Node.js, Python,
  and Spider Runtime APKs; app installers and additional extensions are
  published under new immutable release tags after build and signing.
- No `runtime-manifest.json`, legacy Runtime distribution Worker, or
  compatibility manifest endpoint is maintained. Clients read only the signed
  `extension-catalog.json` and immutable Release assets.

## Verification & Distribution Policy

- Every catalog update is signed with an Ed25519 publishing key authorized by
  GatherTV's offline root key (`keyAuthorizations`), carries a monotonic
  `sequence` and UTC `expiresAt`, and pins every artifact to an immutable
  versioned HTTPS Release URL and SHA-256 digest.
- Published Release assets are immutable. New versions are published under new
  tags only after artifact type, platform/ABI, size, digest, and signing checks
  pass. The catalog is updated only after all referenced Release assets have
  been uploaded and verified.
- Clients verify catalog signatures, key authorization, expiry, sequence,
  platform/ABI/host compatibility, and artifact digests. No unverified
  installation path is provided.
