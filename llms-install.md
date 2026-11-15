# Installing the PCBEditor MCP server (for AI agents such as Cline)

PCBEditor is a hosted (remote) MCP server. There is nothing to download, build or run locally:
no npm, pip or Docker package. Setup is one config entry plus a sign-in.

## 1. Add the server

Add this entry to the MCP settings file (in Cline: MCP Servers → Configure → `cline_mcp_settings.json`):

```json
{
  "mcpServers": {
    "pcbeditor": {
      "type": "streamableHttp",
      "url": "https://mcp.pcbeditor.com/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

Keep `"type": "streamableHttp"`. Without it the client may try the older SSE transport.

## 2. Sign in

The server uses OAuth 2.1. On first connection the client opens a browser window: sign in with a
PCBEditor account (free at https://pcbeditor.com) and approve the connection. In Cline, if the
browser does not open by itself, use the server's authorize/authenticate action in the MCP Servers
panel (or `cline mcp` in the CLI).

Alternative for clients without OAuth: create a personal access token in PCBEditor under
Profile → AI tools and send it as a header. Never commit the token to a repository.

```json
{
  "mcpServers": {
    "pcbeditor": {
      "type": "streamableHttp",
      "url": "https://mcp.pcbeditor.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_PCBEDITOR_TOKEN"
      }
    }
  }
}
```

## 3. Check it works

After sign-in the server lists tools such as `design_board`, `get_job`, `run_drc`, `edit_board`,
`route_board` and `export_board`. Try: "Design a 2-layer board for an ESP32-C3 temperature and
humidity sensor powered from USB-C." `design_board` returns a job id; poll `get_job` until the
status is `done`, and if it is `needs_input`, ask the user the question and call
`answer_question`.

Documentation: https://pcbeditor.com/mcp
