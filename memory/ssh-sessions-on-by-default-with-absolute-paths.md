<!-- planwerk-agent: captured from plexsphere/plexsphere-node#14 -->

# Mediated ssh sessions stay on by default, and session commands use absolute paths

**Summary**: Nodes keep plexd's default of serving ssh sessions, which log in as root behind a Domain-signed token; an operator refuses them with `services.plexd.settings.tunnel.ssh_sessions_enabled = false`. A command run through a session names its program by absolute path, because the helper's FHS-only `PATH` is empty on NixOS and this repository adds no workaround for it.

## On by default

Issue #14 decided that sessions stay on, as they are in plexd. Root is the only account on a node (see `memory/ssh-keys-validated-by-wire-format.md`), so every session is a root shell, gated by the session token the Domain signed. An operator who does not want sessions sets `services.plexd.settings.tunnel.ssh_sessions_enabled = false;`. That refuses ssh sessions while tcp sessions keep working. Making sessions opt-in was rejected.

## Absolute paths for `exec`

plexd's helper starts `<shell> -c <command>` with exactly these variables: `HOME`, `USER`, `LOGNAME`, `SHELL`, and `PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin`. On a node:

- root's shell is `/run/current-system/sw/bin/bash` (nixpkgs' `users.defaultUserShell`);
- NixOS puts nothing in those `PATH` directories except `/bin/sh`;
- `bash -c` reads no startup file.

So an `exec` of `uptime` exits 127 with `command not found`. Interactive `shell` sessions are login shells: they read `/etc/profile` and get NixOS's normal `PATH`.

The rule, stated in the README's "Mediated ssh sessions" section: an `exec` command, and every entry of a token's `allowed_commands`, names its program by absolute path, for example `/run/current-system/sw/bin/uptime`.

A workaround in this repository, such as a `/usr/local/bin` symlink farm, was rejected. The fix belongs in plexd's helper, where the `PATH` is set (plexsphere/plexd `internal/tunnel/session_helper_server_linux.go`).

## Other limits operators see

Sessions open no PAM session and leave no utmp or lastlog record, because plexd links no libpam. The helper logs to `journalctl -u 'plexd-session-helper@*'`.
