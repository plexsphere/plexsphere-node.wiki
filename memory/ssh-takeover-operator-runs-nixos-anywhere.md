<!-- planwerk-agent: captured from plexsphere/plexsphere-node#3 -->

# The SSH takeover runs nixos-anywhere from an operator-owned host flake

**Summary**: The SSH takeover path has no wrapper script: the operator creates a host flake with `nix flake init -t github:plexsphere/plexsphere-node#node`, edits `node.nix`, and runs `nix run github:nix-community/nixos-anywhere -- --flake .#node-<arch> --build-on remote …` against the machine, while this repository checks the template at evaluation depth only.

Issue #3 settled two points on 2026-09-17.

## The operator drives nixos-anywhere directly

A wrapper in the style of `packages/plexsphere-install.nix` was rejected. That design would prompt for the identity and drive nixos-anywhere with `--store-paths`. `--store-paths` needs the disko script and the system closure built on the source machine, and a macOS workstation cannot build them without a Linux builder. `--flake` mode evaluates locally, and with `--build-on remote` it builds on the target, so the path works from macOS. A wrapper would also leave no flake behind. The directory the operator ran from is how the node is changed later: `nixos-rebuild switch --flake .#node-x86_64 --target-host root@<address>`, run from a Linux machine.

nixos-anywhere is not an input of this flake, and `flake.lock` does not pin it. Operators run it with `nix run github:nix-community/nixos-anywhere`, as its own documentation does.

The template exists because this flake exports no `nixosConfigurations`, and nixos-anywhere needs one entry with a real host name, keys and disk (see `memory/no-nixosconfigurations-output.md`).

## Why the template looks the way it does

`templates/node/flake.nix`:

- **`plexsphere-node` is the only input, and `nixpkgs.follows = "plexsphere-node/nixpkgs"`.** The node is built from the nixpkgs revision this repository's checks evaluate, so `system.stateVersion = "26.05"` in `node.nix` names the release the node is installed under.
- **No `disko` input.** `nixosModules.disk` imports disko's module itself, so disko comes in through `plexsphere-node`'s lock.
- **Two entries, `node-x86_64` and `node-aarch64`.** The architecture is picked by attribute name on the command line and never by editing the file.
- **`{ nixpkgs.hostPlatform = system; }` is a plain definition, not the `system` argument of `nixosSystem`.** It outranks the `lib.mkDefault` hostPlatform that the generated `hardware-configuration.nix` writes, so the attribute name alone decides the platform. The issue gave a different reason, a collision with nixpkgs' legacy `nixpkgs.system` assertion. That reason was wrong: the assertion counts only definitions stronger than `mkDefault`.
- **`./hardware-configuration.nix` is imported only when `builtins.pathExists` finds it.** nixos-anywhere writes the file during the run (`--generate-hardware-config nixos-generate-config ./hardware-configuration.nix`) and `git add --intent-to-add`s it inside a repository. The flake has to evaluate before the file exists: for the pre-flight eval, and for nixos-anywhere's own evaluation before the kexec. The import is optional only in syntax. nixpkgs' default initrd modules cover SATA, NVMe, SCSI, MMC and USB but no virtio device, so without the file a node in a virtio VM does not find its root disk. On hardware, the file adds controller modules and CPU microcode. The operator keeps the generated file next to `node.nix`. To check the import, note that `boot.initrd.availableKernelModules` merges to a list, so use `--apply 'builtins.elem "virtio_blk"'`. The issue's `m.virtio_blk or false` prints `false` either way.

`templates/node/node.nix` ships with the host name `plex-node-01`, an empty key list, and the disk `/dev/disk/by-id/REPLACE-ME`:

- The empty list fails the `sshAuthorizedKeys` assertion until the operator adds a key. A key committed in the template would be authorized on every node taken over with it, which is the same reason `placeholderKey` stays out of every deployable output. A visibly broken key such as `AAAA-REPLACE-ME` was rejected because it fails the same assertion with a less direct message.
- The placeholder disk resolves to nothing, so disko's destroy phase fails before it writes anything.
- The host name is valid because k3s only needs it unique per cluster.
- The two commented lines carry the optional identity of the USB path: `plexsphere.node.hashedPasswordFile` and `services.plexd.settings.api.base_url`.

## The order of a run, and what the README defends against

- **Pre-flight eval.** `nix eval --raw .#nixosConfigurations.node-x86_64.config.system.build.toplevel.drvPath` runs every module assertion on the source machine. With `--build-on remote`, nixos-anywhere builds the disko script, partitions the disk, and only then builds the system, which is where the assertions run. A missing key would therefore surface on a disk that is already wiped. On a Linux source machine of the target's architecture without `--build-on remote`, the system is built before the disko phase, and the pre-flight only moves the failure in front of the kexec.
- **A failure after the kexec is recoverable.** The target stays in the RAM installer and accepts the operator's key. The fix is to edit `node.nix` and run the same command again. nixos-anywhere recognises `VARIANT_ID=installer` and skips a second kexec.
- **Credentials go through `--extra-files`, from a directory outside the flake directory.** Nix copies a flake's whole directory into the world-readable store on every evaluation, so a token kept next to `node.nix` would leak there. The README builds the directory under `umask 077`. nixos-anywhere copies it with `tar --no-same-owner`, which keeps the modes and makes root the owner, and does so before `nixos-install` runs the activation that reads the password file. Which files are delivered, and why they never enter the configuration, is in `memory/plexd-credentials-delivered-out-of-band.md`.

## CI stays at evaluation depth

disko's `installTest` VM test is not in CI. The install-and-boot criteria of the issue (k3s and plexd active with the node `Ready`, the disk layout, the file modes, the failure runs) are left to a manual run in a QEMU VM. The PR that landed the path did not perform that run, so nothing in this repository records an end-to-end takeover.

CI covers the template through `takeoverHost` in `flake.nix`. It imports `./templates/node/flake.nix`, calls its `outputs` with this flake's `nixpkgs` and `plexsphere-node = self`, and then calls `extendModules`. The checks therefore exercise the file an operator instantiates, against the modules under review, with no network. Restating the template's module list in `flake.nix` would lose exactly that coverage.

- `takeover-template-evaluates` supplies one key and forces the toplevel on both architectures. It holds the host name, platform, disk, keys, the absent password file, and `stateVersion == lib.trivial.release` to what the template declares.
- `takeover-template-rejects-unedited-key` proves the shipped template fails the key assertion.
- `takeover-docs-match-the-template` pins the template's input URL and the README commands. See `memory/cross-file-strings-pinned-by-checks.md`.

Rules:
- No nixos-anywhere input, no wrapper package, and no `nixosConfigurations` entry in this flake.
- An option rename under `plexsphere.*` must keep the template evaluating.
- A change to the README's takeover command or the template's file set updates `takeover-docs-match-the-template` in the same change.
