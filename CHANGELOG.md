# Changelog

## v0.3.0

- **Up to date with Velocodex 0.4.0:** every tool, the agent skill, and
  the language reference now describe SpaceLaw, the one automatic memory
  system on every target. There is nothing to choose or configure, and
  you still write no memory code.
- Editor guidance now names `velocodex-vscode-0.4.0.vsix`, and the guide
  explains the memory diagnostics (`--explain-memory`,
  `--memory-diagnostic=json`, `--stats=memory`) and that the old memory
  options are gone.
- Requires Velocodex 0.4.0 or newer.

## v0.2.0

Velocodex MCP is now direct and easy to use. Instead of searching through
documentation and guessing what exists, your AI assistant can call the exact
tool it needs.

### What's new

- **10 direct tools, no searching:** setup, install, tutorial, syntax,
  guide, package list, agent skill, skill setup, runnable examples, and
  common traps.
- **A complete Velocodex agent skill:** copy `skills/velocodex/` into your
  AI agent and it learns how to write, fix, and ship Velocodex code.
- **Live package list:** package names are read directly from the official
  Velocodex registry every time, so new packages appear automatically.
  Only the package names are shown — no guessing, no outdated lists.
- **Ready-to-run examples:** whole Velocodex programs your assistant can
  copy, run, and adapt.
- **Common mistakes explained:** clear help for the errors and pitfalls
  people hit most often.
- **Up to date with Velocodex 0.3.2:** includes `show(x)`, platform blocks,
  per-project packages, global packages for single scripts, package types,
  extension commands, and the one-import UI window API.

### Removed

- The old blind documentation search is gone. If a tool is called by its
  old name, the server now replies with the list of the 10 current tools.

### Downloads

Prebuilt binaries are included for Windows x64, Linux x64, and Linux ARM64.
Point your MCP client at the binary for your platform and restart the
client — the 10 tools appear automatically.
