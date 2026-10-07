<!-- planwerk-agent: captured from plexsphere/plexsphere-node#2 -->

# CI realizes the pinned plexd fetches and verifies their sigstore bundles

**Summary**: CI builds both pinned plexd fixed-output fetches and runs `cosign verify-blob` on the realized bytes against plexd's `release.yml` workflow on tag refs, because evaluation never checks a pinned hash and the release's `checksums.sha256` proves only that the binary and the checksum file agree.

Issue #2 recorded an author decision that CI "evaluates both architectures but builds nothing", and it listed sigstore verification of the plexd binaries as a non-goal. Review reversed both:

- **Evaluation never realizes a fixed-output derivation.** A mistyped or swapped SRI hash in `packages/plexd.nix` would first surface on a real deploy. `passthru.sources` exposes both architectures' fetches, so the x86_64 runner realizes `.#packages.x86_64-linux.plexd.sources.aarch64-linux` too, with no aarch64 builder.
- **Matching checksums is not provenance.** `checksums.sha256` ships from the same release page as the binaries. cosign proves that the bytes came out of plexd's release pipeline.

The certificate identity is pinned narrowly. The Fulcio SAN has the form `https://github.com/OWNER/REPO/.github/workflows/FILE@REF`, so anchoring on the repository alone would accept a signature from any workflow on any branch or pull-request ref, including one an outside contributor can trigger. The check requires `--certificate-identity-regexp '^https://github\.com/plexsphere/plexd/\.github/workflows/release\.yml@refs/tags/v'`, `--certificate-github-workflow-repository plexsphere/plexd` and the GitHub Actions OIDC issuer.

The rest of CI stays at evaluation level wherever a build is unaffordable. `nix flake check --all-systems` evaluates both architectures and replaced the issue's two explicit per-architecture `nix eval` steps, which it already forces. The aarch64 installer ISO and machine image are only evaluated.

To upgrade plexd, bump `version` in `packages/plexd.nix` and replace both SRI hashes with values converted from the new release's `checksums.sha256` (`nix hash convert --hash-algo sha256 --to sri <hex>`). CI then realizes both fetches and verifies both signatures. See `memory/plexd-from-pinned-release-binary.md` for why the release binary is used at all.
