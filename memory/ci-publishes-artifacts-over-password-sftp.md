<!-- planwerk-agent: captured from plexsphere/plexsphere-node#16 -->

# Pushes to main publish the x86_64 machine image and installer ISO to fixed URLs on get.plexsphere.com over password SFTP

**Summary**: Only a push to `main` publishes, and only the x86_64 machine image and the x86_64 installer ISO, each next to a `.sha256` file, to fixed URLs under `https://get.plexsphere.com/node/` that every publish overwrites; both jobs call `.github/scripts/publish.sh`, which logs in as a dedicated password user with the host key pinned from a secret, uploads `.part` files and renames them into place, and each job runs its pushes to `main` one at a time in a concurrency group of its own.

Before PR #12 the `image` job built the qcow2 on every run and then discarded it, so anyone who wanted to boot the image needed a Linux builder with `/dev/kvm` first. PR #12 made a push to `main` upload it. The `installer` job discarded its ISO the same way until issue #16 (PR #17). Writing a stick needed Nix with flakes and an x86_64 Linux builder, which an operator on macOS or Windows, or one bringing up a single machine, does not have. Now the stick takes a download, `sha256sum -c` and `dd`.

## What is published, and what is not

- The published files:
  - `https://get.plexsphere.com/node/plexsphere-node-image-x86_64-linux.qcow2` and its `.sha256`, from the `image` job.
  - `https://get.plexsphere.com/node/plexsphere-node-installer-x86_64-linux.iso` and its `.sha256`, from the `installer` job.
  - Each `.sha256` is a line that names the bare file name, so `sha256sum -c` works next to a download.
- **Only pushes to `main`.** Both publish steps run under `if: github.event_name == 'push' && github.ref == 'refs/heads/main'`. Pull requests build both artifacts and never publish them, and the secrets never reach a pull request run. The URLs serve what `main` builds.
- **Only x86_64.** CI has no aarch64 builder and only evaluates the aarch64 image and the aarch64 ISO (see `memory/ci-verifies-pinned-plexd-binaries.md`), so there is nothing to upload. The README tells aarch64 operators to build it themselves.
- **Latest only.** The file names are fixed, and each publish replaces the previous file. The author decided against versioned or tagged files and against keeping older ones.
- **Unsigned.** The `.sha256` comes from the same host as the file, so it catches a broken download, not a tampered server, and the README says exactly that. Signing was raised in the review of #16: grant the job `id-token: write`, publish a `.sigstore.json` and document a verification step. It was left for a person to decide, because it changes the trust model and what gets published.

## Server and secrets

- Both artifacts use one server, one dedicated SFTP user with a password and one directory. A new artifact gets no new secret, no key-based authentication and no other server. The server's SFTP root is its web root, so `/node` on the server is what `https://get.plexsphere.com/node/` serves. `publish.sh` holds `/node` as a constant and creates it when it is missing. The connection uses port 22.
- Four repository secrets configure the upload: `SFTP_HOST`, `SFTP_USER`, `SFTP_PASSWORD` and `SFTP_KNOWN_HOSTS`. Each publish step passes all four in its `env:` block, and the header of `publish.sh` documents them.
  - `SFTP_KNOWN_HOSTS` holds the server's host key lines exactly as `ssh-keyscan <host>` prints them. The fingerprint is verified once, out of band, before it is stored.
- If a secret is unset or empty, `publish.sh` stops before `sftp` with `::error::the repository secret <NAME> is not set`, so CI on `main` goes red. A missing secret fails loudly; it is not skipped.

## How the password login works

These choices live in `.github/scripts/publish.sh` and its comments (see `memory/publish-script-tested-against-stub-sftp.md`).

- **`-o BatchMode=no` comes before `-b`.** `sftp -b` turns on BatchMode, and BatchMode blocks password logins. ssh keeps the first value it gets for an option, so the override only works in front of `-b`. PR #12 tested this against a real OpenSSH server: with the option placed after `-b`, the login fails.
- **The password goes through askpass.** An askpass script prints `$SFTP_PASSWORD` from the environment when ssh runs it. `SSH_ASKPASS_REQUIRE=force` makes ssh use the script without a terminal or a display. The password is never written to disk, and `sshpass` is not needed. PR #12 tested a password containing `'`, `"`, `$`, `\`, backticks and a space.
- **The host key is pinned.** `StrictHostKeyChecking=yes` checks the server against the lines from `SFTP_KNOWN_HOSTS` on every connect, and a key is never trusted on first use. Otherwise a server that only claims to be the host would receive the password.
- A wrong password fails with `Permission denied` instead of hanging. A failed login or a host key mismatch ends the connection before the batch, and sftp exits 255.
- **A stalled server ends the step.** `sftp` gets `ConnectTimeout=30`, `ServerAliveInterval=15` and `ServerAliveCountMax=4`, and both publish steps have `timeout-minutes: 30`. Without them a server that stops answering would hold the job, and the publish concurrency group with it, until GitHub's six-hour job limit.

## How the files are replaced

- Both files are uploaded under a hidden `.part` name and then renamed into place, so a download never reads a half-written file.
- A plain SFTP rename does not replace an existing file, so the old file is removed just before each rename.
- Any `.part` files left by an aborted run are removed first. sftp carries the read-only mode of the Nix store file over to the upload, and a read-only `.part` cannot be written again. PR #12 confirmed this cleanup on a real read-only `.part`.
- **The swap is not atomic, and that was accepted.** Between the `-rm` and the `rename` of each file, and between the two files, a download can find the file or its checksum missing, or the new file next to the old checksum. A failure during the last four batch commands leaves that state until the next publish succeeds. The window is well under a second. The `-rm` lines stay for two reasons:
  - Dropping them needs a server that supports `posix-rename@openssh.com`, and nothing records what software the server runs.
  - Publishing commit-named copies instead would leave files on the server that nothing cleans up.
- A failure earlier in the batch, or a failed login, leaves the published files as they were.

## Ordering

Each publishing job puts pushes to `main` in a concurrency group of its own: `image-publish` and `installer-publish`. Two pushes close together therefore cannot finish their uploads out of order and leave the older file at the URL. Every other run gets a per-run group and is not held back.

The two jobs do not share one group. GitHub keeps one running and one pending job per group and cancels the pending one when another queues. In a shared group, the image and installer jobs of the newest push would cancel each other's pending jobs. The two jobs of one push therefore publish in parallel.

## Open gaps

- **Re-running an older `main` run republishes its older artifact** over the newer one. The review of #16 left this open.
  - A guard that skips the publish when `main` has moved on (`git ls-remote`) was rejected. It would also skip normal back-to-back pushes, and if the newer push then failed to build, the URL would keep a file older than the one that was skipped.
  - Two alternatives are undecided: publish only commits that descend from the published one, or refuse to publish on re-run attempts.
- **Two server assumptions were not verified at the merge**, because only the server's owner can check them:
  - Room for about 4.6 GB at peak, when both jobs publish together. Each publish holds the old and the new file at once, and run 36049289819 printed 1.4G for the ISO and 876M for the qcow2.
  - Two concurrent SFTP sessions of the upload user, because the two jobs of one push finish within about a minute of each other.

  If either is wrong, the affected job fails with sftp's exit status.

## Adding a published artifact

1. Call `.github/scripts/publish.sh "<path>"` from a step with the `main`-only `if:`, the four `SFTP_*` secrets in `env:` and `timeout-minutes: 30`.
2. Give the job a publish concurrency group of its own.
3. Add the `curl -fLO` lines and `sha256sum -c` to the README's download subsection for that path.
4. Extend `published-files-match-the-docs` with the upload path and the README lines (see `memory/cross-file-strings-pinned-by-checks.md`).
