<!-- planwerk-agent: captured from plexsphere/plexsphere-node#16 -->

# The README is an operator document: published download first, no progress notes, node reference at the end

**Summary**: `README.md` is written for an operator who acts on it: no status block, issue numbers or "Why" sections, only the explanation each command needs, the published download with its `sha256sum -c` check ahead of the self-build, and the options, firewall, bootstrap token and plexd upgrades in a "Node reference" section at the end.

Until PR #13 the README read as a progress report. It had a status block, issue numbers in every section and a "Why" section describing work that was already done. It also told an operator to build the machine image, even though CI already published it. PR #13 removed all of that. Design reasoning that an operator does not need in order to act stays in the commit messages and pull request descriptions. It does not go in the README.

## Layout

- An intro listing what every path ends in (k3s, plexd on the host, declarative disk/network/identity, both architectures), then a "Provisioning paths" table with one row per path and what it is for.
- One `##` section per path: Machine image, SSH takeover, Live USB installer, Existing NixOS machine.
- **Published artifacts come first.** A path whose artifact CI publishes opens with a download subsection: the `curl -fLO https://get.plexsphere.com/node/<file>` lines for the artifact and its `.sha256`, then `sha256sum -c`. Building it yourself follows as the alternative.
  - The machine image got this layout in PR #13: `### Download`, `### Build it yourself`.
  - The live USB installer got it in PR #17, when CI started publishing the ISO: `### Download the ISO`, `### Build the ISO yourself`, `### Write the stick`. The `dd` command reads the downloaded file, and the sentence after it names `result/iso/…` for a self-built ISO.
  - Each download subsection says that the checksum is served from the same host, "so it catches a broken download, not a tampered server", and that there is no published aarch64 artifact.
- **Subsection headings are unique across the page.** GitHub derives each anchor from the heading text, so the installer's headings name the ISO rather than repeating the machine image's `### Download` and `### Build it yourself`. Before removing or renaming a heading, `git grep` for its anchor. PR #17 confirmed that nothing linked to the removed `#build-and-write-the-stick`.
- The machine image section shows each target it is booted on: local KVM, with a QEMU variant and a libvirt (`virt-install`) variant, and then OpenStack.
- Material that applies to every path goes into a closing `## Node reference`: the options, the firewall with the opened ports as a table, the bootstrap token and upgrading plexd. Path sections link to it and do not repeat it.

## Voice

- Each command gets only the explanation an operator needs to run it or recover from it. For example: the libvirt variant says that virt-install removes its cloud-init seed after the first boot and that the first guest reboot shuts the domain off, so `virsh start` brings it back.
- Warnings about destructive steps stay, next to the command they apply to, such as the `dd` warning in `### Write the stick`.

## Edits must keep the strings the checks grep

Several flake checks grep `README.md` for the commands and names it shares with the modules, the template, the installer and the publish steps (see `memory/cross-file-strings-pinned-by-checks.md`):
- `image-docs-match-the-module`, `takeover-docs-match-the-template` and `installer-network-preflight-hosts`. PR #13 confirmed they still pass after the rewrite.
- `published-files-match-the-docs`, added in PR #17. It matches the download `curl` lines and the `sha256sum -c` line of both published files as whole lines.

A README edit has to keep every string those checks look for, and `nix flake check` shows whether it did.

## What PR #13 ran and what it did not

PR #13 ran the README commands as written:
- the download and `sha256sum -c`;
- the QEMU/KVM boot: cloud-init done, host name and SSH key applied, root grown, k3s `Ready`, plexd reading `PLEXD_API` from the user-data;
- `virt-install` against `qemu:///session` with `--import`, `--cloud-init`, `--sysinfo system.serial=ds=nocloud` and `--osinfo linux2022`.

The libvirt variant as documented, with `qemu:///system`, the `default` network and `virsh domifaddr`, was not run. The test machine had no system libvirt, and the session test used slirp networking with a port forward because passt could not create user namespaces there. That part of the README is unverified until someone boots it that way.
