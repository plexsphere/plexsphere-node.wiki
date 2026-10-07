<!-- planwerk-agent: captured from plexsphere/plexsphere-node#4 -->

# The live USB installer is one generic ISO that downloads the node during the install

**Summary**: The live USB installer ships one identity-free ISO per architecture: `plexsphere-install` collects the node's identity on the console, and `disko-install` downloads the node closure and the pinned flake inputs while the install runs, so a target machine needs network access to `cache.nixos.org`, `api.github.com` and `codeload.github.com` and an offline install is not supported.

Issue #4 settled this on 2026-07-24. The image is not built per node. An offline image carrying a prebuilt node closure was considered and rejected. A generic image means no per-node artifact has to be built, stored or kept in sync, and one stick serves every machine. The cost is a network requirement at install time.

## Identity is collected on the console

`plexsphere-install` asks for the disk, host name, root SSH keys, an optional root password, an optional plexd bootstrap token and an optional control-plane URL. It hands the non-secret answers to `disko-install --system-config` as a JSON module built with `jq`, so quoting is jq's job. Secrets go as `--extra-files` instead, because `--system-config` values end up in the world-readable store (see `memory/plexd-credentials-delivered-out-of-band.md` and `memory/root-password-is-console-only.md`).

SSH keys are fetched, never typed. A 68-character paste at a console is the most likely way to get a node nobody can log into.
- The prompt takes a GitHub username, which expands to `https://github.com/<user>.keys`, or a full `https://` URL.
- `curl` pins HTTPS on the first hop and on every redirect (`--proto '=https' --proto-redir '=https'`). The body is capped at 64 KiB, because the file sits on the tmpfs the install also needs.
- One invalid line rejects the whole response. The installer does not install the subset that parsed.
- The fingerprints, along with the URL the bytes actually came from, are shown and confirmed with a typed `yes`.
- The key rules restate the module's own rules (see `memory/ssh-keys-validated-by-wire-format.md`).

## What the network requirement is made of

- `cache.nixos.org` serves the node closure.
- `api.github.com`, which redirects to `codeload.github.com`, serves the source of `nixpkgs` and `disko`. The generated install-target flake resolves this repository's committed `flake.lock` on the target machine, and no part of the ISO carries those two source trees. Both revisions are pinned, so nix resolves no ref and never contacts `github.com` itself. An earlier version of the probe and the README both named `github.com`, and both were wrong together.

The script probes all three hosts before the first prompt. The `installer-network-preflight-hosts` check pins the host list in both the built script and the README. `PLEXSPHERE_INSTALL_SKIP_NETWORK_CHECK=1` skips only the probe, for networks that serve the three hosts through their own infrastructure. It must be passed as `sudo PLEXSPHERE_INSTALL_SKIP_NETWORK_CHECK=1 plexsphere-install`, because sudo resets the environment.

A failed download or evaluation is recoverable. `disko-install` builds the toplevel, the closure info and the disko script before it runs the partitioning script, so it aborts with `Failed to build NixOS configuration` while the disk is still untouched.

## RAM floor

The medium's writable Nix store is a tmpfs with no `size=`, so it is capped at half the RAM. The whole node closure is realised there before it is copied to disk. The README states twice the closure plus 1 GiB as the minimum: 2 × 1.8 GiB + 1 GiB = 4.6 GiB, measured on the aarch64 target with `nix path-info -Sh`. Redo the arithmetic when the closure grows.

## The generated flake, and why the ISO is built from HEAD

`packages/install-target-flake.nix` is a one-line flake that re-exports `lib.installTargets` as `nixosConfigurations` for `disko-install`. Its shape is load-bearing:
- **No inputs.** It is evaluated from a read-only store path, and `disko-install` passes `--option no-write-lock-file true`. An input that needed locking would need a `flake.lock` that cannot be written. Whether that aborts or only warns depends on the nix version (nix 2.35 only warns). With no inputs, the question never comes up.
- **`flakeSource = self` is interpolated**, so this repository's source becomes part of the ISO closure and is not fetched during the install.

The consequence: the ISO carries the checkout exactly as it was built, untracked files included, in a world-readable store. That store ends up on every node installed from the ISO. Build with `nix build "git+file://$PWD?ref=HEAD#packages.x86_64-linux.installer-iso"`. CI's `installer` job builds the x86_64 ISO from a clean checkout and prints its size. The aarch64 ISO is only evaluated in CI, because building it needs an aarch64 builder.
