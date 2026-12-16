# homebrew-tap

Homebrew formulae of amit-varde's tools.

| Formula | What it installs | Source |
|---|---|---|
| `gu` | The `gu` command (git and GitHub helpers) and the standalone shell tools | [amit-varde/good-utils](https://github.com/amit-varde/good-utils) |

**No formula is published yet.** The first `Formula/gu.rb` arrives with the first
release of good-utils. Until then the commands below find nothing to install.

## Install

```bash
brew install amit-varde/tap/gu
```

Homebrew asks you to trust formulae from third-party taps. Installing by the full
name, as above, trusts that one formula. To use the short name instead:

```bash
brew tap amit-varde/tap
brew trust --formula amit-varde/tap/gu
brew install gu
```

| I want to | Run |
|---|---|
| Update | `brew update && brew upgrade gu` |
| Remove | `brew uninstall gu && brew untap amit-varde/tap` |

If another `gu` or a tool of the same name is earlier on your `PATH`, Homebrew
says so after installing; call Homebrew's copy as `$(brew --prefix)/bin/gu`.

## Changing a formula

Do not edit `Formula/gu.rb` here. It is generated from
[`packaging/homebrew/gu.rb.tmpl`](https://github.com/amit-varde/good-utils/tree/main/packaging/homebrew)
in good-utils, so change the template there. A new version reaches this
repository as a pull request, never as a direct push.

To undo a bad version, revert its pull request. That stops new installs of it;
a machine that already has it keeps it until a higher version is published.

## CI

[`.github/workflows/ci.yml`](.github/workflows/ci.yml) runs on every pull request
and on `main`, on Ubuntu and macOS: `brew audit --strict --online`,
`brew install --build-from-source` and `brew test` for every file in `Formula/`.
With no formula it passes and says so.
