<!-- planwerk-agent: captured from plexsphere/plexsphere-node#16 -->

# Review Pattern: Test or Check That Stays Green When the Property It Guards Breaks

**Review-Area**: testing
**Detection-Hint**: A new or edited test, test double or flake check that pins a property: `grep -F` of a line that is a prefix or substring of another line in the same file, an `assert` on an input to a value (`image.baseName`) instead of the value the consumer uses (`image.filePath`), a stub that does not record or enforce the behavior the code relies on (an environment variable, a read-only upload, a non-replacing rename), file-mode enforcement that root bypasses, `sha256sum -c` against a checksum line that can resolve to the source file, a temporary-directory assertion on a directory the tool may not use (`mktemp -d` without a template on macOS)
**Severity**: WARNING
**Category**: testing
**Applies-When**: A change adds or edits a test, a stub or a flake check that exists to catch a regression in code that does not otherwise run before the merge, such as a publish step skipped on pull requests, an install path that runs on an operator's hardware, or a README command
**Sources**: plexsphere/plexsphere-node#16

## What to check

- For each assertion, name the regression it is meant to catch. Apply that regression to a scratch copy: delete the line, rename the value, drop the option or the trap, run as root. Confirm the check fails. If nobody ran that mutation, ask for it. Cases this repository hit in #16:
  - **Substring grep.** A substring `grep -F` of `curl -fLO …/<name>` also matches `curl -fLO …/<name>.sha256`, so deleting the first line still passed. The fix is `grep -x`.
  - **Assert on an input.** An assert on `image.baseName` passed while the uploaded path, `image.filePath`, moved to `….iso.zst` under `isoImage.compressImage = true`.
  - **Unrecorded environment.** A stub `sftp` that did not record `SSH_ASKPASS_REQUIRE` let a dropped `=force` pass, although the real login would fail.
  - **Root bypasses the file mode.** A stub enforced the server's read-only uploads by `cp` onto a 0444 file. That copy succeeds as root, so dropping the `-rm .part` lines passed whenever the test ran as root.
  - **Platform default.** An empty-`TMPDIR` assertion passed on macOS with the `EXIT` trap removed, because `mktemp -d` without a template ignores `TMPDIR` there.
  - **Checksum resolves to the source.** `sha256sum -c` on a checksum line with an absolute path passes by reading the source file, which still exists. Compare the line itself.
- A stub must model the external system's behavior through its own logic, not through the test runner's privileges or the platform's defaults.
- The check's comment names the regression it catches and where that regression would otherwise surface.

## Why it matters

These tests and checks stand in for code that no pull request runs. The publish steps run only on a push to `main`, and the install paths run on an operator's hardware. A check that cannot fail reports green, reviewers treat the property as covered, and the regression first shows after the merge: as a failed publish, a download answering 404, or a broken login. In #16, every one of the six cases above sat in a check that passed. The implementer's mutation runs found three of them, and the review round found the other three.
