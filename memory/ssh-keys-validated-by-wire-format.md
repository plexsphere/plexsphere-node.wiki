<!-- planwerk-agent: captured from plexsphere/plexsphere-node#2 -->

# Root SSH keys are validated against the OpenSSH wire format

**Summary**: The node profile's assertion rejects any `plexsphere.node.sshAuthorizedKeys` entry that is not a well-formed OpenSSH public key of a known type and blob length, because password login is disabled and sshd silently skips a malformed line, so one bad paste locks the node out after rebuild.

Root is the only account on a node, and SSH is key-only: `PasswordAuthentication = false`, `KbdInteractiveAuthentication = false`, `PermitRootLogin = "prohibit-password"`. Issue #2's assertion checked only that the list was non-empty. Review tightened it twice:

1. A non-empty list passes a truncated or half-substituted key. sshd skips that line without an error, and the node becomes unreachable.
2. A character-set floor (`[A-Za-z0-9+/]{32,}`) still accepted 46 of an ed25519 key's 68 characters. It also accepted a label that disagrees with the type encoded in the blob, and sshd reads the blob.

`keyPatterns` in `modules/node.nix` pins both halves. Each pattern begins with the base64 encoding of the type string the blob must carry, then fixes the blob length. The length is exact for ed25519 and ECDSA P-256/P-384/P-521, and a floor for RSA (a 2048-bit blob) and the two FIDO `sk-` types. The prefixes and lengths come from real `ssh-keygen` output.

Deliberate narrowings:

- RSA keys below 2048 bits are rejected, although sshd accepts them. The floor cannot be lower without letting a truncated 2048-bit key through.
- authorized_keys option prefixes (`restrict`, `command=`) are rejected. Set those through `users.users.root.openssh.authorizedKeys.keys` directly.
- An entry is `<type> <base64>[ comment]` with single spaces. CRLF endings and runs of blanks fail.

An empty list is allowed only with `services.cloud-init.enable`, which writes root's keys at first boot (a later change). The validity half holds unconditionally.

Consequences:

- Placeholder keys in examples and checks must be real, valid keys (`placeholderKey` in `flake.nix`), never visibly broken strings. A broken placeholder reproduces the lockout the assertion exists to catch.
- Every other place that accepts keys must apply the same rules before it commits to anything. The live installer (`packages/plexsphere-install.nix`) rejects or normalizes, at the prompt, the four shapes `ssh-keygen -l` accepts and this option rejects. `installer-key-rules-match-the-module` pins those shapes, so a rule changed here has to change the installer too.
- `keyless-node-rejected` and `malformed-key-rejected` pin the failing branches.
