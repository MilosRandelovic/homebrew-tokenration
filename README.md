# homebrew-tokenration

Homebrew tap for **[TokenRation](https://github.com/MilosRandelovic/tokenration)** — a native macOS menu-bar gauge for your Claude, Codex and Grok usage (session and weekly windows, per-model limits, and spend).

## Install

```sh
brew tap MilosRandelovic/tokenration
brew trust MilosRandelovic/tokenration
brew install tokenration
```

Launch **TokenRation** from your Applications folder — it runs in the menu bar (no Dock icon). It needs at least one of the Claude Code, Codex or Grok Build CLIs installed and signed in; whichever are present are detected automatically. The Claude app counts as Claude Code once you have used its Code tab. If the Claude tab says you are not signed in, click **Sign in…** to sign Claude Code in through your browser. TokenRation has no sign-in of its own; see its [install notes](https://github.com/MilosRandelovic/tokenration#install) for more.

## Agent access (MCP)

The cask also puts `tokenration-mcp` on your PATH — a small MCP server that reports the usage TokenRation has already fetched, so agents can check remaining quota before expensive work. Register it once per client:

```sh
claude mcp add tokenration -- tokenration-mcp     # Claude Code
codex mcp add tokenration -- tokenration-mcp      # Codex
grok mcp add tokenration tokenration-mcp          # Grok Build
```

It exposes one tool, `get_usage`, and only reads what the app has published — polling it costs nothing upstream. See the [TokenRation repo](https://github.com/MilosRandelovic/tokenration#agent-access-mcp) for the details of what it returns.

## Update

```sh
brew update
brew upgrade tokenration
```

Homebrew refreshes taps only once a day by default, so `brew update` first makes sure `brew upgrade` sees a version the tap has offered since Homebrew last refreshed it. From 1.2.2, TokenRation tells you when the cask offers a newer version.

## Uninstall

```sh
brew uninstall tokenration          # add --zap to also remove its preferences
```

---

Releases (the notarized `TokenRation.zip` this cask downloads) live in the [TokenRation repo](https://github.com/MilosRandelovic/tokenration/releases); its release workflow builds them and writes this cask's `version`/`sha256` with `scripts/update-cask.sh` in the cask pull request it opens here.
