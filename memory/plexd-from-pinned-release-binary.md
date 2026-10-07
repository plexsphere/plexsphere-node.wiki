<!-- planwerk-agent: captured from plexsphere/plexsphere-node@09b3d6b7b4feffe5da32ca915d553f2086104101 -->

# plexd is the prebuilt upstream release binary, not a source build

**Summary**: The flake consumes plexd as the prebuilt Go binary released from github.com/plexsphere/plexd and never builds plexd from source.

The first README fixed this as part of the node's target state: plexd is "consumed as the prebuilt Go binary released from plexsphere/plexd". Nodes run the bytes that plexd's own release pipeline produced, not a second build of the same tag with a different toolchain.

At HEAD `packages/plexd.nix` still follows this. It is a `stdenvNoCC` derivation that fetches the release binaries for `x86_64-linux` and `aarch64-linux` from the plexd GitHub release and installs the downloaded file as `bin/plexd`. The binaries are statically linked Go builds, so no patching is needed, and the derivation's `meta.sourceProvenance` is `binaryNativeCode`. There is no fallback to a source build; an unsupported system fails evaluation.
