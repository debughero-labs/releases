# DebugHero releases

Release archives of `debugctl` and `debugd`, the DebugHero CLI and daemon,
for Linux and macOS (amd64 and arm64).

## Install

With the install script (installs to `~/.local/bin`, no root):

```shell
curl -fsSL https://github.com/debughero-labs/releases/releases/latest/download/install.sh | sh
```

With Homebrew (macOS and Linux):

```shell
brew install debughero-labs/tap/debughero
```

By hand:

1. Download the archive for your platform and `checksums.txt` from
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
