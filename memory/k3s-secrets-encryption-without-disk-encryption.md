<!-- planwerk-agent: captured from plexsphere/plexsphere-node#2 -->

# k3s encrypts Secrets at rest; full-disk encryption is out of scope

**Summary**: The node profile passes `--secrets-encryption` to k3s servers, which protects only a leaked datastore because the key sits on the same unencrypted root filesystem; the repository deliberately configures no full-disk encryption because a headless node has no way to unlock it on an unattended reboot.

Issue #2 asked for stock k3s flags. Review added `--secrets-encryption`. The flag is guarded on `services.k3s.role == "server"` because it is server-only, and an agent node would reject it.

The flag does less than its name suggests. k3s keeps the AES key in `/var/lib/rancher/k3s/server/cred/encryption-config.json` on the same root filesystem as the datastore. It bounds a leak of the datastore alone, such as a copied database file or a backup that excludes the credential directory. It does not protect against offline access to the disk. On a machine that already ran k3s, enabling it encrypts only Secrets written afterwards. The README documents `k3s secrets-encrypt reencrypt --force` followed by a k3s restart for those machines.

Review rejected a LUKS root. Nodes are headless, and an encrypted root needs an unlock path (a keyfile, a TPM binding or remote unlock), which needs a key-management design this repository does not have. Without one, every unattended reboot would stop at the passphrase prompt, which is worse than the exposure it closes. Revisiting full-disk encryption starts with that design.

The plexd sandbox masks `/var/lib/rancher` so that plexd cannot read this key (see `memory/plexd-sandbox-masks-root-equivalent-paths.md`).
