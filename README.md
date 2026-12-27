# homebrew-kumi

Homebrew tap for [Kumi](https://tiago.santos.com.pt/kumi/) - a desktop
marketplace for MCP servers and [Agent Skills](https://agentskills.io):
browse them and install them into the AI tools you use, such as Claude Code,
VS Code, Cursor, Codex and GitHub Copilot.

## Install

```sh
brew install --cask tvcsantos/kumi/kumi
```

Installs the Kumi desktop app into `/Applications`. Upgrade with:

```sh
brew upgrade --cask kumi
```

Kumi is not notarized (no Apple Developer account); the cask clears the
Gatekeeper quarantine attribute after install so the app opens normally.

The cask tracks the latest release of the
[kumi repository](https://github.com/tvcsantos/kumi).

### Release candidates

The `kumi@rc` cask tracks release candidates, and moves on to the final
release once it ships. Both casks install `Kumi.app`, so uninstall one before
installing the other (your settings are kept):

```sh
brew uninstall --cask kumi
brew install --cask tvcsantos/kumi/kumi@rc
```

## License

[MIT](LICENSE)
