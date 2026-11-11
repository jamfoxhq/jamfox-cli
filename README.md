# The jamfox CLI

Releases of `jamfox`, the command a Jamfox game is built, tested, served and deployed with. It
ships the Rust toolchain games are built with, so it is all a game's developer installs. Its
source is not public.

Each release is named after the runtime release it was built from, and holds one archive per
machine, with its SHA-256:

- `jamfox-<release>-x86_64-unknown-linux-gnu.tar.gz`: Linux on x86_64, glibc 2.34 or later.

A release whose name ends in `-pre` was built from a change not yet released, for an SDK's CI to
try that change before it is.

To install one:

```sh
gh release download <release> -R jamfoxhq/jamfox-cli -p 'jamfox-*-x86_64-unknown-linux-gnu.tar.gz*'
sha256sum -c jamfox-*.tar.gz.sha256
tar -xzf jamfox-*.tar.gz -C ~/.local/bin
```

Each release opens a pull request on [`jamfoxhq/jamfox-rs`](https://github.com/jamfoxhq/jamfox-rs)
that moves its `.jamfox-cli` to the release, so the SDK's CI runs against it
([`bump-sdk`](.github/workflows/bump-sdk.yml)).
