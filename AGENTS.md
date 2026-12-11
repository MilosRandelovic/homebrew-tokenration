# Agent Notes — homebrew-tokenration

Homebrew **cask tap** for [TokenRation](https://github.com/MilosRandelovic/tokenration).

- `Casks/tokenration.rb` is the only thing that matters here. It downloads the notarized `TokenRation.zip` from the TokenRation repo's GitHub Releases.
- **Don't hand-edit `version` / `sha256`.** TokenRation's release rewrites them with its `scripts/update-cask.sh`, in the pull request its release workflow opens here (the cask pull request); editing by hand drifts from the released artifact.
- Users install and update TokenRation as [README.md](README.md)'s Install and Update sections show.

## Contracts and fixtures

- **Keep the shape of the `version` and `sha256` lines, under any edit, `brew style --fix` included,** because installed TokenRation builds from 1.2.2 on read the `version` line from this repository's `main` to tell whether an update is available, and TokenRation's release parses both lines to rewrite them. The shape itself is the contract in TokenRation's [AGENTS.md](https://github.com/MilosRandelovic/tokenration/blob/main/AGENTS.md#contracts-and-fixtures). Nothing in this repository checks it: a reshape that `brew style` accepts passes this repository's CI, installed apps from 1.2.2 on log `unreadable cask` and announce nothing until the line is restored, and TokenRation's next release refuses the cask or, when the line is still the key and one quoted value, rewrites it.

## Release

- **Merging the cask pull request makes the version installable.** From then on the steps in README.md's Update section install it, and installed apps from 1.2.2 on announce it; earlier builds announce a version when its GitHub release is created, before the cask pull request merges.

## Validation

```sh
brew style Casks/tokenration.rb
```

CI (`.github/workflows/ci.yml`) runs this on every pull request that changes the cask, then installs the pull request's cask (it taps and trusts the tap, copies the cask into it and runs `brew install --cask tokenration`) and checks that `TokenRation.app` landed in `/Applications`. A session does not run that install, which would put TokenRation on the Mac the session runs on; it is Miloš's to run.

`brew style` is a Homebrew developer command, so on a Mac not in developer mode it turns developer mode on, which makes `brew update` follow Homebrew's main branch instead of the latest stable version and auto-update run hourly (`man brew`, `developer` and `HOMEBREW_AUTO_UPDATE_SECS`, Homebrew 7.0.20). A session therefore checks `brew developer` before the block and, if it was off, runs `brew developer off` after. Homebrew's `.rubocop.yml` exempts casks and formulae from `Style/FrozenStringLiteralComment` by its `{Formula,Casks}` globs, which do not match a path through a hidden directory, so run it in a checkout whose path has none: under one it reports that rule on a cask that is fine (Homebrew 7.0.20). From a checkout under a hidden directory, copy `Casks/tokenration.rb` into a `Casks` directory at a path with no hidden component and run `brew style` on that copy, since the exemption needs the `Casks` directory in the path.
