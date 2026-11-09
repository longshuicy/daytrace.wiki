`daytrace mcp` lets an AI assistant answer questions about your day from the data daytrace already keeps on
your Mac. It has four tools:

| Tool | Answers |
|---|---|
| `at` | What was I doing around 2:30 yesterday? |
| `summary` | Totals for a day, week, month, or date range: active time, meetings, projects, what shipped |
| `search` | Keyword search over Granola notes, commit/mail/meeting subjects, and saved write-ups |
| `note` | The full text of one Granola note |

The server is a **local stdio server**. The assistant app starts `daytrace mcp` itself and talks to it over
stdin and stdout. Nothing listens on a port, and nothing is reachable from outside your Mac.

| Client | Works? | How |
|---|---|---|
| Cursor | Yes | `~/.cursor/mcp.json` |
| Claude Code | Yes | `claude mcp add` |
| Claude Desktop (chat) | Yes, no admin needed | `claude_desktop_config.json` |
| ChatGPT | No | ChatGPT only connects to remote HTTPS servers ([why](#chatgpt)) |

## Before you start

1. **Install and initialize daytrace.** See [setup](https://github.com/longshuicy/daytrace/blob/main/docs/setup.md). Check that `daytrace today` shows your day.
2. **Turn the knowledge base on.** This is your approval step. Until you run it, every tool returns an error.

   ```bash
   daytrace kb enable
   ```

   Whatever a tool returns goes to the assistant's model provider. That includes window titles, mail subjects,
   and note text. Private time comes back only as a start and an end, and Slack permalinks are left out. A copy
   of every result is kept in `~/.daytrace/audit/mcp/`.
3. **Find the full path to `daytrace`.** Desktop apps start with a short `PATH` that usually doesn't include
   `~/.local/bin`, so give them the full path:

   ```bash
   which daytrace        # e.g. /Users/you/.local/bin/daytrace
   ```

   Replace `/Users/you/.local/bin/daytrace` below with what this prints.
4. **Optional: test the server yourself.**

   ```bash
   printf '%s\n' '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{}}' \
     '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"summary","arguments":{}}}' \
     | daytrace mcp
   ```

   You should get two JSON lines back. The second one holds today's totals.

## Cursor

Edit `~/.cursor/mcp.json` for every project, or `.cursor/mcp.json` for one project. Create the file if it
doesn't exist, and add `daytrace` next to any servers already in it:

```json
{
  "mcpServers": {
    "daytrace": {
      "command": "/Users/you/.local/bin/daytrace",
      "args": ["mcp"]
    }
  }
}
```

Open **Cursor Settings → MCP** (or **Tools & Integrations**). daytrace should show up with a green dot and four
tools. If it doesn't, toggle it off and on.

## Claude Code

To make it available in every project:

```bash
claude mcp add --scope user daytrace -- /Users/you/.local/bin/daytrace mcp
claude mcp get daytrace          # should say: Status: ✔ Connected
```

To share it with a project instead, use `--scope project`. That writes the same block into the project's
`.mcp.json`. The tools load in **new** sessions, so start one and ask "what did I work on this week?"

To remove it:

```bash
claude mcp remove daytrace -s user
```

## Claude Desktop (chat)

On a Team or Enterprise plan, only an organization Owner can add connectors under **Settings → Connectors**.
You don't need one for daytrace. Claude Desktop also starts **local** servers listed in a config file in your
own Library folder, and editing that file needs no admin rights.

1. Open the config file. Either go to **Claude → Settings → Developer → Edit Config**, or open it directly:

   ```bash
   open -e ~/Library/Application\ Support/Claude/claude_desktop_config.json
   ```

   Back it up first:

   ```bash
   cp ~/Library/Application\ Support/Claude/claude_desktop_config.json{,.bak}
   ```

2. Add `daytrace` under `mcpServers`. Keep any entries already there, and keep the commas valid:

   ```json
   {
     "mcpServers": {
       "daytrace": {
         "command": "/Users/you/.local/bin/daytrace",
         "args": ["mcp"]
       }
     }
   }
   ```

3. **Quit Claude completely** (⌘Q, not just closing the window) and reopen it. daytrace should be listed in the
   chat's tools menu (the sliders icon under the message box).

Notes:

- Servers in this file run only in the **Claude Desktop app**. They don't appear on claude.ai in a browser or in
  the mobile apps.
- If the app reports that daytrace failed to start, check
  `~/Library/Logs/Claude/mcp-server-daytrace.log`. The usual causes are a wrong path or a JSON typo. To check
  the JSON:

  ```bash
  python3 -m json.tool ~/Library/Application\ Support/Claude/claude_desktop_config.json
  ```

### The same trick for remote (HTTP) servers

The config file accepts only local commands, not URLs. To add a **remote** MCP server without an admin, for
example a team server at `https://mcp.example.org/mcp`, run the `mcp-remote` bridge as the local command. It
needs Node.js (`npx`). It starts locally, connects to the URL, and handles the OAuth sign-in in your browser:

```json
{
  "mcpServers": {
    "team-server": {
      "command": "npx",
      "args": [
        "-y", "mcp-remote",
        "https://mcp.example.org/mcp",
        "33418",
        "--callback-path", "/callback",
        "--transport", "http-only",
        "--static-oauth-client-info", "{\"client_id\": \"team-server-mcp\"}"
      ]
    }
  }
}
```

- `33418` is the local port for the OAuth callback. Give each server that signs in at the same time its own
  port.
- Drop `--static-oauth-client-info` if the server supports dynamic client registration. If it doesn't, ask the
  server's maintainer for the client id.
- For a server that takes a token header instead of OAuth, use `--header-file /path/to/headers.txt`.

daytrace doesn't need any of this, because it's already local.

## ChatGPT

**Not supported.** ChatGPT, including the desktop app, can't start a program on your Mac. Its custom
connectors (Settings → Apps & Connectors → Advanced → Developer mode) only accept a **remote HTTPS URL**, and
depending on your plan or workspace an admin may need to turn developer mode on. `daytrace mcp` has no HTTP
mode.

Making it work would mean adding an HTTP mode and then exposing your Mac to the internet through a tunnel
(ngrok, Cloudflare Tunnel, or OpenAI's MCP tunnel). That publishes your activity history, mail subjects, and
meeting notes at a public address, so we don't recommend it. Use Claude Desktop, Claude Code, or Cursor
instead.

## Troubleshooting

| Symptom | Fix |
|---|---|
| Tools return "The daytrace knowledge base is off" | Run `daytrace kb enable` |
| Tools return "run `daytrace init` first" | Run `daytrace init`, then `daytrace sync` |
| Server shows red or failed in the app | Use the full path to `daytrace` (from `which daytrace`), then restart the app |
| Data looks stale | `daytrace sync`, or `daytrace agent install` to sync every 10 minutes |
| Want to see exactly what was sent | Look in `~/.daytrace/audit/mcp/` |
