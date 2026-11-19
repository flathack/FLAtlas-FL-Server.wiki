# Admin-Zugänge

**Admin-Zugänge** (nur Inhaber) verwaltet die Logins der Web-Verwaltung. Sie gelten für alle Server auf diesem PC. Mit Spielerkonten haben sie nichts zu tun.

![Seite Admin-Zugänge](images/admins.png)

## Liste

Benutzername, **Rolle**, **Status** (aktiv oder deaktiviert) und **Letzte Anmeldung**.

## Neuer Zugang

**Neuer Zugang** fragt nach Benutzername, Passwort (mindestens 10 Zeichen) und Rolle:

* **Zuschauer** – sieht den Status.
* **Moderator** – trennt und sperrt befristet.
* **Administrator** – verwaltet Konten und Einstellungen.
* **Inhaber** – zusätzlich die Zugänge.

Die genauen Rechte stehen unter [[Rollen und Rechte|Rollen-und-Rechte]]. Gib jedem nur die Rolle, die er braucht.

## Bearbeiten und Löschen

* **Bearbeiten** ändert die Rolle, setzt ein neues Passwort (leer = unverändert) oder **deaktiviert** den Zugang. Ein deaktivierter Zugang kann sich nicht anmelden, bleibt aber erhalten.
* **Löschen** entfernt den Zugang.

Jede Änderung steht im [[Änderungsverlauf]] unter **Verwaltung**. Sein eigenes Passwort ändert jeder unter [[Mein Zugang|Mein-Zugang]].

Passwörter speichert die Verwaltung nur als PBKDF2-Prüfwert, nie im Klartext.
