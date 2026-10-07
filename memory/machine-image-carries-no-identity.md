<!-- planwerk-agent: captured from plexsphere/plexsphere-node#5 -->

# The machine image is one identity-free disk that cloud-init configures at first boot

**Summary**: `packages.<system>.image` is one qcow2 per architecture with no host name, root key, root password or bootstrap token; cloud-init supplies all four and the network at first boot, `modules/image.nix` stays unexported, and a node booted from the image is changed by replacing the instance, never by rebuilding it.

Issue #5 (PR #11) added the third provisioning path: a prebuilt disk image for OpenStack and for local QEMU. It composes `nixosModules.disk` and `nixosModules.node` like the other paths (see `memory/provisioning-paths-share-node-profile.md`), plus `modules/image.nix`.

## Why the image has no identity

Every instance booted from the image shares whatever the image carries. A host name would put all of them on one k3s Node object. A root key or password would let its holder into all of them. `image-carries-no-identity` pins this on both architectures: `networking.hostName == ""`, no root authorized keys, and both root password options `null`.

The node module allows this through two narrow openings, not through defaults:

- `plexsphere.node.hostName = ""` is set explicitly, and `networking.hostName` reads the empty string as "take the name from the network". The option itself keeps no default (see `memory/host-name-and-disk-device-have-no-default.md`).
- An empty `plexsphere.node.sshAuthorizedKeys` passes only when `services.cloud-init.enable` is set. Every entry the list does hold must still be a valid key (see `memory/ssh-keys-validated-by-wire-format.md`).

`plexsphere.disk.device` is a `/dev/disk/by-id/REPLACE-ME-…` placeholder. disko's builder installs onto `/dev/vda` and points GRUB at that disk, so the placeholder exists only in the evaluated configuration.

## Unexported, a package, replaced instead of rebuilt

`modules/image.nix` is local to `flake.nix` for the same reason as `modules/installer.nix`. Exported as a `nixosModules` entry, a host could import it, and that host would then hand its name and root keys to whatever datasource it finds.

The image is `packages.<system>.image` (`system.build.diskoImages`), never a `nixosConfigurations` entry (see `memory/no-nixosconfigurations-output.md`). A node booted from it has no host flake to rebuild from. To change such a node, boot a new instance from a new image.

## What the image does itself instead of leaving it to cloud-init

- **Root growth.** `boot.growPartition` and `fileSystems."/".autoResize` grow the root partition and its ext4 from the 4G image to the instance's volume (`image-grows-root`). This lives on the NixOS side so it also works when no datasource is found. cloud-init's own `growpart` module finds no resizer on this image and returns after a debug line, which is expected.
- **virtio drivers.** The `qemu-guest.nix` profile puts `virtio_blk`, `virtio_pci`, `virtio_scsi` and `virtio_net` into the initrd. nixpkgs' default initrd has none of them, so without the profile the image fails in stage 1 on every virtio hypervisor (`image-boots-on-virtio`).
- **Serial console.** The image adds `console=ttyS0` (`ttyAMA0` on aarch64) next to `tty1`. That is where `openstack console log show` and QEMU's `-serial` read from, and systemd spawns a login prompt there.
- **Network.**
  - `services.cloud-init.network.enable` lets cloud-init render the datasource's network configuration as networkd units.
  - `networking.useNetworkd` makes networkd the only backend, so dhcpcd does not compete with it.
  - The node module's `useDHCP` becomes `99-ethernet-default-dhcp.network`, which cloud-init's `10-cloud-init-*` files outrank by name. Static addresses from a datasource win, and without a datasource every Ethernet interface uses DHCP.
- **The `cloud-init` command.** `pkgs.cloud-init` is in `environment.systemPackages`. nixpkgs' cloud-init module runs the program from its units by store path only, so `cloud-init status --wait` (the README's first command after a boot) was `command not found` without it. `image-docs-match-the-module` asserts the package is there.
- **Boot loader.** Hybrid BIOS/UEFI GRUB on x86_64, systemd-boot on aarch64 (see `memory/bios-boot-opt-in-of-shared-disk-layout.md`).
- **Start order.** k3s and plexd wait for cloud-init (see `memory/image-services-ordered-after-cloud-init.md`).

## What the user-data has to supply

These facts come from booting the built image in QEMU for PR #11.

- **Host name.** It comes from the user-data `hostname` key or from the platform: OpenStack sends the server name, and a NoCloud `meta-data` carries `local-hostname`. A node that gets no name comes up as `nixos` and registers its k3s Node object under that name.
- **Root keys.** They come from the user-data or from the platform's keypair. The image has no root password, so an instance booted without any key cannot be entered at all. Replace it with an instance booted with keys.
- **NoCloud serial for local boots.** A local NoCloud boot needs the DMI serial `ds=nocloud`, set with `-smbios type=1,serial=ds=nocloud` for QEMU. nixpkgs' `cloud.cfg` sets no `datasource_list`, and cloud-init 25.2 runs NoCloud only when the kernel command line or the DMI serial names it. Without the serial, cloud-init probes network metadata services for about four minutes and then falls back to no datasource.
- **Bootstrap token.**
  - It goes in through `write_files` to `/etc/plexd/bootstrap-token` with mode `0600`.
  - To keep it out of the user-data, write it over SSH after the boot instead. On OpenStack the metadata service serves the user-data to every process on the instance, pods included, for the instance's lifetime (see `memory/plexd-credentials-delivered-out-of-band.md`).
  - plexd's own metadata provider (`registration.use_metadata`) is not used. plexd v0.7.0 fetches `{base_url}/plexd/bootstrap-token` from the IMDS, a path the Nova metadata API does not serve.
- **Registration variables.**
  - `/etc/plexd/environment` carries `PLEXD_PROJECT_ID` and `PLEXD_RESOURCE_HANDLE`. plexd v0.7.0 refused a fresh registration without them (`project_id is required`, `resource_handle is required`) and restarted forever.
  - The issue did not list them. PR #11 added them to the README's user-data, and `image-docs-match-the-module` pins both names.
  - At HEAD the live USB installer neither asks for them nor documents them, and neither does the SSH takeover. PR #11 recorded this gap and left it open.
  - `PLEXD_API` in the same file overrides `api.base_url`, because plexd ranks environment variables above its YAML file. A different control plane therefore needs no rebuilt image.

## Building

- **KVM requirement.** disko's image builder runs `nixos-install` inside a QEMU VM (`vmTools.runInLinuxVM`), so the derivation requires the `kvm` system feature. It needs a Linux builder of the image's architecture with `/dev/kvm`, and a macOS machine cannot build it without one.
- **Output.** The builder writes a raw disk. `extraPostVM` converts it to a compressed qcow2 and deletes the raw file, so the output holds exactly one file: `plexsphere-node-image-<system>.qcow2`.
- **Builder name.** `disko.imageBuilder.name` is set explicitly. Its default, `"${networking.hostName}-disko-images"`, would start with `-` under the empty host name.
- **Builder memory.** `disko.memSize = 2048` replaces disko's 1024 MiB default, which disko's own documentation names as the first value to raise.
- **CI.** The `image` job installs a udev rule that makes `/dev/kvm` world-writable before Nix is installed, because the sandboxed build user is not in the `kvm` group. The job builds the x86_64 image and only evaluates the aarch64 one.
- `image-builder-settings` pins these values.
