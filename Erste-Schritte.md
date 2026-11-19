# Erste Schritte

## 1. Inhaber-Zugang anlegen

Beim allerersten Aufruf von **http://127.0.0.1:8080/** fragt die Verwaltung nach Benutzername und Passwort für den **Inhaber**. Der Inhaber darf alles, auch weitere Zugänge anlegen. Das geht nur vom selben PC aus.

Später meldest du dich auf dieser Seite an:

![Anmeldung](images/login.png)

Nach einigen falschen Passwörtern sperrt die Verwaltung weitere Versuche für kurze Zeit.

## 2. Server prüfen

Unter [[Server]] steht der erste Server `main`. Er läuft, sobald die Verwaltung läuft. Unter [[Einstellungen]] gibst du ihm einen Namen, eine Beschreibung und auf Wunsch ein Passwort. Spielerzahl, Spielport, Spielversion und Spieldaten gelten nach einem Neustart des Servers.

## 3. Im Spiel verbinden

1. Freelancer starten und **Multiplayer** wählen.
2. Der Server erscheint in der Liste, wenn Spiel und Server im selben LAN sind.
3. Erscheint er nicht, die **LAN-Adresse des Server-PCs** und den Spielport eingeben, zum Beispiel `192.168.0.10:2302`.

`127.0.0.1` funktioniert nicht, auch nicht auf demselben PC: Das Netzwerkverfahren des Spiels lauscht nur auf echten Netzwerkkarten.

Alle Spieler brauchen dieselben Spieldaten wie ihr Server, also bei einem Mod auch dieselbe Mod-Installation.

## 4. Das Team einrichten

* Unter [[Admin-Zugänge]] legst du Logins für Helfer an, als Zuschauer, Moderator oder Administrator.
* Unter [[Konten]] gibst du Spielerkonten eine **Spielrolle**, damit sie im Spiel Moderations- oder Adminbefehle nutzen können.

Was welche Rolle darf, steht unter [[Rollen und Rechte|Rollen-und-Rechte]].

## 5. Den Server gestalten

* [[Spielstart]]: Willkommensnachricht, Startschiff, Startbasis und Startgeld.
* [[Nachrichten]]: Servernachricht beim Anmelden und wiederkehrende Ankündigungen.
* [[Spielmechaniken]]: Kopfgeld, Duelle, Lager, Arena, Rennen und mehr.
* [[Backups]]: Das tägliche Backup ist schon eingeschaltet.

## 6. Aus dem LAN verwalten (optional)

Die Verwaltung ist zunächst nur auf dem Server-PC erreichbar. Unter [[Server]] → **Web-Verwaltung** stellst du die Adresse auf `0.0.0.0`, dann ist sie im ganzen LAN erreichbar. Sie nutzt unverschlüsseltes HTTP; gib sie nie ins Internet frei.
