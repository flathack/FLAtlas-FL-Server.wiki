# Backups

**Backups** (administrator or higher) backs up all accounts of the selected server and restores them.

![Backups page](images/backups.png)

## Saved backups

Each row is a backup with time, kind, who created it and how many accounts and characters it contains.

| Kind | Created |
| --- | --- |
| **Manual** | With **Back up now**. Kept until you delete it. |
| **Daily** | Automatically once a day. The server deletes older ones by itself. |
| **Before restore** | Automatically, before a backup is restored. |

Buttons:

* **Open** shows the contents: each account with its characters.
  * **Restore whole account** resets all characters of the account to the state of the backup. Characters that came into the account later are kept and named in the result. If the account would then have more than five characters, the restore is refused and nothing changes. Characters renamed since the backup are skipped, so no character exists twice.
  * **Restore** next to a character resets only that one. A character that was renamed since the backup is not restored.
  * If the account is online, it says "online, disconnect first"; if the account no longer exists, it cannot be restored.
* **Download** downloads the backup as a ZIP, to keep it on another drive.
* **Delete** removes the backup for good.

## Daily backup

* **Back up all accounts once a day** – on by default.
* **How many daily backups to keep** – 1 to 365, default 14.

Before every restore, the server saves the current state. In addition there are the states saved after every logout, which you use with **Reset** under [[Accounts]] and [[Characters]].

The backups are stored in the server's data folder. What else you should back up is described in [Data and Security](https://github.com/flathack/FLAtlas-FL-Server/wiki/Data-and-Security).
