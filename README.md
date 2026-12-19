# GatherTV Hub — Official Installers and Plugin Center

Official public distribution repository for GatherTV app installers and the
official plugin center. The signed catalog retains the protocol name
`extension-catalog.json` / `extension_catalog`, while the user-facing
experience in the app is called **Plugin Center**.

## Repository Contents

- `extension-catalog.json` on `main`: Ed25519-signed official plugin catalog
  index covering source bundles, signed Runtime APKs / Archives, player
  components, and asset bundles.
- Versioned GitHub Releases: immutable, digest-pinned assets for published
  GatherTV app packages and signed plugins, including Runtime packages. The
  current `runtime-release-2026-11-16-abi` release contains six signed Node.js,
  Python, and Spider Runtime APKs; app installers and additional plugins are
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
