# Configure a local MCP client

Run the client on the same computer as REAPER. Register these local `stdio` servers for the song folder. Use the verified executable paths where needed and preserve any working project settings.

| Server name | Command | Arguments |
| --- | --- | --- |
| `twelvetake` | `uvx` | `twelvetake-reaper-mcp` |
| `reaper_daemon` | `python` | The absolute path to `reaper_mcp.py` in the checkout used by the REAPER bridge |

## Codex

- Use `AGENTS.md` for project instructions and merge the [TOML template](../assets/config.toml) into the song folder's `.codex/config.toml`.
- If the folder is already a local project in Codex, identify it by its working folder and tell the user its sidebar label. Otherwise open the song folder as a local project. Start a new chat there and let the user approve project trust if prompted. [Codex projects and chats](https://learn.chatgpt.com/docs/projects)

## Claude Code

- Use `CLAUDE.md` for project instructions, or update the existing `AGENTS.md` if Claude Code is configured to read it. Use the two command and argument pairs above as `stdio` entries under `mcpServers` in the song folder's `.mcp.json`.
- Start Claude Code from the song folder and let the user approve the project servers if prompted. Use `/mcp` to check that both servers are available before testing the REAPER connection. [Claude Code project-scoped MCP](https://code.claude.com/docs/en/mcp#project-scope) · [Project instructions](https://code.claude.com/docs/en/memory)

## Other clients

Use the client's project instructions and local MCP configuration format. Scope both servers to the song folder. If the client lacks project-scoped `stdio` configuration, explain the limitation before suggesting a user-wide setup. Open a fresh local session with the song folder as its working directory.
