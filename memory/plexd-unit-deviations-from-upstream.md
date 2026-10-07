<!-- planwerk-agent: captured from plexsphere/plexsphere-node#2 -->

# plexd.service translates upstream's reference unit, with recorded deviations

**Summary**: `systemd.services.plexd` follows plexd's `deploy/systemd/plexd.service` key by key except for a fixed set of deliberate deviations (no start rate limit, `StateDirectory`/`RuntimeDirectory` instead of `ReadWritePaths`, `restartTriggers` on the rendered config, and a stricter sandbox), and a sync with upstream keeps them.

`modules/plexd.nix` carries over the reference unit's keys unchanged: `After`/`Wants` `network-online.target`; `ExecStart = plexd up --config /etc/plexd/config.yaml` from the Nix store; `Restart=always`; `RestartSec=5s`; `LimitNOFILE=65536`; `EnvironmentFile=-/etc/plexd/environment`; `AmbientCapabilities` and `CapabilityBoundingSet` both `CAP_NET_ADMIN CAP_NET_RAW`; `ProtectHome=true`.

Deviations, with their reasons:

- **No start rate limit.** `startLimitIntervalSec = 0` replaces upstream's `StartLimitBurst=5` / `StartLimitIntervalSec=60`. plexd is the node's only link to the control plane. If systemd parks it in `failed` after a burst of quick exits, the node drops off the mesh and nothing remains to recover it. This contradicts issue #2's acceptance criterion of "a start-limit of 5 per 60 s". The first rationale was that a node without plexd had no packet filter. It was rewritten once the host firewall stayed enabled (see `memory/host-firewall-stays-enabled.md`), and the setting was kept.
- **`StateDirectory = "plexd"` and `RuntimeDirectory = "plexd"`** replace `ReadWritePaths=/var/lib/plexd /var/run/plexd`, so systemd creates the directories instead of assuming they exist.
- **`restartTriggers = [ configFile ]`.** NixOS restarts a unit on `nixos-rebuild switch` only when the unit file changes, and `/etc/plexd/config.yaml` is not part of it. Without the trigger, a changed `services.plexd.settings` took effect only after a manual restart.
- **A stricter sandbox**: `ProtectSystem = "strict"` (upstream: `full`) plus masked paths, a syscall filter and address-family limits (see `memory/plexd-sandbox-masks-root-equivalent-paths.md`).
- **Ordering on `plexd-session-helper.socket`**: `after` and `wants`, added with plexd v0.8.0's session helper.

When plexd's reference unit changes, translate the new or changed keys into the module. Keep each deviation above until its reason no longer holds.
