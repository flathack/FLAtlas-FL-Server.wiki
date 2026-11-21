# Installation

## Requirements

* **Windows 10 or later**, or **Linux with Wine** (see [Linux](#linux) below).
* **An installed Freelancer.** The server copies the few files it needs from your own installation. The package itself contains no game files; you need your own copy of the game.
* **Network:** each server's game port must be reachable in the LAN (default **2302**, UDP). For players from the internet, also a port forwarding on the router.

## Download and extract

1. Download `FLAtlas-Server-v<version>-win-x86.zip` from the [latest release](https://github.com/flathack/FLAtlas-FL-Server/releases/latest).
2. Optionally check the checksum: the `…zip.sha256` file next to it holds the SHA-256 value.
   ```powershell
   Get-FileHash .\FLAtlas-Server-v0.2.0-win-x86.zip -Algorithm SHA256
   ```
3. Extract the ZIP into a folder of your choice, for example `C:\FLAtlas`. The folder needs write access, because the `data` folder is created inside it.

## Connect to the game

Double-click `Connect game.cmd`. It looks for Freelancer in `C:\Program Files (x86)\Microsoft Games\Freelancer` and copies the files it needs into the program folder. If your game is somewhere else, pass the folder:

```powershell
.\"Connect game.cmd" "D:\Games\Freelancer"
```

## Start

There are two ways:

| Way | When | How |
| --- | --- | --- |
| **Console window** | To try it out | Double-click `Start server.cmd`. The server runs as long as the window is open. |
| **Windows service** | Permanent operation | Double-click `Install service.cmd` and confirm the Windows prompt. The `FLAtlasServer` service then starts with Windows. `Remove service.cmd` takes it out again. |

Then open **http://127.0.0.1:8080/** in a browser on the same PC. Continue with [Getting Started](https://github.com/flathack/FLAtlas-FL-Server/wiki/Getting-Started).

## Linux

On Linux the same Windows server runs under **Wine**. Take `FLAtlas-Server-v<version>-linux-x86.tar.gz` from the [latest release](https://github.com/flathack/FLAtlas-FL-Server/releases/latest). It holds the program files and four scripts instead of the `.cmd` files.

**Requirements:** Wine with 32-bit support, and a Freelancer installation Wine can read. DirectPlay usually needs the Windows version: `winetricks directplay`. A separate Wine prefix for the server is best, so the service never shares a `wineserver` with a game you play on the same PC:

```bash
WINEPREFIX=~/.wine-flatlas wineboot -i
WINEPREFIX=~/.wine-flatlas winetricks directplay
```

**Install and start:**

```bash
tar -xzf FLAtlas-Server-v0.2.0-linux-x86.tar.gz
cd FLAtlas-Server-v0.2.0-linux-x86
WINEPREFIX=~/.wine-flatlas bash connect-game.sh "/path/to/Freelancer"
WINEPREFIX=~/.wine-flatlas bash start-server.sh
```

`start-server.sh` runs the server in the terminal; **Ctrl+C** stops all servers in order. For permanent operation set it up as a systemd service, run as your normal user with sudo:

```bash
sudo bash install-service.sh --prefix ~/.wine-flatlas
```

`systemctl status flatlas-server` shows the state, `sudo systemctl stop flatlas-server` stops it in order, `sudo bash remove-service.sh` removes the service. A restart from the administration is handled by the script or by systemd. The server log is in the administration as usual; `journalctl -u flatlas-server` shows the console output.

**Updating on Linux:** the built-in update is not available under Wine. Stop the server, extract the new package over the old folder (`tar -xzf FLAtlas-Server-v<version>-linux-x86.tar.gz --strip-components=1 -C <old folder>`) and start it again; the `data` folder and the game files in `bin` are kept.

Nothing of this has been tested on a real Linux machine yet. Feedback on the [FL Atlas Discord](https://discord.gg/fY9qweRWGn) is welcome.

## Firewall

On the first start, Windows asks whether `FLAtlasServer.exe` may use the network. Allow access for **private networks**, otherwise players in the LAN won't find the server. The administration itself first listens only on `127.0.0.1` and needs no rule.

## Updating

You install later versions from the administration on the [[Updates]] page. Accounts, settings and backups in the `data` folder are kept.

Up to v0.1.0 the scripts had German names (`Spiel verbinden.cmd`, `Server starten.cmd`, `Dienst installieren.cmd`, `Dienst entfernen.cmd`). From v0.2.0 on they are called as above; the new version removes the old files at its first start. A service set up with the old script keeps working.

## Uninstalling

1. If set up: run `Remove service.cmd` (on Linux `sudo bash remove-service.sh`).
2. Back up the `data` folder if you want to keep accounts and settings.
3. Delete the program folder.
