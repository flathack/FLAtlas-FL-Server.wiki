# Admin Logins

**Admin logins** (owner only) manages the logins of the web administration. They apply to all servers on this PC and have nothing to do with player accounts.

![Admin logins page](images/admins.png)

## List

User name, **Role**, **Status** (active or disabled) and **Last login**.

## New login

**New login** asks for a user name, a password (at least 10 characters) and a role:

* **Viewer** – sees the status.
* **Moderator** – disconnects and bans for a limited time.
* **Administrator** – manages accounts and settings.
* **Owner** – also the logins.

The exact permissions are listed in [Roles and Permissions](https://github.com/flathack/FLAtlas-FL-Server/wiki/Roles-and-Permissions). Give everyone only the role they need.

## Edit and delete

* **Edit** changes the role, sets a new password (empty = unchanged) or **disables** the login. A disabled login cannot log in but is kept.
* **Delete** removes the login.

Every change is recorded in the [Change History](https://github.com/flathack/FLAtlas-FL-Server/wiki/Change-History) under **Administration**. Everyone changes their own password under [My Login](https://github.com/flathack/FLAtlas-FL-Server/wiki/My-Login).

The administration stores passwords only as a PBKDF2 hash, never in plain text.
