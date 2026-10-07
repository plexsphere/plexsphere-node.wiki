<!-- planwerk-agent: captured from plexsphere/plexsphere-node#2 -->

# Review Pattern: Security Control Weaker Than Its Stated Guarantee

**Review-Area**: security
**Detection-Hint**: A comment, option description or commit message that claims a protection ("keeps X private", "rejects malformed keys", "only the release pipeline", "plexd filters the node") next to the mechanism meant to deliver it: file modes on generated or store-backed files, systemd sandbox directives (`ProtectSystem`, `ReadOnlyPaths`, dropped capabilities), firewall `trustedInterfaces` or a firewall disabled in favour of another component, regex validation of keys or identities, signature-identity regexps, at-rest encryption flags
**Severity**: WARNING
**Category**: security
**Applies-When**: A change adds or edits hardening, input validation, signature verification, packet filtering or encryption, and states what it protects against
**Sources**: plexsphere/plexsphere-node#2, plexsphere/plexsphere-node#6

## What to check

- Name the concrete attacker action the control is meant to stop. Then trace what the mechanism actually checks for that action. Do not accept the directive's name as proof. Cases this repository hit:
  - `mode = "0600"` on an `environment.etc` entry whose source is a world-readable Nix store path. The copy is private, and the original is not.
  - `ProtectSystem` read-only remounts against a UID-0 process. They do not stop reads of 0600 files the process owns, and they do not stop `connect()` on `AF_UNIX` sockets, because the kernel rejects writes only for regular files, directories and symlinks.
  - `networking.firewall.trustedInterfaces`, which accepts every port, not just the ports the traffic needs.
  - Turning off the host firewall because another component "manages nftables", without checking which hook that component's chain uses (plexd's hooks `forward` only).
  - SSH key validation by non-emptiness or by character set, which a truncated paste or a label/blob type mismatch still passes.
  - `cosign verify-blob --certificate-identity-regexp` anchored on the repository only, which accepts any workflow on any ref, pull requests included.
  - Encryption at rest whose key sits on the same filesystem as the data.
- Exercise the control with the negative case its claim says it rejects: a truncated key, a signature from another workflow or a branch ref, a socket connect from inside the sandbox, a port probe from a pod. Pin that negative case in a check that fails if the control regresses.
- Where the mechanism cannot deliver the claim, either fix the mechanism or rewrite the comment to state exactly what it does protect. A claim that is too strong is itself the defect.

## Why it matters

A control that reads correctly gets trusted. The next change builds on it, for example by removing another layer because "the sandbox keeps plexd away from k3s", and later reviewers stop checking it. In PR #6, the second and third review rounds each found controls in this class that the previous round's fixes had introduced and that had passed that round: a cosign identity regexp, a sandbox that left k3s' 0600 files and the root-equivalent sockets reachable, a key regex that accepted truncated pastes, and trusted CNI interfaces. Three of the findings were introduced together with a comment asserting the guarantee the mechanism did not provide. Two of them, the firewall handover and the sandbox, guarded the node's cluster CA, join token and k3s ports.
