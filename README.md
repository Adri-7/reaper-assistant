# REAPER Assistant

Connect a local MCP client to REAPER, the digital audio workstation from Cockos. Two MCP servers work with the active REAPER project. [Official REAPER website](https://www.reaper.fm/)

- **TwelveTake** organizes tracks and buses, renames tracks and takes, and inspects routing and loaded FX.
- **Reaper Daemon** generates MIDI grooves and parts, humanizes takes, and searches REAPER's plugin cache.

The setup skill installs the bridges once and configures the MCP servers for each song folder. REAPER loads the bridges at startup, and your client starts the servers when you open a session for the song. The end-to-end setup was tested with Codex on Windows. [Other local MCP clients](.agents/skills/init-reaper-project/references/clients.md)

## Quick start

Install REAPER on the same computer as your MCP client and launch it once before running the setup. [Download REAPER](https://www.reaper.fm/download.php)

1. **Get the skill.** Clone with the pinned Reaper Daemon submodule, then open the resulting `reaper-assistant` folder in your client.

   ```sh
   git clone --recurse-submodules https://github.com/Adri-7/reaper-assistant.git
   ```

   To install just the skill with [the Skills CLI](https://www.skills.sh/docs/cli), run this from the song folder with Node.js 22.20 or later. Choose your client when prompted. The skill uses a standalone Reaper Daemon checkout when needed.

   ```sh
   npx skills add https://github.com/Adri-7/reaper-assistant --skill init-reaper-project
   ```

2. **Run the setup.** Ask your client to run [`init-reaper-project`](.agents/skills/init-reaper-project/SKILL.md) for the song folder. In Codex, for example, enter `Use $init-reaper-project to set up D:/Music/My Song`. [Manual bridge installation](.agents/skills/init-reaper-project/references/install.md)
3. **Open a session in the song folder.** If the song exists, open it in REAPER and ask both servers to read the active project and compare its tracks. Restart REAPER first if a bridge was installed. If the song has yet to be created, just open a local session in its folder.

## Credits

- TwelveTake REAPER MCP by TwelveTake Studios. [Upstream repository](https://github.com/TwelveTake-Studios/reaper-mcp)
- Reaper Daemon by David Russell (wretcher207). [Upstream repository](https://github.com/wretcher207/reaper-daemon)

## License

REAPER Assistant is available under the [MIT License](LICENSE). The MCP servers are distributed under their respective upstream licenses.
