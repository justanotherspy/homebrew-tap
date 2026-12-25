# homebrew-tap

A [Homebrew](https://brew.sh) tap for my command-line tools.

## Usage

Install any of the casks below by its full name:

```sh
brew install --cask justanotherspy/tap/sproot
```

That adds the tap and [trusts](https://docs.brew.sh/Tap-Trust) that one cask.
Use the full name for the first install: since version 6, Homebrew refuses the
short one for a cask from a third-party tap that was not trusted yet. After that
the short name works.

## Available casks

| Cask | Description | Platforms |
| ---- | ----------- | --------- |
| [`garlic`](Casks/garlic.rb) | Track active coding time with Claude Code and nudge yourself to take breaks | macOS |
| [`garnish`](Casks/garnish.rb) | Fast, cached, themed status line for Claude Code | macOS, Linux |
| [`shuck`](Casks/shuck.rb)   | Print the exact failing CI step logs for a GitHub PR | macOS, Linux |
| [`sproot`](Casks/sproot.rb) | Bootstrap sprite.dev sprites from a user-owned config repo | macOS, Linux |
| [`stockpot`](Casks/stockpot.rb) | Coding time, status line, CI logs and toolchain updates for Claude Code (garlic, garnish, shuck and devup in one binary) | macOS, Linux |

The casks ship the prebuilt release binary for your OS/architecture. `garlic` is
macOS-only (its Linux release artifacts aren't published consistently); on Linux
install it with `cargo install garlic-ward`.

## Updating

```sh
brew update
brew upgrade --cask sproot
```

## Uninstalling

```sh
brew uninstall --cask sproot
brew untap justanotherspy/tap   # remove the tap entirely
```

## How the casks are maintained

**Don't hand-edit the casks in [`Casks/`](Casks).** Each one is regenerated and
pushed here automatically by its source project's release pipeline whenever a new
release is published:

| Cask | Source repo | How it's published |
| ---- | ----------- | ------------------ |
| `garlic` | [justanotherspy/garlic](https://github.com/justanotherspy/garlic) | A release-workflow job renders the cask and pushes it here |
| `garnish` | [justanotherspy/garnish](https://github.com/justanotherspy/garnish) | A release-workflow job renders the cask, `brew fetch`-checks it and pushes it here after a manual approval |
| `shuck`  | [justanotherspy/shuck](https://github.com/justanotherspy/shuck)   | GoReleaser `homebrew_casks` |
| `sproot` | [justanotherspy/sproot](https://github.com/justanotherspy/sproot) | GoReleaser `homebrew_casks` |
| `stockpot` | [justanotherspy/stockpot](https://github.com/justanotherspy/stockpot) | A release-workflow job renders the cask, `brew fetch`-checks it and pushes it here after a manual approval |

Each source repo authenticates to this repo with a short-lived token minted
through [octo-sts](https://github.com/octo-sts/app) from a trust policy in
[`.github/chainguard/`](.github/chainguard) (`contents:write` on this repo
only, for the length of the release run). `main` is protected by a ruleset
that requires a pull request with a passing `audit` check; the octo-sts app is
its bypass actor, so those tokens push casks straight to `main`, and the
[audit workflow](.github/workflows/audit-casks.yml) re-checks every cask on
that push. Everything else lands through a pull request. The release only flips to "Latest"
once its binaries and this cask are in place, so the tap never points at a
half-published release. `stockpot` is new: its cask lands with its first
release.

If you ever need to validate a cask locally:

```sh
brew trust --cask justanotherspy/tap/sproot
brew style justanotherspy/tap
brew audit --cask --online justanotherspy/tap/sproot
brew install --cask justanotherspy/tap/sproot
```
