# Server

Die Seite **Server** zeigt alle Spielserver auf diesem PC. Jeder Server läuft als eigener Prozess mit eigenen Konten, Einstellungen und Backups. Admin-Zugänge und Team-Nachrichten gelten für alle Server.

![Seite Server](images/servers.png)

## Die Serverliste

| Spalte | Bedeutung |
| --- | --- |
| **Name** | Name des Servers, darunter der Spieldaten-Ordner (nur für Administratoren sichtbar). **gewählt** markiert den Server, den die übrigen Seiten gerade zeigen. |
| **Kennung** | Kurzer, fester Name, unter dem der Server seine Daten ablegt (`data\instances\<kennung>`; der erste Server heißt `main` und nutzt `data`). |
| **Status** | Läuft, Startet, Stoppt, Gestoppt oder Abgestürzt. |
| **Spielport** | UDP-Port, unter dem Spieler den Server erreichen. Jeder Server braucht einen eigenen. |
| **Spielversion** | Die Version, die der Server in der Serverliste des Spiels meldet. |
| **Spieler** | Online und Höchstzahl. |
| **Autostart** | Startet den Server mit der Verwaltung. |

Knöpfe je Server:

* **Öffnen** wählt den Server; alle anderen Seiten zeigen dann seine Daten. Den Server wechselst du auch oben links in der Auswahl **Server**.
* **Starten / Stoppen / Neu starten** – ab Administrator. Beim Stoppen und Neustarten werden alle Spieler getrennt.
* **Entfernen** – nur Inhaber. Der Server verschwindet aus der Liste.

Stürzt ein Server ab, startet die Verwaltung ihn neu, höchstens dreimal in zehn Minuten.

## Neuer Server

**Neuer Server** (nur Inhaber) fragt nach Kennung, Spielport und optional einem Spieldaten-Ordner. So betreibst du zum Beispiel einen Server mit Originalspiel und einen mit Mod nebeneinander. Mehr dazu unter [[Mehrere Server und Mods|Mehrere-Server-und-Mods]].

## Web-Verwaltung

Nur der Inhaber stellt hier ein, wo die Verwaltung erreichbar ist:

* **Adresse** `127.0.0.1` – nur auf diesem PC (Standard und am sichersten).
* **Adresse** `0.0.0.0` – im ganzen LAN. Oder die Adresse einer bestimmten Netzwerkkarte dieses PCs.
* **Port** – Standard `8080`.

Die Werte gelten nach **Verwaltung neu starten**. Dabei werden alle Server kurz beendet und wieder gestartet. Die Verwaltung nutzt unverschlüsseltes HTTP; gib sie nur in einem vertrauenswürdigen Netz frei, nie ins Internet.
