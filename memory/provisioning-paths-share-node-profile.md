<!-- planwerk-agent: captured from plexsphere/plexsphere-node#2 -->

# All provisioning paths compose the same node profile

**Summary**: Every provisioning path (machine image, SSH takeover, live USB installer, existing NixOS machine) builds on one shared base configuration that describes the complete node target state, and a path adds only what its platform requires.

The first README set this goal: all three provisioning paths "build on a shared base configuration", a Nix flake describing the complete node target state, and applying that configuration directly converts an existing NixOS machine into a Plexsphere node. The target state it names is k3s enabled by default, plexd as a host systemd service, a declarative disk layout, initial network configuration, and host identity (host name, SSH keys), on both x86_64 and aarch64.

At HEAD the flake still follows this. `nixosModules.node` (`modules/node.nix`) holds the target state: k3s as a server, plexd, the firewall, root SSH keys and the host name options. `nixosModules.disk` adds the declarative disk layout and boot loader. The machine image, the live USB installer's install targets and the SSH takeover template in `templates/node` each compose these two modules and add only their own path's concerns. An existing NixOS machine imports `nixosModules.node` alone, so its own disk layout stays untouched. Packages, install targets, installer media and images are generated for `x86_64-linux` and `aarch64-linux`.

Issue #2 made the split into two modules, rather than one module with a disk toggle, a binding decision. The rules that keep `nixosModules.node` safe on an existing machine:

- It defines no `disko.*` options, no `fileSystems` entries and no boot loader. The boot loader (systemd-boot from UEFI by default, hybrid GRUB with `plexsphere.disk.biosBoot`) lives in `modules/disk.nix` for exactly this reason, so an existing machine keeps its own.
- No shared module sets `system.stateVersion`, because an existing machine carries its own. Only concrete compositions set it: the example module, the install targets and the machine image in `flake.nix`, and the takeover template's `node.nix`.
- `nixosModules.disk` imports `disko.nixosModules.disko` itself, so a consumer needs no disko input of its own.
