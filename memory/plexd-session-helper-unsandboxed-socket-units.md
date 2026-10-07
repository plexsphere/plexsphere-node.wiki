<!-- planwerk-agent: captured from plexsphere/plexsphere-node#14 -->

# plexd's session helper runs as unsandboxed, socket-activated root units beside plexd's sandbox

**Summary**: `modules/plexd.nix` declares `plexd-session-helper.socket` (`Accept=yes`, `0600 root:root`) and an unsandboxed `plexd-session-helper@.service` that mirror plexd's own `deploy/systemd` units, makes plexd's unit `wants` and order `after` the socket, exempts helper instances from restarts on switch, and serves sessions without relaxing plexd's own sandbox.

## Why the units exist

From v0.8.0, plexd serves mediated ssh sessions (`plexctl ssh`, the Console terminal), but it starts no shell itself. It passes each shell or command over `/run/plexd-session-helper.sock` to a root session helper. When that socket is not listening, plexd runs the helper as its own child, inside its own sandbox, and only logs `plexd-session-helper.socket is not listening; ssh sessions run inside plexd's own sandbox and cannot switch users`. This module limits plexd to `CAP_NET_ADMIN CAP_NET_RAW` and hides `/home`. That child cannot become the login user, so every session fails with "operation not permitted".

plexd's own installer writes both helper units on the hosts it sets up. This module defines plexd's unit itself, so it has to declare the helper units as well (issue #14, PR #15).

## The units were missing; the sandbox was fine

The fix gives the helper its own unit and leaves plexd's sandbox unchanged. That sandbox is stricter than upstream's, and v0.8.0 does not need any of it loosened:

- plexd reaches the helper with `connect()` on an `AF_UNIX` socket. `RestrictAddressFamilies` allows that family, and `connect()` works on a read-only mount.
- `/run/plexd-session-helper.sock` is under no `InaccessiblePaths` entry. A mask there would not fail visibly. plexd would fall back to the child inside its sandbox, and the only trace would be plexd's warning in the journal.
- The ssh listener opens `/dev/ptmx` and `/dev/pts/N`, which `PrivateDevices=true` keeps, and passes the descriptors to the helper with `SCM_RIGHTS`.

## How the units are shaped

Both units translate plexd's `deploy/systemd/plexd-session-helper.socket` and `deploy/systemd/plexd-session-helper@.service` at v0.8.0: one instance per accepted connection, `MaxConnections = 512`, `TriggerLimitIntervalSec = 0`, `CollectMode = "inactive-or-failed"`, `KillMode = "control-group"`, and output to the journal. The choices specific to NixOS are:

- **No sandbox on the helper.** The helper exists to run as unconfined root, switch to the login user and reach that user's home. What guards it is the token check: it verifies every session token again, against a key plexd cannot write (see `memory/session-trust-anchor-out-of-plexd-reach.md`). No directive from plexd's unit except `Type` and `ExecStart` may appear on the helper. That covers sandbox directives and restart policy alike.
- **`restartIfChanged = false`.** Each instance holds one accepted connection, and a restarted instance cannot get that connection back. A restart during `nixos-rebuild switch` could only kill the running shell. The next connection starts an instance of the new unit anyway.
- **plexd `wants` the socket and starts `after` it.** The machine image's `after = [ "cloud-final.service" ]` merges into the same list.
- **No `Also=` line and no `systemctl enable` step.** NixOS enables units through `wantedBy` symlinks. `wantedBy = [ "sockets.target" ]` starts the socket at boot, and plexd's `Wants=` also pulls it in.
- **`--config /etc/plexd/config.yaml`** in the helper's `ExecStart` also sets where the helper writes its pinned key: next to the config file.

## Checks

- `plexd-session-helper-units` pins:
  - the socket's path, `sockets.target`, `Accept`, mode and owner;
  - the helper's `ExecStart` and `restartIfChanged`, and the absence of every plexd directive on the helper;
  - plexd's `wants` and `after`, and the absence of the socket path from `InaccessiblePaths`.
- `plexd-package-has-session-helper` runs the pinned binary's `plexd session-helper --help`. Nothing else ties the helper's `ExecStart` to the binary the package pins. A release without the subcommand, such as v0.7.0, answers `unknown command "session-helper"` and exits 1.

When plexd's helper units change upstream, translate the new keys into the module and keep the choices above.

## Not verified by CI

Every check evaluates the units, and none boots them. CI's `check` job has no `/dev/kvm`, and a session needs a control plane to sign its token, so no NixOS VM test runs a session. Issue #14 has two booted-node criteria, to be run by hand on a KVM host:

- the socket is `active` at `srw------- root`;
- on an unregistered node, the helper refuses with `session helper: node is not registered; no signing key to pin`.

PR #15 records both as not verified.
