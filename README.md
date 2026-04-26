# homebrew-bloom

Homebrew tap for [Bloom](https://github.com/jonahtebaa/bloom) — persistent
cross-session memory for Claude Code and any MCP-compatible client.

## Install

```bash
brew tap jonahtebaa/bloom
brew install bloom-mcp
```

Or as a one-liner:

```bash
brew install jonahtebaa/bloom/bloom-mcp
```

Then run the wizard:

```bash
bloom-mcp init
```

## What this tap provides

- `bloom-mcp` — the Bloom MCP server CLI.

## Honest note: pipx is also fine (and simpler for the maintainer)

A Python CLI like Bloom is a natural fit for [`pipx`](https://pypa.github.io/pipx/),
which is the path most people use:

```bash
brew install pipx
pipx install bloom-mcp
```

This Homebrew tap exists for users who prefer everything to live under
`brew` — same end result.

## Updating

When a new Bloom version drops:

```bash
brew update
brew upgrade bloom-mcp
```

## License

MIT — same as Bloom itself.
