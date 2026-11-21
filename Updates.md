# Updates

**Updates** looks for new versions of FLAtlas Server in the GitHub releases and installs them. Administrators may check; only the owner may install and change the settings.

![Updates page](images/updates.png)

## Top: version and latest release

* **FLAtlas Server v…** is the installed version. **up to date** means there is nothing newer. **Update to v… available** means there is a new version.
* **Check now** asks GitHub right away. Below it you see when it last checked.
* Below that, the latest release with date, size and the **release notes**. **Release on GitHub** opens the release page.
* **Install update** (owner only, only when a new version exists). Under Wine on Linux the button is missing, because the built-in update is not available there; update by hand as described under [Installation](https://github.com/flathack/FLAtlas-FL-Server/wiki/Installation#linux).

## What happens during installation

1. The server downloads the package and verifies the **checksum** of the download.
2. It verifies the checksum of **every single file** in the package.
3. All servers are stopped, the program files are replaced, and everything restarts. **Players are disconnected.**

The page shows the progress: checking, downloading, installing, … is installed. If a step fails, the reason is shown here and the old version keeps running.

An update only contains this project's program files. The game's files and the accounts, settings and backups in the `data` folder stay as they are. Best install updates when few players are online, and announce them under [[Messages]].

## Changelogs

At the bottom, **Changelogs** lists what changed in each version, newest first. The newest version is open, the others open with a click; the installed version is marked **installed**. It is the same text as the release notes on GitHub and the `CHANGELOG.md` in the package.

## Settings

| Field | Meaning |
| --- | --- |
| **GitHub repository (owner/name)** | Where the updates come from, default `flathack/FLAtlas-FL-Server`. |
| **Check automatically once a day** | The administration checks by itself; a new version then shows as a hint in the menu. It never installs automatically. |
| **Offer pre-releases too** | Also offers releases marked as pre-release on GitHub. |

The check only asks the public GitHub API; no data about your server is sent.
