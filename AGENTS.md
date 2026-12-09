# Agent Notes — homebrew-tokenration

Homebrew **cask tap** for [TokenRation](https://github.com/MilosRandelovic/tokenration).

- `Casks/tokenration.rb` is the only thing that matters here. It downloads the notarized `TokenRation.zip` from the TokenRation repo's GitHub Releases.
- **Don't hand-edit `version` / `sha256`.** TokenRation's `release.sh` rewrites them on each release (it `sed`s this file); editing by hand drifts from the released artifact.
- Users install with: `brew tap MilosRandelovic/tokenration && brew trust MilosRandelovic/tokenration && brew install tokenration`.

## Validation

```sh
brew style Casks/tokenration.rb
```

CI (`.github/workflows/ci.yml`) runs this on every pull request that changes the cask, then installs the pull request's cask (it taps and trusts the tap, copies the cask into it and runs `brew install --cask tokenration`) and checks that `TokenRation.app` landed in `/Applications`. A session does not run that install, which would put TokenRation on this Mac; it is Miloš's to run.

`brew style` is a Homebrew developer command, so on a Mac not in developer mode it turns developer mode on, which makes `brew update` follow Homebrew's main branch instead of the latest stable version and auto-update run hourly (`man brew`, `developer` and `HOMEBREW_AUTO_UPDATE_SECS`, Homebrew 7.0.20). A session therefore checks `brew developer` before the block and, if it was off, runs `brew developer off` after. Homebrew's `.rubocop.yml` exempts casks and formulae from `Style/FrozenStringLiteralComment` by its `{Formula,Casks}` globs, which do not match a path through a hidden directory, so run it in a checkout whose path has none: under one it reports that rule on a cask that is fine (Homebrew 7.0.20). From a checkout under a hidden directory, copy `Casks/tokenration.rb` into a `Casks` directory at a path with no hidden component and run `brew style` on that copy, since the exemption needs the `Casks` directory in the path.
