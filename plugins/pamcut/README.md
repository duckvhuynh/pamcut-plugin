# Pamcut

Make and edit animated map videos with [Pamcut](https://pamcut.com) by asking Claude: travel routes between cities,
highlighted countries and provinces, property and amenity locations, geography and history explainers, event maps,
wedding or trip maps. Claude builds the project in your Pamcut account and gives you a link to open it in the Pamcut
editor, where you watch it and export the video.

## What this plugin contains

- **The `pamcut` skill** (`skills/pamcut/`): instructions and reference files that tell Claude how to plan a map
  video for its audience (real estate, creators, planning, marketing, news, education, personal stories) and how to
  use the Pamcut tools correctly. All of its guidance is in these files; it does not load instructions from a server.
- **The Pamcut connector** (`.mcp.json`): a remote MCP server at `https://app.pamcut.com/api/mcp/directory`, the
  same one as the Pamcut connector in Claude's connector directory. Nothing is installed or run on your machine; the
  plugin has no hooks, scripts or local programs.

The plugin does not generate audio, images or video with AI models. Claude writes the narration script and captions;
you generate the voice in the Pamcut editor if you want one.

## Install

In Claude Code:

    /plugin install pamcut --marketplace duckvhuynh/pamcut-plugin

On claude.ai, add Pamcut from the plugin directory.

## Sign in

After installing, connect your Pamcut account once. In Claude Code run `/mcp`, choose `plugin:pamcut:pamcut`, then
Authenticate. On claude.ai, connect Pamcut when Claude asks. A browser window opens on Pamcut; sign in and choose
Allow (read only, or read and write). No token is stored in the plugin files, and you can disconnect at any time in
Pamcut Settings, MCP.

## What is sent where

The plugin talks only to Pamcut (`app.pamcut.com`). When Claude uses a Pamcut tool it sends what that tool needs:
project titles and document edits, place names you ask for (to look up coordinates), and media you choose to import.
Pamcut stores your projects and media in your account. The map editor itself renders and exports the video in your browser; the server does not render video.

See the [privacy policy](https://pamcut.com/privacy) and [terms](https://pamcut.com/terms).

## Example requests

- "Make a 9:16 video of a road trip from Hanoi to Ha Long Bay, about 20 seconds."
- "Highlight the provinces of the Mekong Delta and add a title for each one."
- "Open my project 'Da Nang villa' and add an English narration script with captions."

## Support

Email [hello@pamcut.com](mailto:hello@pamcut.com) for support, privacy questions and data requests. Guides:
[pamcut.com/help](https://pamcut.com/help). Issues with this plugin:
[github.com/duckvhuynh/pamcut-plugin/issues](https://github.com/duckvhuynh/pamcut-plugin/issues).
