<!-- planwerk-agent: captured from plexsphere/plexsphere-node#5 -->

# A check that a configuration evaluates forces its toplevel

**Summary**: A flake check that claims a NixOS configuration evaluates forces `config.system.build.toplevel ? drvPath`, because evaluating the toplevel is what runs the module assertions; probing an image output such as `diskoImages ? drvPath` or `isoImage ? drvPath` stops at the builder derivation's weak head normal form and passes on a configuration whose assertions fail.

## The mechanism

The `passIf` checks in `flake.nix` stay cheap because they test attributes instead of instantiating a closure. `x ? drvPath` only asks whether the attribute set has that key: it evaluates `x` to weak head normal form and never computes the derivation path.

NixOS raises failed assertions when `system.build.toplevel` itself is evaluated. So `toplevel ? drvPath` runs them. An image derivation built on top of the system does not reach the toplevel at weak head normal form, so probing it runs nothing.

## Where the rule came from

PR #11 hit this while writing `image-evaluates`: `diskoImages ? drvPath` alone passed on an image configuration whose assertions failed. The check now forces the toplevel and the image output. The same toplevel force is in:

- `example-hosts-evaluate`
- `disk-bios-boot-hybrid`
- `installer-target-accepts-injected-identity`
- `takeover-template-evaluates`

## The exception at HEAD

`installer-iso-evaluates` still probes only `installerSystems.${system}.config.system.build.isoImage ? drvPath`, and its comment describes that as stopping at WHNF "exactly as example-hosts-evaluate does". The two are not equivalent: by the mechanism above, the check does not run the installer medium's assertions itself.

CI's `installer` job does run them. Building the x86_64 ISO and running `nix eval .#packages.aarch64-linux.installer-iso.drvPath` both compute the full derivation path, and that forces the toplevel.

## Rules for writing checks

- A new check that a configuration "evaluates" forces `config.system.build.toplevel ? drvPath`. Probe an image or package output in addition only to prove that the output exists.
- A `passIf` that compares option values does not run assertions either. When the property only means something on a valid configuration, add the toplevel force, as `disk-bios-boot-hybrid` does.
- To prove that one specific assertion fires, read `config.assertions` through `assertionFired` instead of forcing the toplevel.
- PR #11 ran each new check against a scratch copy with its property broken and confirmed it failed. A check that cannot fail shows up only that way.
