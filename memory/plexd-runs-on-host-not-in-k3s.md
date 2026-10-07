<!-- planwerk-agent: captured from plexsphere/plexsphere-node#1 -->

# plexd runs as a host systemd service, not a k3s workload

**Summary**: plexd runs as a systemd service directly on the NixOS host and never as a workload inside the node's k3s cluster, so the node joins and stays on the Plexsphere control plane independently of the Kubernetes layer.

The project fixed this as part of every node's target state from the start: each finished node runs k3s by default, and runs plexd as a systemd service on the host so that the node joins the Plexsphere control plane independently of the Kubernetes layer. The README still lists plexd "as a systemd service on the host (not a k3s workload)".

plexd connects the node to the control plane and its WireGuard mesh, and that link is how an operator reaches and repairs a node. As a pod, plexd would depend on the API server, the kubelet, the CNI and the container runtime all starting cleanly. A failed k3s upgrade, a broken datastore or a host with k3s switched off would then drop the node off the mesh along with the cluster. On the host, plexd needs only the network.

At HEAD the code follows this:

- `modules/plexd.nix` defines `systemd.services.plexd`, wanted by `multi-user.target` and ordered only after `network-online.target` and `plexd-session-helper.socket`. It has no `after`, `wants` or `requires` on `k3s.service`. Keep it that way, so a k3s failure never holds plexd back.
- `nixosModules.node` enables `services.k3s` and `services.plexd` separately, each with `lib.mkDefault true`. plexd's unit does not need k3s to be enabled or running.
- The unit sets `startLimitIntervalSec = 0` for the same reason: plexd is the node's only link to the control plane, and a unit parked in "failed" would leave nothing to recover the node (see [[plexd-unit-deviations-from-upstream]]).
- On the machine image, `modules/image.nix` orders both k3s and plexd after `cloud-final.service` and does not order plexd after k3s (see [[image-services-ordered-after-cloud-init]]).
- Nothing in the repository ships plexd as a pod, DaemonSet or Helm chart.

Running on the host as UID 0 puts the k3s CA, the join token and the containerd socket within plexd's reach, which is why its sandbox masks them (see [[plexd-sandbox-masks-root-equivalent-paths]]). The binary it runs is the upstream release, not a source build (see [[plexd-from-pinned-release-binary]]).
