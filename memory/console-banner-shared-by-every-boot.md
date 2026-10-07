<!-- planwerk-agent: captured from plexsphere/plexsphere-node#19 -->

# Every console this repository boots greets with the PLEXSPHERE banner

**Summary**: `modules/banner.nix` sets `services.getty.greetingLine` at `lib.mkOverride 900` to the PLEXSPHERE banner above a restated NixOS welcome line, and the installer medium and the node profile both import it, so the medium, the installed node, a nixos-anywhere takeover and the machine image all show it while a host's own plain definition still wins.

Pull request #18 added the banner to the installer medium only. Before that, the medium greeted with the stock NixOS welcome line, and the only text on the console that named Plexsphere was the `sudo plexsphere-install` hint at the bottom of the help text. A node then showed the stock line again as soon as it booted from its own disk. Pull request #19 moved the definition, unchanged, into `modules/banner.nix`. Now `modules/installer.nix` and `modules/node.nix` both import it. A node installed from the ISO, a node taken over with nixos-anywhere and the machine image all build on `nixosModules.node` (see `memory/provisioning-paths-share-node-profile.md`), so they all greet with the banner the medium showed. Existing nodes get the banner on their next rebuild.

`modules/banner.nix` is not exported as a flake module of its own. It reaches hosts only through the node profile and the installer medium.

The greeting is written to `/etc/issue`. It appears on tty and serial console logins and not on an SSH login.

## Why priority 900

The greeting line has to work with two other definitions:

- nixpkgs' `getty.nix` sets the stock welcome line with `mkDefault` (priority 1000). A `mkDefault` in `banner.nix` would be a second definition at the same priority. `greetingLine` is `types.str`, so the two would conflict.
- A host may set `services.getty.greetingLine` itself, usually with a plain definition (priority 100). If `banner.nix` used a plain definition too, that host would fail to evaluate on a conflicting definition.

`lib.mkOverride 900` outranks the nixpkgs default and gives way to a host's plain definition. An install target extended with `services.getty.greetingLine = "own"` evaluates to `own`. Keep this priority if the definition moves again.

## Why a check pins it

The banner reaches a console only through the two imports. If either import is dropped, nothing fails: the machine greets with the stock NixOS line, and every other check still passes. `consoles-show-the-banner` in `flake.nix` asserts that `services.getty.greetingLine` starts with the banner frame `+---` on `installerSystems.<system>`, `self.lib.installTargets.<system>` and `imageSystems.<system>`, for both `x86_64-linux` and `aarch64-linux`. The greeting line forces no host identity, which is why the check can ask an install target for it without supplying a host name. It was confirmed to fail with its message when `./banner.nix` was removed from the imports of `modules/node.nix`.

If a new boot path is added, such as another image format or medium, add its configuration to that list.

## Constraints on the greeting line

- **The welcome line is restated, not inherited.** `services.getty.greetingLine` is `types.str`, so a definition replaces the nixpkgs default instead of merging with it. `helpLine` is `types.lines` and concatenates, which is why the installer's `sudo plexsphere-install` hint goes there and the banner does not. The module therefore appends `<<< Welcome to ${distroName} ${label} (\m) - \l >>>` itself, copied from nixpkgs' `getty.nix`. If nixpkgs changes that wording, the medium and every installed node keep the old line until the copy is updated. No check compares the two, so diff them on each nixpkgs upgrade.
- **Backslashes are doubled at build time, on the banner only.** agetty reads a backslash in `/etc/issue` as the start of an escape and prints `\\` as one backslash. Undoubled backslashes would vanish and break the letters. The source keeps the art exactly as it appears on screen, and `lib.replaceStrings [ "\\" ] [ "\\\\" ]` doubles the backslashes. The welcome line is appended after that call, because its `\m` and `\l` must stay agetty escapes. New art goes inside the `replaceStrings` call, undoubled. New agetty escapes go outside it.
- **ASCII only, 66 columns.** The same text goes out on a serial console, where neither a font with box-drawing glyphs nor more than 80 columns can be assumed.
- **Colour.** `getty.nix` wraps the whole greeting in its bold green escape, so the banner takes the colour of the welcome line. The banner adds no escapes of its own.

## How it was verified

#18 checked the rendered output by running `agetty --show-issue --issue-file` from the pinned util-linux against the built `environment.etc.issue.source`. Use the same method to confirm a change to the art or the escapes before a boot, because the operator sees agetty's rendering, not the Nix string. #19 did not change the text. It checked by evaluation only that the x86_64 install target's `environment.etc.issue.source.text` carries the banner, with doubled backslashes, above the welcome line.
