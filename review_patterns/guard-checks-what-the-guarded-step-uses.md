<!-- planwerk-agent: captured from plexsphere/plexsphere-node#4 -->

# Review Pattern: Pre-flight Guard Checks Something Other Than What the Guarded Step Uses

**Review-Area**: reliability
**Detection-Hint**: A check placed ahead of a destructive, slow or hard-to-retry step to make it fail early: a connectivity probe before a download, a front-end validator restating a rule enforced later (a module assertion, a schema), a device or path chosen at a prompt and consumed minutes later, an exclusion computed over a list built before the prompt, a URL scheme checked on the typed value while the client follows redirects, an environment variable documented for a command run through `sudo`
**Severity**: WARNING
**Category**: reliability
**Applies-When**: A change adds or edits a validation or pre-flight step whose purpose is to stop a run before a point of no return, such as partitioning a disk, writing credentials, or consuming answers an operator has already given
**Sources**: plexsphere/plexsphere-node#4, plexsphere/plexsphere-node#7

## What to check

- Write down what the guarded step actually consumes: the hosts the tool contacts, the rule that will reject the value, and the object a name resolves to at the moment of use. Then compare that with what the guard checks. Cases caught in the installer's review rounds:
  - The installer probed `github.com`, but nix fetches pinned github inputs from `api.github.com`, which redirects to `codeload.github.com`. An allow-list built from the probe passes and the install then fails.
  - The installer validated keys with `ssh-keygen -l` and a type-prefix match, while `keyPatterns` matches the whole line. Option prefixes, `ssh-dss`, RSA below 2048 bits, CRLF endings and runs of blanks passed the gate, were shown as authorized, and then failed the module assertion after every prompt had been answered.
  - The disk was taken as a kernel name at the prompt and handed to disko minutes later. The live-medium exclusion was computed over the listing made before the prompt, not over the path the wipe is aimed at.
  - `https://` was checked on the typed URL while `curl --location` followed redirects to any protocol.
  - An escape-hatch variable was documented in front of `sudo`, which resets the environment.
- Make the guard and the step share their input:
  - Freeze the identity first (resolve to a stable alias), then re-run the check against the frozen value.
  - Normalize a value to the shape the authoritative rule accepts before validating it.
  - Pin the protocol on every hop (`--proto-redir`).
  - Probe exactly the hosts the tool contacts, and show the effective URL rather than the typed one.
- When the guard restates a rule that lives elsewhere, pin the two together with a check, so changing one side fails CI.
- When the guard cannot establish what the step will act on (for example, no stable alias exists), it refuses. Falling back to the unstable identifier recreates the gap the guard exists to close.

## Why it matters

A guard exists to move a failure ahead of the point of no return. A guard that checks something next to the real input passes, and the failure arrives after the operator has answered every prompt or after the disk is partitioned. Worse, the step can act on a different object than the one checked, such as a wipe aimed at the live medium the installer runs from. Guards also look finished once they exist, so later review tends to skip them. In #4, every review round found a new case, and two came from the previous round's own fixes: the replacement network probe still named a host nix never contacts, and the switch to a by-id alias needed a fresh live-medium check against the alias it froze.
