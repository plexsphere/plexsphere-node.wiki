<!-- planwerk-agent: captured from plexsphere/plexsphere-node#9 -->

# The NixOS host firewall stays enabled next to plexd

**Summary**: The node profile keeps `networking.firewall` at its enabled default, because plexd's nftables table hooks `forward` only and is not a host packet filter; the profile opens plexd's WireGuard port on all interfaces, plexd's session range TCP 32768-60999 on the WireGuard interface only, and the apiserver and kubelet ports on the CNI devices.

Issue #2 recorded a binding author decision to set `networking.firewall.enable = lib.mkDefault false`. The reasoning was that plexd's nftables policy enforcement would be the single rule manager, and two managers on one netfilter would interleave unpredictably.

Review of PR #6 reversed that decision. plexd's source (`internal/policy/nftables_linux.go`) and its nftables reference show that its `plexd` table has one base chain on the forward hook with `policy accept`. It enforces mesh peer policy on packets routed between peers and never filters traffic addressed to the host. With the host firewall off, k3s' `6443/tcp`, `10250/tcp` and `8472/udp` would be open to every attached network, whether plexd was running or not. plexd's own OpenWRT notes also expect the host firewall (fw4) to stay up next to it. The PR listed this as the change that needed the owner's sign-off, and it merged.

What `modules/node.nix` and `modules/plexd.nix` open:

| Port | Interface | Why |
|---|---|---|
| WireGuard UDP, `services.plexd.settings.wireguard.listen_port` (default `51820`) | all | Peers handshake in. The port is authenticated and does not answer unauthenticated probes. |
| `32768-60999/tcp` | the WireGuard interface (`services.plexd.settings.wireguard.interface_name`, default `plexd0`) | plexd remote session listeners |
| `6443/tcp`, `10250/tcp` | `cni0`, `flannel.1` | Pod traffic to the apiserver and kubelet arrives on the input hook. |

## The session range on the mesh interface

From v0.7.0, plexd provisions remote sessions from the reconciliation pull. It binds each session's listener to the node's mesh IP on a port the kernel picks. With only the WireGuard port open, the host firewall dropped every connection to those listeners (PR #10). The port is not known in advance, so the module opens the kernel's whole default ephemeral range (`net.ipv4.ip_local_port_range`, 32768-60999).

How the rule is scoped:

- **Interface.** The rule lives under `networking.firewall.interfaces.<interface_name>` and follows `wireguard.interface_name`. plexd's forward-hook chain never filters traffic addressed to the host, so this rule is the only thing that keeps the range off every other network.
- **Not trusted.** The WireGuard interface is not added to `trustedInterfaces`, which would give every mesh peer every port.
- **No condition on `tunnel.enabled`.** plexd turns tunneling back on unless `max_sessions` is also set, so a condition would disagree with what the binary does.

The README ("Firewall") states the exposure this accepts:

- Every mesh peer can reach the range.
- A tcp session's forward is unauthenticated, so the first peer to connect takes it.
- An ssh session's listener takes the session token as its password.
- Any other service listening on an ephemeral port on the mesh IP or on `0.0.0.0` answers every peer.
- A host that changes `ip_local_port_range` has to open its own range.

plexd's health endpoints (`/healthz`, `/readyz`, added in v0.7.0) listen on `127.0.0.1:9101` by default and are deliberately not opened.

## Rejected alternatives

- **Marking the CNI devices as `trustedInterfaces`.** A trusted interface accepts every port. That would hand sshd and anything bound to `0.0.0.0` to every pod, and to anyone who can reach Flannel's unauthenticated VXLAN port with a frame whose inner destination is the node.
- **A fail-closed bootstrap table with `policy drop`.** Base chains on the same hook combine as an AND, so a second chain would permanently cap plexd's accepts and the cluster ports.
- **A conditional handover** (`firewall.enable = mkDefault (!services.plexd.enable)` plus an assertion). The first review round built it. It was removed once the premise that plexd filters host traffic turned out to be false.

## Consequences

- **Multi-node is closed by default.** A joining node needs `6443/tcp`, `10250/tcp` and `8472/udp` opened on the interface facing it (README, "Firewall"). `8472/udp` must never face an untrusted network: Flannel VXLAN is unauthenticated, and injected frames bypass every NetworkPolicy.
- **Pods reach only `6443` and `10250` on the host.** That is stricter than k3s' own guidance to trust the pod and service CIDRs, so a workload that needs another host port must open it explicitly.
- **Listening plexd features need their own ports.** Relay, user access and site-to-site are off by default, and each needs its port opened when enabled.
- **Checks in `flake.nix` pin the posture:**
  - `host-firewall-enabled`: the firewall is enabled, the CNI devices are untrusted and carry exactly `[ 6443 10250 ]` TCP and no UDP, and the cluster ports are closed everywhere else.
  - `plexd-wireguard-port-open`: the WireGuard port follows `listen_port`.
  - `plexd-session-ports-open`: the session range is open on `plexd0`, is not among the global `allowedTCPPortRanges`, and `plexd0` is not trusted. With the interface renamed to `mesh0`, the range moves to `mesh0` and `plexd0` stays closed.
