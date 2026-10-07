<!-- planwerk-agent: captured from plexsphere/plexsphere-node#14 -->

# The session helper's trust anchor stays out of plexd's reach

**Summary**: The session helper trusts only `tunnel.session_signing_public_key` (set through `services.plexd.sessionSigningPublicKey`) or the key it pins at `/etc/plexd/session-signing-key` on its first run, and either is a trust anchor only while plexd's unit keeps `/etc` read-only, so that unit never gets `ReadWritePaths` or `ConfigurationDirectory`.

The session helper runs as unconfined root (see `memory/plexd-session-helper-unsandboxed-socket-units.md`). A compromised plexd cannot use it to open root shells, because the helper verifies every session token again, against a key plexd cannot change.

## Where the key comes from

- When `services.plexd.sessionSigningPublicKey` is set, the module renders it to `tunnel.session_signing_public_key` in `/etc/plexd/config.yaml`, and the helper trusts only that key.
- When the option is `null`, the helper copies `signing_public_key` from plexd's `identity.json` to `/etc/plexd/session-signing-key` (mode `0644`) on its first run, and from then on trusts only that file. This is trust on first use. On a node that has not registered yet, the helper refuses with `session helper: node is not registered; no signing key to pin` and writes nothing.

No module declares the pin file, so NixOS's `/etc` activation leaves it alone.

## Why `/etc` must stay read-only to plexd

Both anchors live under `/etc/plexd`. Today:

- plexd's unit has `ProtectSystem = "strict"`;
- tmpfiles keeps `/etc/plexd` at `0750 root:root`;
- plexd's writable directories come from `StateDirectory` and `RuntimeDirectory`, not from `ReadWritePaths`.

A later `ConfigurationDirectory = "plexd"` or `ReadWritePaths` entry would make `/etc/plexd` writable to plexd again without any change to `ProtectSystem`. plexd could then replace the pin with a key of its choosing, and nothing else would notice. `plexd-session-anchor-read-only` requires `ProtectSystem` to be `full` or `strict` and rules out both directives.

## Key rotation

The helper does not follow a Domain signing-key rotation; plexd's helper leaves that out by design (plexsphere/plexd#93). After a rotation, or after the node registers with another Domain, the ssh login still succeeds. Every shell and command then fails with `signature does not verify against a trusted key` until `services.plexd.sessionSigningPublicKey` holds the new key.

Deleting the pin does not help. The next run pins the key from `identity.json` again, and plexd rewrites that file only when it registers.

## Not asked for at provisioning

The live USB installer, the cloud-init user-data and the takeover template do not prompt for the key, for three reasons:

- The key belongs to a Domain, not to a machine.
- The option reaches every provisioning path that imports the module.
- A node without the key pins one on first use.

Setting the option when the node is provisioned closes the trust-on-first-use window.

Unlike the bootstrap token (see `memory/plexd-credentials-delivered-out-of-band.md`), this value is a public key. Rendering it into the world-readable Nix store is therefore acceptable.
