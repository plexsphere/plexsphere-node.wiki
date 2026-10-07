<!-- planwerk-agent: captured from plexsphere/plexsphere-node#2 -->

# The flake exports no nixosConfigurations

**Summary**: This flake exports no `nixosConfigurations`: the example hosts are evaluated inside the `example-hosts-evaluate` check, install targets live under `lib.installTargets`, and a deployable host configuration lives only in a flake the operator owns, created from `templates/node`.

Issue #2 asked for `nixosConfigurations.example-x86_64` and `example-aarch64` as reference compositions. Review removed them. A `nixosConfigurations` entry is one `nixos-rebuild switch --flake …#example-x86_64` away from a real machine. It would install the repository's committed root SSH key and repoint `fileSystems` at the example's nonexistent disk, because disko's NixOS module defines `fileSystems` at activation without running the destructive script that creates them. An earlier review round tried to make the examples harmless with a deliberately invalid placeholder key instead. That stopped working once the key assertion began validating syntax (see `memory/ssh-keys-validated-by-wire-format.md`).

Later work added a second reason. `nix flake check` forces `config.system.build.toplevel` of every `nixosConfigurations` entry, and an install target without an identity (no `plexsphere.node.hostName`) cannot be forced. So:

- the live installer's targets live under the flake output `lib.installTargets`, which Nix knows and does not check. disko-install reaches them through a flake generated at ISO build time (`packages/install-target-flake.nix`), which republishes them as `nixosConfigurations`;
- the SSH takeover path uses `nix flake init -t github:plexsphere/plexsphere-node#node`. That writes an operator-owned flake defining `nixosConfigurations.node-x86_64` and `node-aarch64`, whose host name, keys and disk belong to one machine and not to this repository.

Rules that follow:

- Do not add a `nixosConfigurations` output to this flake. The `installer-target-not-deployable` check asserts `!(self ? nixosConfigurations)`.
- `placeholderKey` in `flake.nix` is a real, syntactically valid throwaway ed25519 key whose private half was never kept. It must stay out of every deployable output. `installer-target-carries-no-key` pins that install targets authorize no key.
- Example and placeholder disk devices are `/dev/disk/by-id/REPLACE-ME-…` paths that resolve to no disk.
- The issue's acceptance commands `nix eval .#nixosConfigurations.example-<arch>.config.system.build.toplevel.drvPath` do not exist. `nix flake check --all-systems` covers the same ground through `example-hosts-evaluate`.
