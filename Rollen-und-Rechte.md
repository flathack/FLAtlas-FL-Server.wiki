# Rollen und Rechte

FLAtlas Server kennt zwei Arten von Rollen, die unabhängig voneinander sind:

* **Rollen der Verwaltung** gelten für Logins der Web-Verwaltung. Du vergibst sie unter [[Admin-Zugänge]].
* **Spielrollen** gelten für Spielerkonten im Spiel. Du vergibst sie unter [[Konten]] → **Spielrolle**.

## Rollen der Verwaltung

Jede Rolle darf alles, was die Rolle darüber darf, und mehr.

| Rolle | Darf |
| --- | --- |
| **Zuschauer** | Serverliste, [[Übersicht]], [[Karte]], [[Spieler online|Spieler-online]], die Servernachricht und die Spielmechaniken ansehen; Team-Nachrichten lesen und schreiben; das eigene Passwort ändern. |
| **Moderator** | Dazu [[Serverprotokoll]], Chatverlauf, Anti-Cheat-Meldungen, [[Konten]] und [[Charaktere]] ansehen; Nachrichten an Spieler senden; Spieler trennen; Konten **höchstens 30 Tage** sperren; Notizen; die Moderationsbefehle in der [[Konsole]]. |
| **Administrator** | Dazu Konten und Charaktere ändern, dauerhaft sperren, Spielrollen vergeben, Servernachricht und Ankündigungen, [[Backups]], [[Spielstart]], [[Spielmechaniken]], [[Anti-Cheat]]-Regeln, [[Einstellungen]], [[Änderungsverlauf]], Spieler auf der Karte teleportieren, Server starten, stoppen und neu starten, nach Updates suchen, alle Befehle. Sieht die IP-Adressen der Spieler. |
| **Inhaber** | Alles: dazu [[Admin-Zugänge]], Server anlegen und entfernen, Spieldaten-Ordner ändern, Adresse und Port der Verwaltung, Updates einstellen und installieren. |

Die Rollen der Verwaltung gelten für alle Server auf dem PC. Eine dauerhafte Sperre kann nur ein Administrator ändern oder aufheben.

## Spielrollen

| Spielrolle | Im Spiel |
| --- | --- |
| **Spieler** (Standard) | Die Befehle für alle Spieler. |
| **Moderator** | Zusätzlich die Moderationsbefehle wie `/kick`, `/ban`, `/players`, `/playerinfo`. |
| **Administrator** | Alle Befehle, dazu die Adminrechte des Originalspiels (zum Beispiel Universum-Chat). Kaufbeschränkungen gelten für Administratoren nicht. |

Die Spielrolle hängt am Konto, nicht am Charakter, und gilt nur auf dem Server, auf dem du sie vergibst.

Welche Befehle zu welcher Rolle gehören, steht unter [[Befehle]].
