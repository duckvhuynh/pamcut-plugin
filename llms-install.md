# Installing the Pamcut MCP server (for AI agents such as Cline)

Pamcut (https://pamcut.com) is a browser editor for animated map videos. Its MCP server is hosted by Pamcut: it is a
remote server, so there is nothing to clone, build, install or run on this machine. No npm package, no Docker
image, no API key and no environment variable. The user signs in to Pamcut once in their browser (OAuth).

The `plugins/pamcut` folder in this repository is a plugin for Claude Code, Codex and Antigravity. Cline does not
need it; follow only the steps below.

## Server details

| | |
|---|---|
| URL | `https://app.pamcut.com/api/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth 2.1 per the MCP authorization spec (dynamic client registration, PKCE). Scopes: `projects:read`, `projects:write` |
| Account | A Pamcut account (https://app.pamcut.com) |
| Official MCP Registry name | `com.pamcut/pamcut` |

## Step 1: add the server to Cline's MCP settings

Read the user's existing `cline_mcp_settings.json` first and keep every server already in it. Add one entry under
`mcpServers`:

```json
{
  "mcpServers": {
    "pamcut": {
      "type": "streamableHttp",
      "url": "https://app.pamcut.com/api/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

- If you were given a server name (Cline's MCP Marketplace uses `github.com/duckvhuynh/pamcut-plugin`), use it as
  the key instead of `pamcut`.
- Do not add a `command`, `args`, `headers` or token. Cline obtains and stores the OAuth token itself.
- With the Cline CLI you can add the same entry with
  `cline mcp add pamcut --transport streamableHttp https://app.pamcut.com/api/mcp --yes`.

## Step 2: sign in

Until the user signs in, the server answers `401 Unauthorized` (`Missing Authorization header`). This is expected.

1. Ask the user to start the sign-in:
   - Cline in VS Code: open Cline's MCP Servers view, find the Pamcut server under the installed servers and click
     **Authenticate**.
   - Cline CLI: run `cline mcp` in a terminal, choose **Authorize OAuth**, then the Pamcut server.
2. A browser window opens on `app.pamcut.com`. The user signs in to Pamcut and chooses **Allow**.
   They can grant read only (`projects:read`) or read and write (`projects:read` and `projects:write`). Creating
   or editing projects needs read and write.
3. Cline reports that authorization completed and saves the token in its MCP settings. The Cline CLI loads the
   server's tools when a new task starts.

You cannot complete this step for the user: wait for them to say they have signed in.

## Step 3: check that it works

Call the `projects_list` tool with:

```json
{ "limit": 5 }
```

A working connection returns `data` (the user's projects, most recently updated first, each with an `editorUrl`;
empty for a new account) and `page`. Tell the user how many projects you found.

## What the server can do

The tools let an agent list, read, create and edit the user's Pamcut map-video projects: `projects_list`,
`projects_get`, `document_get`, `projects_create`, `document_patch`, `places_search`, `regions_search`,
`catalog_list`, `templates_list`, `assets_*`, `narration_*` and others. Before building or editing a video, call
`reference_get` with topic `routing`, as the server's own instructions say. Every project has an `editorUrl`; the
user opens it in the Pamcut editor to watch and export the video. The server does not render video files.

## Troubleshooting

- `401 Unauthorized` after adding the server: the user has not signed in yet (Step 2).
- `INSUFFICIENT_SCOPE` when creating or editing: the user granted read only. Ask them to authenticate again and
  choose read and write.
- To disconnect, the user removes Pamcut in Pamcut Settings, MCP, or deletes the entry from `cline_mcp_settings.json`.

Support: hello@pamcut.com · Privacy: https://pamcut.com/privacy · Terms: https://pamcut.com/terms
