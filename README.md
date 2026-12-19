# homebrew-tap

Homebrew formulae of amit-varde's tools.

| Formula | What it installs | Source |
|---|---|---|
| `gu` | The `gu` command (git and GitHub helpers) and the standalone shell tools | [amit-varde/good-utils](https://github.com/amit-varde/good-utils) |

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

The `gu` Claude Code plugin is a separate install that `brew` does not touch. The one-line commands that
install or upgrade both are in the
[good-utils README](https://github.com/amit-varde/good-utils#install).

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

[`.github/workflows/scan.yml`](.github/workflows/scan.yml) keeps private things out
of this public repository. It runs the gates of
[good-utils](https://github.com/amit-varde/good-utils) on the files, on the author,
committer and message of each new commit, and on the title and body of each pull
request. It takes them from the release that `Formula/gu.rb` installs, so this
repository holds no copy of them.

| Setting | Where | If it is missing |
|---|---|---|
| Blocked terms, one regex per line | `ENV_BLOCKLIST` repository secret | The run warns and skips that one check |
| Allowed commit identities | [`identities.yaml`](identities.yaml) | The commit scan fails |
