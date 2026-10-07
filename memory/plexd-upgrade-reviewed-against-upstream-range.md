<!-- planwerk-agent: captured from plexsphere/plexsphere-node#9 -->

# A plexd upgrade moves to a release published once and is reviewed against the upstream commit range

**Summary**: The plexd pin moves only to a release tag that upstream published once, never to the new bytes of a republished tag; every upgrade is reviewed against the upstream commit range for changes to plexd's behavior on a host, each new runtime requirement of the binary gets a check in `flake.nix`, and the cosign identity in `check.yml` stays exactly as strict.

## Why a pin breaks

`packages/plexd.nix` pins each architecture's release binary by SRI hash in a fixed-output fetch. Nix checks that hash on every machine that builds a node, and no binary cache holds plexd's old bytes. So when upstream replaces the bytes behind a pinned tag, every node build fails: the `check` job, a live USB install (which builds the node on the target machine), and an SSH takeover.

That happened to v0.2.0. plexsphere/plexd published it four times between 2026-07-23 and 2026-07-27, each time from a newer commit, and the release ended up serving binaries built 31 commits after the pinned build (issue #9). A hash mismatch on the plexd fetch, with no change to `packages/plexd.nix`, is the symptom of a republished tag.

## Do not re-pin a moved tag

Issue #9 rejected re-pinning the republished v0.2.0 bytes:

- It would have been a 31-commit upgrade under an unchanged version number, from a tag that had already moved four times and could move again.
- It would still have carried the registration bug that plexd fixed in v0.3.0: older builds present the raw node secret key as their bearer credential, and the control plane refuses it with 401 on every call after registration.

The pin moved to v0.7.0 instead, a release published once (from plexsphere/plexd@93d3946).

## Reviewing an upgrade

The pull request or commit for an upgrade lists every upstream change in the range that touches plexd's behavior on a host, with its outcome for the node. The areas reviewed are:

- the sandbox directives;
- the host firewall;
- config semantics: keys renamed, removed or newly required, and defaults that moved;
- the files, devices and sockets plexd reaches.

v0.7.0 (50 commits, PR #10) and v0.8.0 (116 commits, commit `bffefb6`) were both reviewed this way. Where the binary gains a requirement, a check pins the node's side of it:

- **`plexd-sandbox-grants-net-admin`** (v0.7.0): `plexd up` probes nftables over netlink before it registers. It exits if `CAP_NET_ADMIN` or `AF_NETLINK` is missing, and then restarts forever.
- **`plexd-session-ports-open`** (v0.7.0): session listeners bind the mesh IP on an ephemeral port. See `memory/host-firewall-stays-enabled.md`.
- **`plexd-package-has-session-helper`** (v0.8.0): runs `plexd session-helper --help` on the pinned binary. A release without the subcommand exits 1, so a pin that moves backward fails here instead of on the first session a node serves.

## Verifying an upgrade

Each upgrade records these results:

- Both binaries match the release's `checksums.sha256`, and the SRI hashes are recomputed from the downloaded bytes.
- `cosign verify-blob`, run with the exact identity flags from `.github/workflows/check.yml`, prints `Verified OK` for amd64 and arm64.
- `nix build` realises both pinned fetches.

An upgrade does not touch `check.yml`, so the signing identity is never loosened to get a release through (see `memory/ci-verifies-pinned-plexd-binaries.md`).

Nothing in the repository runs a new plexd on a booted node against the control plane. That still needs a live install, and PR #10 records it as unverified.
