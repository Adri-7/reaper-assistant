# Install the REAPER bridges

## First-time prerequisites

- Install [REAPER](https://www.reaper.fm/download.php) if needed and launch it once to create its resource directory. In REAPER, use **Options → Show REAPER resource path in explorer/finder** to find the directory if the installation is portable or the location is unclear. On a standard Windows installation it is `%APPDATA%\REAPER`.
- Run `uvx --version` and `python --version`. Install [uv and uvx](https://docs.astral.sh/uv/getting-started/installation/) if missing. Use a working Python 3.10 or newer. If `python` fails or resolves to a Windows Store alias, look up an installed interpreter with `uv python find --offline '>=3.10'` and run its full path with `--version`. If needed, install one with `uv python install '>=3.10'` and resolve its path again. [Manage Python with uv](https://docs.astral.sh/uv/guides/install-python/)
- Install [Git](https://git-scm.com/install/) if a Daemon checkout needs to be initialized or cloned. Reuse a complete checkout when available.

These Windows examples use PowerShell. If an executable on `PATH` is unusable or it resolves differently in Codex, use the verified path in the install command and in the song configuration. In PowerShell, invoke a quoted executable path with `&`.

## TwelveTake

The end-to-end setup was tested with TwelveTake 1.11.0. The command below lets `uvx` resolve the package version.

Look for the TwelveTake startup block and the bridge file it loads, normally `Scripts/reaper_mcp_bridge.lua`. If the bridge is already configured to start with REAPER, skip installation. Use the following command for a fresh setup.

```powershell
uvx twelvetake-reaper-mcp --install-bridge --autostart
```

For an existing ReaPack installation without startup configured, use `uvx twelvetake-reaper-mcp --autostart`. For a portable install, pass the actual `Scripts` directory to `--install-bridge`. [TwelveTake installation](https://github.com/TwelveTake-Studios/reaper-mcp#installation)

## Reaper Daemon

Choose the checkout first. Select the directory that should serve both the REAPER bridge and the Codex MCP server.

### From the guide repository

Run `git submodule update` from the repository root if the pinned submodule is missing or incomplete. Resolve the path after the checkout is available.

```powershell
git submodule update --init -- vendor/reaper-daemon
$daemonDir = (Resolve-Path -LiteralPath 'vendor/reaper-daemon').Path
```

### With the standalone skill

Reuse an existing official checkout by setting `$daemonDir` to its absolute path. For a new installation, use a directory outside the skill and the song folder. The standard Windows location is `%LOCALAPPDATA%/ReaperDaemon`. Use `git clone` only when that destination is absent.

```powershell
$daemonDir = Join-Path $env:LOCALAPPDATA 'ReaperDaemon'
if (!(Test-Path -LiteralPath $daemonDir)) {
    git clone https://github.com/wretcher207/reaper-daemon.git "$daemonDir"
}
```

### Install the chosen bridge

Check that the selected checkout contains `setup/install.py` and `reaper_mcp.py`. If the destination exists without those files, choose another path. To check a previous installation, look for the managed Daemon block in `Scripts/__startup.lua` under REAPER's resource directory. The `BRIDGE_DIR` in that block should point to the `bridge` folder of the chosen checkout. Account for any `REAPER_DAEMON_ROOT` override in the MCP configuration.

```powershell
python "$daemonDir/setup/install.py"
```

For a nonstandard REAPER resource directory, pass `--resource-dir` with that directory to `setup/install.py`. Use the absolute path to `$daemonDir/reaper_mcp.py` in the song's MCP configuration. If you move the checkout, rerun the installer from its new location and update that MCP path.

## Confirm startup

Inspect `Scripts/__startup.lua` after installation and confirm that both bridge targets exist. Restart REAPER once to load the bridges. They load on later REAPER launches, including after a computer restart. The MCP client launches the servers for the song session. If Reaper Daemon reports `BRIDGE_NEVER_LOADED`, check the startup block, selected checkout, and whether REAPER restarted after installation.

For macOS, Linux, or nonstandard REAPER installations, follow the upstream guides. A standalone Daemon checkout can use `~/reaper-daemon` on macOS or Linux. [TwelveTake](https://github.com/TwelveTake-Studios/reaper-mcp#installation) · [Reaper Daemon](https://github.com/wretcher207/reaper-daemon/blob/main/INSTALL.md)
