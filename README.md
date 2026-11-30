# Unbound Force Homebrew tap

Homebrew packages for [Unbound Force](https://unboundforce.dev), a superhero
team of AI agents that turns specs into reviewed, tested code.

## Install

```bash
brew install unbound-force/tap/unbound-force
```

That installs the `uf` CLI (also available as `unbound-force`). Then run
`uf setup` to install the rest of the toolkit and `uf doctor` to check it. The
[quickstart](https://github.com/unbound-force/unbound-force/blob/main/QUICKSTART.md)
covers first use.

Each tool can also be installed on its own:

| Package                                                   | Command                                        | What it is                                                                                                 |
| --------------------------------------------------------- | ---------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| [uf](https://github.com/unbound-force/unbound-force)      | `brew install unbound-force/tap/unbound-force` | The `uf` CLI and hero agents.                                                                              |
| [Gaze](https://github.com/unbound-force/gaze)             | `brew install unbound-force/tap/gaze`          | Test quality analysis for Go: whether your tests verify what your code does.                               |
| [Dewey](https://github.com/unbound-force/dewey)           | `brew install --cask unbound-force/tap/dewey`  | Knowledge graph MCP server for AI agents. Installs [Ollama](https://ollama.com) for embeddings.            |
| [Replicator](https://github.com/unbound-force/replicator) | `brew install unbound-force/tap/replicator`    | Multi-agent coordination for AI coding agents. Needs Apple Silicon on macOS; Linux works on Intel and Arm. |

`uf` comes as both a formula and a cask. `brew install` picks the formula,
which installs `uf` alone. `brew install --cask unbound-force/tap/unbound-force`
installs the cask, which also installs Dewey.

To update everything:

```bash
brew update && brew upgrade
```

## How this tap is updated

Each project's release workflow builds the packages with GoReleaser, signs the
macOS binaries, and pushes the new formula or cask here. Don't edit
`Formula/` or `Casks/` by hand; the next release overwrites them.

Pull requests run `brew readall` and `brew audit` on every cask
([`ci.yml`](.github/workflows/ci.yml)).

## License

[Apache-2.0](LICENSE). Each tool carries its own license in its repository.
