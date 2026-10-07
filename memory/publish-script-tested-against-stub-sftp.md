<!-- planwerk-agent: captured from plexsphere/plexsphere-node#16 -->

# The SFTP upload is one plain script, tested against a stub sftp that behaves like the server

**Summary**: Every CI upload to get.plexsphere.com goes through `.github/scripts/publish.sh <file>`, a plain bash script rather than inline workflow YAML or a composite action, and the `publish-script-test` flake check runs shellcheck and `publish-test.sh` against a stub `sftp` on `PATH` that, like the real server, makes uploaded files read-only and refuses a `put` or a `rename` onto an existing file.

The publish steps run only on a push to `main`, so no pull request runs the upload. Until issue #16 the upload sat inline in the image job, untested. A mistake in it would first show after the merge, as a red step or a broken download behind the fixed URL. Publishing the ISO as well would have put a second copy of the host key check and the password handling into the workflow. The author asked for the logic to move into one script that both jobs call, with a test.

A composite action was rejected. A plain script also runs outside GitHub Actions, on a laptop without Nix and inside the Nix build sandbox, and the test and the flake check need both. For the same reason the script takes its work directory from `mktemp` under `TMPDIR`, not from `$RUNNER_TEMP`.

## The interface

- `publish.sh <file>` publishes `<file>` as `/node/<basename>` and its checksum as `/node/<basename>.sha256`. It reads `SFTP_HOST`, `SFTP_USER`, `SFTP_PASSWORD` and `SFTP_KNOWN_HOSTS` from the environment.
- It runs these checks in order and stops before `sftp` at the first failure:
  1. Argument count other than one: exit 2.
  2. A variable unset or empty (`${!secret:-}`): exit 1.
  3. Not a regular file: exit 1.
  4. Zero length: exit 1, because an empty upload would replace a working download.
- Otherwise it exits with sftp's status: 1 when a batch command without a `-` prefix fails, 255 when the connection ends before the batch.
- Each workflow step is one line. The mechanics and their reasons are comments in the script, not in `check.yml`.

## The stub stands in for `sftp`

`publish-test.sh` writes a stub `sftp` into a temporary directory that comes first on `PATH`.

The stub records:
- its arguments;
- the askpass output and a copy of the askpass file;
- `SSH_ASKPASS_REQUIRE`;
- the known-hosts file.

It then applies the batch to a local directory that stands in for the server root, and reproduces the server behaviors the batch depends on:
- Uploaded files are made 0444, and a `put` onto an existing file fails.
- A `rename` onto an existing file fails.
- `mkdir` on an existing directory fails, and so does `rm` of a missing file.
- A failing command with a `-` prefix is ignored. Any other failing command ends the stub with exit 1.
- `STUB_EXIT` ends the stub before it reads stdin, as ssh does on a failed login. `STUB_FAIL_PUT` makes `put` fail.

These behaviors are what make the test fail when a `-rm` line is dropped. The stub refuses a `put` onto an existing file through its own logic, not through the file mode. `cp` onto a 0444 file succeeds as root, and the review of #16 found that the leftover-`.part` scenario only caught a dropped `-rm` when the test ran unprivileged.

The 14 scenarios cover:
- a first publication;
- the replacement of a read-only publication;
- leftover `.part` files;
- the sftp options and their order: `-o BatchMode=no` before `-b`, the timeouts, `SSH_ASKPASS_REQUIRE=force`;
- the password staying out of the askpass file;
- the known-hosts file;
- an empty `TMPDIR` afterwards;
- every rejected input;
- a failed `put` and a failed login, both of which leave the earlier publication in place.

The published `.sha256` is compared line for line with the checksum of the bare file name. A line with an absolute path would still pass `sha256sum -c`, because it reads the source file, which still exists.

## Rules for changing the script

- A new sftp option, a new batch line, or a new environment variable the real login depends on gets an assertion in `publish-test.sh`. Before the review of #16 the stub did not record `SSH_ASKPASS_REQUIRE`, so dropping `=force` passed the test, although it would have broken the real login.
- When a change relies on a server behavior the stub does not model, extend the stub first.
- The comment above the batch names, for each `-` prefix, the expected failure it tolerates: `-mkdir` when `/node` exists, the first two `-rm` lines when no aborted run left a `.part` file, the other two on the first publication of a file. A new `-` line gets its case in that comment. Any other failing command must abort the batch.
- For each regression the change is meant to prevent, run the test against a mutated copy of `publish.sh` and confirm it prints a `FAIL` line (see `review_patterns/check-passes-when-guarded-property-breaks.md`). Issue #16 did this for:
  - each `-rm` and `-mkdir` line removed;
  - `BatchMode=no` moved after `-b`;
  - a missing `:-`;
  - a missing `EXIT` trap;
  - the password written into the askpass file;
  - an absolute path in the checksum;
  - a known-hosts file without its trailing newline;
  - `set -e` removed.

## Portability constraints

- Both scripts are bash 3.2 compatible (macOS's `/bin/bash`), ASCII only and mode `100755`. They need bash and coreutils, not Nix.
- The Nix build sandbox has no `/usr/bin/env`. The test therefore starts the script as `bash publish.sh` rather than through its shebang, and writes the stub's shebang from `command -v bash`.
- `mktemp -d "${TMPDIR:-/tmp}/publish.XXXXXX"` carries an explicit template, because macOS's `mktemp -d` ignores `TMPDIR` without one. Before the template was added, the empty-`TMPDIR` scenario passed on macOS even with the `EXIT` trap removed.
- `publish-script-test` interpolates the directory `${./.github/scripts}`, not the two files, so the test finds `publish.sh` beside itself in the store. It cannot interpolate `./.github`, because a store path name must not start with a dot.
- The askpass script's shebang is `#!/bin/sh`, so the test relies on the build sandbox providing `/bin/sh`, which Nix does on Linux by default.

## What the test does not cover

The stub stands in for OpenSSH and the real server. Nothing in a pull request talks to the server, because the secrets must not reach pull request runs. The stub's read-only mode and non-replacing rename mirror what the image job's former inline step recorded about the real server, not a fresh observation. After a change to the script:
- the first `check` run on `main` has to show both publish steps green;
- the `curl -fLO` and `sha256sum -c` commands have to succeed against `https://get.plexsphere.com/node/`.
