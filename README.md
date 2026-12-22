# The jamfox CLI

Releases of `jamfox`, the command a Jamfox game is built, tested, served and deployed with. The
first time it builds, it downloads the Rust toolchain games are built with, so it is all a game's
developer installs. Its source is not public.

## Install

```sh
curl -fsSL https://jamfox.com/install.sh | sh
```

This downloads the build for this machine from the latest release here, checks it against the
release's `.sha256`, and puts it at `~/.local/bin/jamfox`. Running it again upgrades.

It supports Linux on x86_64, with glibc 2.34 or later, and macOS on Apple silicon. On Windows, run
it under WSL, where it installs the Linux build.

## Releases

A release is numbered `YEAR.MONTH.N`, such as `2026.12.7`. Its title adds twelve hex digits, as in
`2026.12.7 (d0d838aff429)`, which is what `jamfox --version` prints after `jamfox`.

Each release holds an archive for each machine, by its Rust target:

| Machine                | Target                     |
| ---------------------- | -------------------------- |
| Linux on x86_64        | `x86_64-unknown-linux-gnu` |
| macOS on Apple silicon | `aarch64-apple-darwin`     |

- `jamfox-<release>-<target>.tar.gz`, holding the `jamfox` executable;
- `jamfox-<target>.tar.gz`, the same archive without the release in its name;
- a `.sha256` beside each, as `sha256sum` prints it.

The newest release is marked latest, so the latest archive for a target is always at
`https://github.com/jamfoxhq/jamfox-cli/releases/latest/download/jamfox-<target>.tar.gz`, with its
`.sha256` beside it. A pre-release, whose name ends in `-pre`, is never the latest. The older
releases, named by twelve hex digits, hold the Linux build alone.

To install by hand, checking the download first:

```sh
target=x86_64-unknown-linux-gnu  # or aarch64-apple-darwin
base=https://github.com/jamfoxhq/jamfox-cli/releases/latest/download
curl -fsSLO "$base/jamfox-$target.tar.gz"
curl -fsSLO "$base/jamfox-$target.tar.gz.sha256"
sha256sum -c "jamfox-$target.tar.gz.sha256"  # on macOS: shasum -a 256 -c
mkdir -p ~/.local/bin
tar -xzf "jamfox-$target.tar.gz" -C ~/.local/bin
```

## Documentation

[docs.jamfox.com](https://docs.jamfox.com) says how to make, test and deploy a game. Its
[Start](https://docs.jamfox.com/start/) page goes from installing the CLI to a deployed game, and
[the CLI reference](https://docs.jamfox.com/reference/cli/) covers every command.
