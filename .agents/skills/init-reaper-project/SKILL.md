---
name: init-reaper-project
description: Set up or update a REAPER song folder for Codex or another local MCP client. Install missing TwelveTake and Reaper Daemon prerequisites and bridges, configure the folder, and verify both servers in a local session.
---

Identify the song root and the local MCP client from the request or context. Ask for the folder if it is unclear. Use the current client when the user has not specified one.

## Check and install prerequisites

- Check that REAPER has run at least once. Find its resource directory and inspect `Scripts/__startup.lua` before installing either bridge. Read the [installation reference](references/install.md) for prerequisites, commands, and how to recognize an existing installation.
- Check that `uvx` and Python actually run. Choose a Daemon checkout in this order, verifying that it contains `reaper_mcp.py` and `setup/install.py`.
  1. The path in the song's existing Daemon MCP configuration.
  2. The pinned `vendor/reaper-daemon` in the guide repository, when this skill is running from that checkout. Find the repository relative to this skill file. Initialize the submodule if needed before trying a standalone checkout.
  3. A standalone checkout. Check `%LOCALAPPDATA%/ReaperDaemon` on Windows or `~/reaper-daemon` on macOS and Linux, or use the path the user provides.
- Use the same checkout for the MCP server and the bridge that REAPER loads. If REAPER is already set up to load a different checkout, flag the mismatch and confirm the intended checkout before changing the existing bridge or server entry.
- A full setup includes first-time installation. Run the applicable prerequisite and bridge install commands for missing components, using the available permissions. Skip working installations and honor requests limited to configuration or diagnosis. If a permission, download, or interactive step blocks progress, explain the blocker, give the exact remaining command or UI action for this machine, and resume verification when it is complete.

## Configure the song folder

- Use the [project instructions template](assets/AGENTS.md) in the client's project instructions file. Preserve existing instructions unless the user asks for replacement. Fill in instruments, MIDI kit mapping, and musical direction from known information. Leave unknown details open.
- Follow the [client setup reference](references/clients.md) to register `twelvetake` and `reaper_daemon` as local `stdio` servers scoped to the song folder. Use verified executables and the selected checkout. Use absolute executable paths if the client resolves commands differently from the shell. Preserve unrelated settings and working entries. Flag a conflicting or duplicate REAPER server before changing its entry. If an executable or path remains unknown, complete the other settings and report the pending entry.
- Validate the configuration in the client's format and verify the executable and script paths before starting the session.

## Start a local session and verify both servers

- Use the song root as the working folder for the local client. Identify an existing client project by its path and give the user its actual label if one is available. Follow the client-specific guidance for opening the session and approving any trust prompt. [Client setup reference](references/clients.md)
- If the user has yet to create or save the song in REAPER, or the folder has no saved song and the user has identified no open session for it, tell the user to open a session in the configured song folder. Defer live verification until there is an intended REAPER tab to check.
- If the song already exists, open its tab in REAPER. Restart REAPER first if a startup bridge was installed or changed and coordinate that restart with the user if a session is open. The bridges load when REAPER starts. The local client launches the MCP servers for the song session.
- If the user explicitly asks you to create a session and the controls are available, start one in the song folder. Otherwise tell the user where to start it and give them the read-only prompt below.

  > Use `twelvetake` and then `reaper_daemon` to identify the active REAPER project and compare its tracks in order. Report the project name and track count from each server, with the REAPER master track reported separately. Make no edits.

- Run the live check in the song session or read its result when available. Check the project path if either server exposes it. Compare the ordered lists of regular tracks. TwelveTake reports the master separately, and Reaper Daemon may include a row marked `is_master: true` in its track list. Exclude that flagged row, keeping any regular track named `MASTER`. Setup is verified when both servers identify the intended project and the regular track lists agree.
- If verification fails, identify whether the song configuration did not load, the MCP server did not start, the bridge is not running, the active tab is wrong, or the regular track lists differ. Fix what is in scope and retry the read. If a step still needs user action, report what passed and what remains pending.
