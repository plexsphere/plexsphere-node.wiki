<!-- planwerk-agent: captured from plexsphere/plexsphere-node#14 -->

# services.plexd.sessionSigningPublicKey fails evaluation on any shape plexd would refuse

**Summary**: `services.plexd.sessionSigningPublicKey` is typed `nullOr (strMatching "[A-Za-z0-9+/]{43}=")`, the standard-base64 form of 32 bytes. plexd refuses to start on a malformed `tunnel.session_signing_public_key`, even with tunneling disabled, and then restarts forever with the node off the mesh, so a mistyped key has to fail evaluation instead.

plexd checks `session_signing_public_key` at startup, whatever `tunnel.enabled` says. The unit has no start rate limit (see `memory/plexd-unit-deviations-from-upstream.md`), so a bad key keeps plexd in a restart loop. plexd is the node's only link to the control plane, so the node drops off the mesh and nothing remains to fix it remotely.

The type matches the one shape plexd accepts: 43 base64 alphabet characters followed by one `=`, with nothing before or after. It rejects every value plexd refuses: an unpadded key, a key in the URL-safe alphabet, and the hex form that keys are also commonly written in. It is deliberately stricter than plexd in two places:

- `""` is rejected, although plexd reads it as unset. `null` is how to leave the key unset.
- A trailing newline is rejected, although plexd trims it. A key read from a file goes through `lib.trim`.

A mistyped key fails with ``is not of type `null or string matching the pattern [A-Za-z0-9+/]{43}='``.

## How it renders

- The `lib.mkIf (cfg.sessionSigningPublicKey != null)` wraps the whole attribute set in the module's `lib.mkMerge` list, not just the value. Pushed down to the leaf, the condition would still leave an empty `tunnel: {}` in the rendered `/etc/plexd/config.yaml` of every node that sets no key. Because of `restartTriggers`, that would also change and restart plexd on every existing node.
- If a host sets the option and `services.plexd.settings.tunnel.session_signing_public_key` to different values, evaluation fails with `has conflicting definition values`, because both are plain string definitions. Neither value wins silently.

`plexd-session-signing-key-option` pins:

- the rendered value;
- the absent `tunnel` block when no key is set;
- the five rejected shapes;
- the conflict.

Its key is a throwaway generated for this repository.

This follows the same rule as `memory/ssh-keys-validated-by-wire-format.md`. When the consumer of a value reacts to a malformed form by locking the node out or dropping it off the mesh, the value is validated at evaluation, against exactly the shape the consumer accepts.
