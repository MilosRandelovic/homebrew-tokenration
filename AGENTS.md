# Agent Notes — homebrew-tokenration

Homebrew **cask tap** for [TokenRation](https://github.com/MilosRandelovic/tokenration).

- `Casks/tokenration.rb` is the only thing that matters here. It downloads the notarized `TokenRation.zip` from the TokenRation repo's GitHub Releases.
- **Don't hand-edit `version` / `sha256`.** TokenRation's release rewrites them with its `scripts/update-cask.sh`, in the pull request its release workflow opens here (the cask pull request); editing by hand drifts from the released artifact.
- Users install and update TokenRation as [README.md](README.md)'s Install and Update sections show.

## Contracts and fixtures

- **Keep the shape of the `version` and `sha256` lines.** They are a contract defined in TokenRation's [docs/cask-contract.md](https://github.com/MilosRandelovic/tokenration/blob/main/docs/cask-contract.md): every installed TokenRation from 1.2.2 on reads the `version` line from this repository's `main` to tell whether an update is available, and one that cannot read it announces nothing until the line is restored; TokenRation's `scripts/update-cask.sh` refuses a cask whose `version` or `sha256` line is missing, repeated or anything but the key and one quoted value, which stops the release; so no edit, `brew style --fix` included, changes how either line is written. Nothing in this repository checks either line's shape: a reshape that `brew style` accepts passes this repository's CI, and TokenRation's next release either refuses the cask or rewrites a well-formed line whatever its value, such as `version "latest"`, so until then nothing reports it.

## Release

- **Merging the cask pull request makes the version installable.** From then on the steps in README.md's Update section install it, and installed apps from 1.2.2 on announce it; earlier builds announce a version when its GitHub release is created, before the cask pull request merges.

## Validation

```sh
brew style Casks/tokenration.rb
```

CI (`.github/workflows/ci.yml`) runs this on every pull request that changes the cask, then installs the pull request's cask (it taps and trusts the tap, copies the cask into it and runs `brew install --cask tokenration`) and checks that `TokenRation.app` landed in `/Applications`. A session does not run that install, which would put TokenRation on this Mac; it is Miloš's to run.

`brew style` is a Homebrew developer command, so on a Mac not in developer mode it turns developer mode on, which makes `brew update` follow Homebrew's main branch instead of the latest stable version and auto-update run hourly (`man brew`, `developer` and `HOMEBREW_AUTO_UPDATE_SECS`, Homebrew 7.0.20). A session therefore checks `brew developer` before the block and, if it was off, runs `brew developer off` after. Homebrew's `.rubocop.yml` exempts casks and formulae from `Style/FrozenStringLiteralComment` by its `{Formula,Casks}` globs, which do not match a path through a hidden directory, so run it in a checkout whose path has none: under one it reports that rule on a cask that is fine (Homebrew 7.0.20). From a checkout under a hidden directory, copy `Casks/tokenration.rb` into a `Casks` directory at a path with no hidden component and run `brew style` on that copy, since the exemption needs the `Casks` directory in the path.
