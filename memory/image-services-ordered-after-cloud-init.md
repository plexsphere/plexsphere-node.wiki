<!-- planwerk-agent: captured from plexsphere/plexsphere-node#5 -->

# k3s and plexd on the machine image start after cloud-init, by ordering only

**Summary**: `modules/image.nix` adds `cloud-final.service` to `after` of `k3s` and `plexd`, so k3s registers its Node object under the host name cloud-init sets and plexd starts once `/etc/plexd/bootstrap-token` is written, and neither unit may `wants` or `requires` any `cloud-*` unit, because k3s and plexd must still come up when cloud-init fails or finds no datasource.

## Why the ordering

Both services would otherwise start at the same moment cloud-init does:

- k3s is `after = [ "firewall.service" "network-online.target" ]`.
- plexd is `after` `network-online.target`.
- cloud-init's units start at that same point, and nixpkgs orders nothing between them and these services.

`cloud-init.service` writes the host name, root's keys and the user-data's `write_files`, and `cloud-final.service` runs `runcmd`. Without the ordering, k3s can register its Node object under the host name from before cloud-init, and plexd can start before the token file exists.

## Why ordering only

`After=` orders a start without pulling the other unit in. If that unit failed or was never queued, it blocks nothing. A `Wants=` or `Requires=` would tie the node's two services to cloud-init succeeding. The comments in `modules/image.nix` and at `image-waits-for-cloud-init` give that reason as: "when no datasource is found, cloud-init.service fails, cloud-final.service never starts".

## What a boot without a datasource actually does

Booting the image in QEMU for PR #11 (cloud-init 25.2) without a seed and without the `ds=nocloud` serial showed a different path from the one the comments describe:

1. cloud-init did not fail. It probed network metadata services for about four minutes.
2. It fell back to `DataSourceNone`, and `cloud-final.service` ran.
3. k3s started after that, and plexd restarted on the missing token.

So a boot without a seed delays k3s and plexd by those minutes. The ordering-only rule still covers the failure the comments name, and any other failure of a cloud-init unit.

plexd starting without a token is not fatal. It exits with `no bootstrap token found` and restarts every 5 seconds with no start rate limit (see `memory/plexd-unit-deviations-from-upstream.md`). A token written over SSH after the boot is picked up on the next restart.

## Scope and rules

- The ordering lives only in `modules/image.nix`. Installed nodes and existing machines run no cloud-init, and `nixosModules.node` stays free of it.
- `image-waits-for-cloud-init` pins, on both architectures:
  - cloud-init and its networkd rendering are enabled, and `networking.useNetworkd` is on;
  - `cloud-final.service` is in `after` of both `k3s` and `plexd`;
  - no unit whose name starts with `cloud-` is in their `wants` or `requires`.
- A service added to the image later that consumes something cloud-init writes (the host name, root's keys, a `write_files` path, the network configuration) gets the same `after = [ "cloud-final.service" ]` and no dependency, and joins the check's unit list.
