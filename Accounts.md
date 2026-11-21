# Accounts

**Accounts** (moderator or higher) shows all player accounts of the selected server. An account is created when a player logs in for the first time; it is tied to the account ID of their game. An account has up to five characters.

![Accounts page](images/accounts.png)

The search field filters by account ID and character names.

## Status

* **online / offline**
* **banned** or **banned until …**, with the reason below
* **Game admin** or **Moderator** if the account has a game role

## Actions

| Button | Who | Effect |
| --- | --- | --- |
| **Note** | moderator or higher | Free text about the account (up to 2000 characters), for example "warned for spawn camping". Only visible in the administration. |
| **Disconnect** | moderator or higher | Kicks the player from the server if they are online. |
| **Ban / Unban** | moderator or higher | Ban with length and reason. Moderators ban for at most 30 days; only an administrator sets or lifts permanent bans. |
| **Reset** | administrator or higher | Resets **all characters** of the account to an earlier state. See below. |
| **Game role** | administrator or higher | **Regular player**, **Moderator** or **Administrator** in the game. See [Roles and Permissions](https://github.com/flathack/FLAtlas-FL-Server/wiki/Roles-and-Permissions). |
| **Delete** | administrator or higher | Removes the account and all its characters for good. Offline only. |

## Reset to an earlier state

The server keeps a copy of the account every time the player logs out, in addition to the [[Backups]] and the copies made before every change. **Reset** shows these states with time and kind:

* After logout
* Backup / Daily backup
* Before a reset / Before restore

Pick a state and confirm. Characters that did not exist back then are kept and named in the result; if the account would then have more than five characters, nothing changes. The current state is saved first, so a reset can be undone. The account must be offline.

To reset a single character, use [[Characters]].
