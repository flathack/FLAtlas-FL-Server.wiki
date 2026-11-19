# Daten und Sicherheit

## Wo liegt was?

Alles, was sich ändert, liegt im Ordner `data` neben dem Programm:

| Ordner | Inhalt |
| --- | --- |
| `data\manager` | Admin-Zugänge, Serverliste, Team-Nachrichten, Änderungsverlauf der Verwaltung, Update-Einstellungen |
| `data\Accts\MultiPlayer` | Konten und Charaktere des ersten Servers `main` |
| `data\service` | Einstellungen, Sperren, Startprofil, Protokolle des Servers `main` |
| `data\backups` | Backups des Servers `main` |
| `data\instances\<kennung>` | Dasselbe für jeden weiteren Server |

## Sichern

* Für eine vollständige Sicherung den **ganzen Ordner `data`** kopieren, am besten bei gestopptem Server oder Dienst.
* Die [[Backups]] der Verwaltung sichern die Konten. Lade wichtige Backups mit **Herunterladen** auf einen anderen Datenträger.
* Bei jedem Ausloggen legt der Server außerdem eine Kopie des Kontos ab, für **Zurücksetzen** unter [[Konten]] und [[Charaktere]].

Der Ordner `data` enthält Spielerkonten und die Prüfwerte der Admin-Passwörter. Gib ihn nicht weiter.

## Sicherheit der Verwaltung

* Die Verwaltung lauscht zuerst nur auf `127.0.0.1`, also nur auf dem Server-PC.
* Sie nutzt **unverschlüsseltes HTTP**. Öffne sie nur in einem vertrauenswürdigen Netz (Adresse `0.0.0.0` unter [[Server]]) und **nie ins Internet**. Für Zugriff von unterwegs eignet sich ein VPN.
* Der erste Zugang (Inhaber) lässt sich nur direkt auf dem Server-PC anlegen.
* Nach mehreren falschen Passwörtern sperrt die Anmeldung für einige Minuten.
* Passwörter liegen nur als PBKDF2-Prüfwert vor.
* Vergib Rollen sparsam, siehe [[Rollen und Rechte|Rollen-und-Rechte]].

## Datenschutz

* IP-Adressen von Spielern sehen nur Administratoren.
* Die Update-Suche fragt nur die öffentliche GitHub-Schnittstelle und sendet keine Daten deines Servers.
