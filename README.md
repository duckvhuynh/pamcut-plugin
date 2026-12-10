# Pamcut plugin for Claude Code, Codex and Antigravity

The `pamcut` skill plus the Pamcut connector (https://app.pamcut.com/api/mcp/directory), for making and editing
[Pamcut](https://pamcut.com) map videos from an AI agent. The plugin lives in [`plugins/pamcut`](plugins/pamcut);
its [README](plugins/pamcut/README.md) explains what it does and what it sends.

## Install

Claude Code:

    /plugin install pamcut --marketplace duckvhuynh/pamcut-plugin

Codex:

    codex plugin marketplace add duckvhuynh/pamcut-plugin
    codex plugin add pamcut@pamcut

Antigravity: clone this repository, then `agy plugin install ./pamcut-plugin/plugins/pamcut`.

Then sign in once: in Claude Code run `/mcp`, choose `plugin:pamcut:pamcut` and Authenticate; in Codex run
`codex mcp login pamcut`; in Antigravity open `/plugin`, Installed, `pamcut`, Sign in. No token is stored in these
files.

## Source

The skill files are generated from the Pamcut API with its directory profile: the text the directory connector
serves, without voice generation, and with every topic linked to the file bundled here instead of loaded from the
server. Edit them in the API, not here. The full package, with voice generation, is downloadable from Pamcut
Settings, MCP.
