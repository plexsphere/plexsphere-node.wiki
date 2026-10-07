<!-- planwerk-agent: captured from plexsphere/plexsphere-node#4 -->

# Host name and disk device have no default

**Summary**: `plexsphere.node.hostName` and `plexsphere.disk.device` deliberately have no default, so every host must name both: a shared host name makes k3s nodes collide on one Node object, and a default disk turns the unconfigured path into the destructive one; paths that pick the disk interactively accept it only as a hardware `/dev/disk/by-id` alias.

Issue #2 specified `hostName = "plexsphere-node"` and `device = "/dev/sda"`. Review removed both defaults:

- **Host name.** k3s derives the Kubernetes node name from the host name. Two nodes left at a shared default contend for the same Node object. The option is unique per cluster, like `sshAuthorizedKeys`, which every host must also supply.
- **Disk device.** Applying the disko layout rewrites the partition table and destroys all data on the device, so the target must be named per host. Kernel names such as `/dev/sda` follow probe order and can name a different physical disk between boots, or after the kexec of the SSH takeover. The option description steers toward `/dev/disk/by-id` or `/dev/disk/by-path`. Review declined to add an assertion requiring a `/dev/disk/by-` prefix, because at the time it would have forbidden the `/dev/vda` the machine-image path needed. The module enforces presence only.

Where a path sets these values on purpose:

- The machine image sets `plexsphere.node.hostName = ""` so cloud-init names each instance at first boot (`image-carries-no-identity`). Its disk device is a `REPLACE-ME` placeholder that the image builder substitutes.
- The live installer's targets set `plexsphere.disk.device` with `lib.mkDefault` to a `REPLACE-ME` placeholder. disko-install reads the disk before it applies the `--system-config` module, and that module is parsed from JSON, so it cannot use `mkForce`. Its plain definition must win over a `mkDefault`. The host name stays unset, so a target throws until the installer injects one.
- The takeover template's `node.nix` ships `plex-node-01` and `/dev/disk/by-id/REPLACE-ME` for the operator to edit.

Where an operator picks the disk, the path enforces more than the module:

- `plexsphere-install` resolves the answer to an alias whose prefix names the hardware: `ata-`, `nvme-`, `scsi-`, `usb-`, `virtio-` or `mmc-`. It falls back to `wwn-`, which is stable but does not say which disk it is.
- Content-derived aliases (`lvm-pv-uuid-`, `md-`, `dm-`) are never taken. They name the data the install destroys, udev removes them when the destroy phase wipes the signature, and `lvm-pv-uuid-` sorts ahead of `nvme-`, `scsi-`, `usb-` and `virtio-` in glob order.
- A disk with no such alias is refused. The issue planned to warn and continue with the kernel name, but review changed that: the prompts take minutes, and a re-enumeration in that window would aim the wipe at another disk, including the live medium. A virtual disk needs a serial to get an alias.
- The live medium (mounted at `/iso`) is left out of the candidate list. The resolved alias is checked against it again, because the listing was built under the old kernel names.
- The host name must match `^[a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?$`, so it survives as a DNS label.

Any new placeholder must not resolve to a real disk, and a new path must never give either option a real shared value. The `hostname-required` and `disk-device-required` checks in `flake.nix` fail if a default comes back.
