# GatherTV Hub — Official Catalog and Release Assets

Official public distribution repository for GatherTV's signed extension catalog
and versioned plugin / Runtime release assets. The protocol file is named
`extension-catalog.json`; in the app UI it is shown as **Plugin Center**.

## Repository Contents

- `main/extension-catalog.json`: Ed25519-signed official extension catalog
  (currently `schemaVersion: 1`, `sequence: 2`). It lists `official.player.*`
  and `official.runtime.{node,spider,python,php}` entries with pinned versioned
  Release URLs, sizes, SHA-256 digests and artifact signatures.
- Release tag `extensions-v1.0.0`: immutable, digest-pinned Release assets and
  `SHA256SUMS` for the published plugins and Runtime packages.

No legacy `runtime-manifest.json` or legacy runtime distribution Worker is
maintained. Clients read only the signed `extension-catalog.json` and immutable
Release assets.

## Verification & Distribution Policy

- Every catalog update is signed with an Ed25519 publishing key authorized by
  GatherTV's offline root key (`keyAuthorizations`), carries a monotonic
  `sequence` and UTC `expiresAt`, and pins every artifact to an immutable
  versioned HTTPS Release URL and SHA-256 digest.
- Published Release assets are immutable. New artifact versions are published
  under versioned file names, and catalog updates only reference assets after
  upload and verification succeed.
- Clients verify catalog signatures, root-key authorization, expiry, sequence,
  platform/ABI/host compatibility, and artifact digests. No unverified
  installation path is provided.
