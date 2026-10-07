<!-- planwerk-agent: captured from plexsphere/plexsphere-node#14 -->

# plexd runs as root inside a sandbox that masks k3s secrets and root-equivalent sockets

**Summary**: `plexd.service` runs as UID 0 with only `CAP_NET_ADMIN` and `CAP_NET_RAW`, and every k3s state directory and every socket that hands out unsandboxed root must be listed in its `InaccessiblePaths`, because neither the read-only remount nor the dropped capabilities stop a UID-0 process from reading 0600 files or connecting to a socket. The one deliberate exception is `/run/plexd-session-helper.sock`, whose helper checks every session token against a signing key plexd cannot write.

plexd is a third-party, network-facing parser on every node. It runs as root, with no dedicated `User=`, because it reads the root-only bootstrap token and drives nftables over netlink. The sandbox is what keeps a compromise of plexd away from the k3s cluster CA private key, the join token, the Secret encryption key and the admin kubeconfig.

Two review rounds of PR #6 found the sandbox weaker than its comment claimed:

1. `ProtectSystem` only makes the hierarchy read-only. A UID-0 process matches the owner class on k3s' 0600/0700 files, so dropping `DAC_OVERRIDE` does not stop a read. The fix was to mask `/var/lib/rancher`, `/etc/rancher` and `/var/lib/kubelet`.
2. The kernel rejects writes on a read-only mount only for regular files, directories and symlinks, so `connect()` on an `AF_UNIX` socket still succeeds, and `AF_UNIX` is allowed. Through systemd's private socket, `StartTransientUnit` spawns a fresh root unit with none of the sandbox. Through containerd's socket, a container with `/` bind-mounted reads the masked paths straight off the host. The fix was to mask `/run/systemd/private`, `/run/k3s`, `/run/containerd` and `/run/dbus`.

The rest of the hardening goes beyond upstream's reference unit:

- `ProtectSystem = "strict"` (upstream: `full`), `ProtectProc = "invisible"` and `PrivateDevices`;
- `NoNewPrivileges`, `ProtectClock`, `ProtectKernelLogs`, `ProtectKernelModules`, `ProtectControlGroups`, `RestrictNamespaces`, `RestrictSUIDSGID` and `LockPersonality`;
- `SystemCallFilter = [ "@system-service" "~@obsolete" ]`;
- `RestrictAddressFamilies` limited to `AF_UNIX`, `AF_INET`, `AF_INET6` and `AF_NETLINK`.

`PrivateDevices` is safe for two reasons:

- plexd drives kernel WireGuard through `wgctrl` and netlink and never opens `/dev/net/tun`. v0.8.0's wireguard-go backend is created only on macOS and Windows.
- From v0.8.0, the ssh listener opens `/dev/ptmx` and `/dev/pts/N`, which `PrivateDevices` keeps (systemd.exec(5)).

`ProcSubset = "pid"` was rejected: it hides `/proc/sys` from a network agent and gains nothing against the assets above.

Rules for later changes:

- A new component that keeps root-equivalent state or a root-equivalent socket on the node gets an `InaccessiblePaths` entry. `plexd-sandbox-masks-root-paths` pins the current list.
- `CAP_NET_ADMIN` and `AF_NETLINK` must stay. plexd probes the nftables backend before it registers, and exits if the probe is refused (`plexd-sandbox-grants-net-admin`).
- `/run/plexd-session-helper.sock` must stay reachable. It hands out unsandboxed root by design, but only to a launch whose session token verifies against a key plexd cannot write. Masking the path does not fail visibly: plexd falls back to a helper inside its own sandbox, where no shell can switch users. `plexd-session-helper-units` fails on such a mask. See `memory/plexd-session-helper-unsandboxed-socket-units.md`.
- `/etc` stays read-only to plexd: no `ReadWritePaths` and no `ConfigurationDirectory`, because the session helper's trust anchor lives in `/etc/plexd`. `plexd-session-anchor-read-only` pins this; see `memory/session-trust-anchor-out-of-plexd-reach.md`.

Nothing in the repository tests the sandbox against a running plexd: every check evaluates the unit, and none boots it. The PR #6 review flagged this as an open gap, since a directive such as `SystemCallFilter` or `ProtectKernelModules` can only be proven harmless to plexd at runtime.
