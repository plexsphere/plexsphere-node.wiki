<!-- planwerk-agent: captured from plexsphere/plexsphere-node#2 -->

# plexd credentials never pass through the Nix configuration

**Summary**: The plexd bootstrap token and any other plexd secret reach a node as root-only files (`/etc/plexd/bootstrap-token`, or `PLEXD_BOOTSTRAP_TOKEN` in `/etc/plexd/environment`), delivered out of band by each provisioning path; `services.plexd.settings` is rendered into the world-readable Nix store and must carry no credentials.

`services.plexd.settings` is a freeform RFC 42 attrset, rendered with `pkgs.formats.yaml` to `/etc/plexd/config.yaml`. Its source is a store path that every local user can read. The module sets `mode = "0600"` on the `/etc` entry. That makes NixOS copy the file instead of symlinking it, which keeps `/etc/plexd` tidy, but it is not a confidentiality control: the same bytes stay readable at the store path. Review rejected an assertion that would refuse credential-shaped setting names, because it would also refuse `registration.token_file`, the documented way to point plexd at the credential.

The settings carry only non-secret values. The control-plane URL is preset as `api.base_url = lib.mkDefault "https://api.plexsphere.com"`, so any host-level value wins (`plexd-settings-override`).

The module never writes the token or `/etc/plexd/environment`. It only keeps `/etc/plexd` at `0750 root:root` through tmpfiles. New files there follow the writer's umask, so they must be written `0600 root:root`. Delivery per path:

- machine image: cloud-init `write_files`, or an SSH write after boot to keep the token out of the user-data
- SSH takeover: `nixos-anywhere --extra-files`
- live USB installer: a prompt on the console
- existing NixOS machine: the operator writes the file

The same rule covers other secrets added later. The console root password goes in through `plexsphere.node.hashedPasswordFile`, which takes a filesystem path and never a store path. Any new secret option must follow this shape: a path read at runtime or activation, not a value in the configuration.
