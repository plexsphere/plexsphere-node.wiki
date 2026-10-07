<!-- planwerk-agent: captured from plexsphere/plexsphere-node#5 -->

# Hybrid BIOS/UEFI boot is an opt-in mode of the one shared disk layout

**Summary**: `plexsphere.disk.biosBoot` (default `false`, x86_64 only) adds a 1M EF02 partition to the shared disko layout and switches `modules/disk.nix` from systemd-boot to GRUB with `efiSupport` and `efiInstallAsRemovable`, so the machine image boots under SeaBIOS and under UEFI from the same layout installed nodes carry; only the x86_64 image turns it on, and `boot.loader.grub.devices` is left to disko.

## Why a mode, not a second layout

Most OpenStack clouds boot x86 images with SeaBIOS unless the image is registered with `hw_firmware_type=uefi`. `modules/disk.nix` installed systemd-boot, which boots from UEFI only. A separate layout for the image would drift from the one installed nodes carry, so issue #5 added an opt-in mode to the shared module instead.

## What the mode sets

- **BIOS boot partition.** A `boot` partition of type `EF02`, size `1M`, holds GRUB's i386-pc core image, because GPT leaves no gap behind the MBR for it. disko gives EF02 partitions priority, so it is created before the ESP.
- **GRUB.** `boot.loader.grub` gets `enable`, `efiSupport`, `efiInstallAsRemovable` and `configurationLimit = lib.mkDefault 5`.
  - The removable install puts `BOOTX64.EFI` at `EFI/BOOT`. UEFI firmware falls back to that path when NVRAM holds no boot entry, which is the state of every fresh cloud instance.
  - The limit covers the same ESP exhaustion the systemd-boot limit covers.
- **systemd-boot and EFI variables.** `boot.loader.systemd-boot.enable` and `boot.loader.efi.canTouchEfiVariables` become `lib.mkDefault (!cfg.biosBoot)`. nixpkgs' GRUB module asserts `efiInstallAsRemovable -> !canTouchEfiVariables`.

## Rules

- **Do not set `boot.loader.grub.devices` in `modules/disk.nix`.** disko adds the disk to it by itself for an EF02 partition (`lib/types/gpt.nix`). A second definition lists the disk twice, and `install-grub.pl` then runs `grub-install` twice on the same device. `disk-bios-boot-hybrid` pins exactly one entry.
- **The default stays `false`.**
  - Every machine installed by the live USB installer or the SSH takeover has the default layout, and its next rebuild applies whatever the default has become. A default that drifted toward GRUB would swap those machines' boot loader without anyone asking.
  - `disk-bios-boot-default-unchanged` pins the default: systemd-boot, no EF02 partition, no GRUB, EFI variable writes on.
  - Those machines are UEFI-only.
- **x86_64 only.**
  - aarch64 has no BIOS, and its GRUB package has no `i386-pc` target, so `install-grub.pl` dies at build time on a non-`nodev` device.
  - An assertion turns that build failure into an evaluation error that names the option (`disk-bios-boot-rejected-on-aarch64`).
  - The aarch64 image stays on systemd-boot.
- **The image sets the mode per architecture.** It sets `plexsphere.disk.biosBoot = pkgs.stdenv.hostPlatform.isx86_64`. It forces `boot.loader.efi.canTouchEfiVariables = false` on both architectures, because a cloud instance has no NVRAM entry to write and may not persist one. `image-boot-loader-per-architecture` pins both.

For PR #11 the built x86_64 image booted in QEMU under SeaBIOS. It also booted under OVMF, where the firmware loaded `EFI/BOOT` from the disk.
