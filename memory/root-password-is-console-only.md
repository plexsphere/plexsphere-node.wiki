<!-- planwerk-agent: captured from plexsphere/plexsphere-node#4 -->

# The root password is a console-only credential delivered as a file

**Summary**: `plexsphere.node.hashedPasswordFile` gives root an optional password that works only at the physical or serial console: it takes a path to a `mkpasswd` hash kept outside the Nix store, sshd keeps `PasswordAuthentication` and `KbdInteractiveAuthentication` off with `PermitRootLogin = "prohibit-password"`, and the password never replaces the mandatory SSH key.

Before issue #4, root had no password at all, so an SSH key was the only way into a node. That is no help when the network or k3s is what broke. The option adds a way in at the console and nowhere else.

Design points, all in `modules/node.nix`:

- **A path, not a hash.** nixpkgs reads `users.users.root.hashedPasswordFile` on every activation. A hash in the configuration (`hashedPassword`) would be copied into the world-readable store on every machine that evaluates it.
- **`mkIf`, not a plain assignment.** When the option is unset, the module defines nothing, so nixpkgs' `null` default stands and a host can set `users.users.root.hashedPasswordFile` itself without a collision.
- **The sshd posture is unchanged and the key assertion still holds.** A node with a password and no key still fails to evaluate.

Checks: `password-file-stays-console-only` pins all three sshd settings while the option is set. It also checks that `hashedPassword` stays `null` and that the default leaves `hashedPasswordFile` at `null`. `keyless-node-rejected` proves the password does not weaken the key requirement. The other provisioning paths inherit this module, so a relaxation would otherwise pass silently.

How the live USB installer delivers it: the prompt is optional and read twice with `IFS= read -rs`. `IFS=` matters because a password pasted with surrounding whitespace would otherwise be silently trimmed on both reads, so the two entries would still match. The plaintext is piped into `mkpasswd --method=yescrypt --stdin`, written under `umask 077` in a tmpfs work directory, and delivered with `--extra-files` to `/etc/plexsphere/root-password-hash`. The injected `--system-config` module only names that path.

Rules: do not turn on password or keyboard-interactive SSH to make this credential reachable remotely. Do not set `users.users.root.hashedPassword` in a shared module or a composition. Any new console credential follows the same file-path shape.
