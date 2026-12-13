# DebugHero releases

Release archives of `debugctl` and `debugd`, the DebugHero CLI and daemon,
for Linux and macOS (amd64 and arm64).

Each release has one `tar.gz` archive for each platform and a
`checksums.txt` file (SHA-256).

## Install

1. Download the archive for your platform from
   [Releases](../../releases/latest).
2. Check the checksum:

   ```shell
   shasum -a 256 -c checksums.txt --ignore-missing
   ```

3. Extract the archive and copy `debugd` and `debugctl` to a folder in your
   `PATH`.

Documentation: https://docs.debughero.dev

This repository contains release files only. It does not contain source
code.
