<!-- planwerk-agent: captured from plexsphere/plexsphere-node#16 -->

# Strings that couple two files are pinned by a flake check

**Summary**: When two files agree only through a repeated literal or an interpolation (a disko disk name, a flake attribute, a host list, a README command, a published file path), `flake.nix` carries a check that greps or asserts both sides, so a rename on one side fails `nix flake check` instead of failing on an operator's machine or after the merge.

Failures in this repository tend to show up late and on someone else's hardware: an operator who has burned the medium and answered every prompt, or a disk that is already partitioned. Evaluation does not notice when two strings in different files drift apart, so the project pins each such coupling explicitly.

The live installer (issue #4) introduced the pattern:
- `installer-targets-declared-disk`: `--disk main` in the built script against `disko.devices.disk` in `modules/disk.nix`.
- `installer-flake-wiring`: the generated install-target flake names `nixosConfigurations`, this flake's source path and `.lib.installTargets`, and the script carries `--flake <generated flake>#x86_64-linux`.
- `installer-network-preflight-hosts`: the probed hosts in both the script and `README.md`. The two lists were once wrong together.
- `installer-key-rules-match-the-module`: the key shapes the installer restates from `keyPatterns`.
- `installer-injects-optional-identity`: the script's `jq` paths against the freeform `services.plexd.settings`, where a typo still evaluates.
- `installer-target-state-version`: the literal `system.stateVersion` against `lib.trivial.release`. It stays a literal, because a derived value would move on installed nodes too.
- `installer-medium-ships-the-script`: the script is in the medium's `systemPackages`, and the console help line names it.

The SSH takeover (issue #3) added:
- `takeover-docs-match-the-template`: `templates/node/flake.nix` must name `github:plexsphere/plexsphere-node`, `nixosModules.disk`, `nixosModules.node`, `./node.nix` and `hardware-configuration.nix`. `README.md` must carry the `nix flake init -t github:plexsphere/plexsphere-node#node` command and every flag of the nixos-anywhere command (`--flake .#node-x86_64 \`, `--generate-hardware-config nixos-generate-config ./hardware-configuration.nix`, `--build-on remote`, `--extra-files`, `--copy-host-keys`). A drift here would otherwise surface on a machine whose disk nixos-anywhere has already partitioned.

The published artifacts (issue #16) added:
- `published-files-match-the-docs`:
  - It asserts `installerSystems.x86_64-linux.config.image.filePath == "iso/plexsphere-node-installer-x86_64-linux.iso"`.
  - It greps `.github/workflows/check.yml` for the installer build step's `du -h "$out/iso/plexsphere-node-installer-x86_64-linux.iso"` line and for both `.github/scripts/publish.sh "$…"` lines.
  - It greps `README.md` for the two `curl -fLO https://get.plexsphere.com/node/…` lines and the `sha256sum -c` line of the ISO and of the qcow2.
  - `image-builder-settings` pins the qcow2 name on the module side.
  - The publish steps are skipped on pull requests. Without this check, a renamed ISO or a mistyped upload path would first show as a failed publish or a download answering 404 after the merge.

How such a check is written:
- Use `pkgs.runCommand` with `grep -q -F --`. Grep the **built** artifact (`${self.packages.x86_64-linux.plexsphere-install}/bin/…`) wherever the string is produced by interpolation, and `${./README.md}` for documentation.
- Guard the evaluated side with a Nix-level `assert` in front of the `runCommand`. For pure evaluations, use `passIf`.
- Prefer evaluating the real file over restating it. `takeoverHost` imports the template's own `flake.nix` and hands it `self` in place of its `github:plexsphere/plexsphere-node` input. The substituted string is then the one thing no evaluation covers, so grep it.
- Make each pattern unique to the copy it pins. The README passes `--flake .#node-x86_64` to both nixos-anywhere and `nixos-rebuild`, so the check greps `--flake .#node-x86_64 \` with the command's line continuation. A bare pattern would keep matching the `nixos-rebuild` line after the takeover command had drifted.
- Match a line whole (`grep -q -x -F --`) when one pinned line is a prefix of another in the same file. The `curl` line of a file is a prefix of the `curl` line of its checksum, so a substring match keeps passing after the first line is deleted.
- Pin the value the consumer actually uses, not an input to it. The installer job uploads the path given by `image.filePath`. That path combines the `image.baseName` set in `modules/installer.nix` with the extension `isoImage.compressImage` decides. An assert on `baseName` alone still passes with `compressImage = true`, which moves the ISO to `….iso.zst`.
- When the step that consumes a string never runs on a pull request, make a step that does run there name the exact same path, and grep that line too. The installer build step runs `du -h` on the exact ISO path rather than a glob, so a build that lands elsewhere fails on every pull request.
- Add the check in the same change that adds the second copy of the string, and say in its comment where the failure would otherwise surface.
- Break the property in a scratch copy and confirm the check fails before relying on it (see `review_patterns/check-passes-when-guarded-property-breaks.md`).
- `evalThrows` is built on `builtins.tryEval`, which catches `throw` and `assert` only. A missing attribute aborts the whole `nix flake check` instead of failing one check, so do not rely on `evalThrows` to detect a rename.
