# Installation

## Voraussetzungen

* **Windows 10 oder neuer.**
* **Ein installiertes Freelancer.** Der Server kopiert die wenigen Dateien, die er aus dem Spiel braucht, aus deiner eigenen Installation. Das Paket selbst enthält keine Dateien des Spiels; du brauchst eine eigene Kopie.
* **Netzwerk:** Der Spielport jedes Servers muss im LAN erreichbar sein (Standard **2302**, UDP). Für Spieler aus dem Internet zusätzlich eine Portweiterleitung am Router.

## Paket laden und entpacken

1. Aus dem [neuesten Release](https://github.com/flathack/FLAtlas-FL-Server/releases/latest) die Datei `FLAtlas-Server-v<version>-win-x86.zip` laden.
2. Optional die Prüfsumme kontrollieren: Die Datei `…zip.sha256` daneben enthält den SHA-256-Wert.
   ```powershell
   Get-FileHash .\FLAtlas-Server-v0.1.0-win-x86.zip -Algorithm SHA256
   ```
3. Das ZIP in einen Ordner deiner Wahl entpacken, zum Beispiel `C:\FLAtlas`. Der Ordner braucht Schreibrechte, weil darin auch der Datenordner `data` entsteht.

## Mit dem Spiel verbinden

`Spiel verbinden.cmd` doppelklicken. Es sucht Freelancer unter `C:\Program Files (x86)\Microsoft Games\Freelancer` und kopiert die benötigten Dateien in den Programmordner. Liegt dein Spiel woanders, gib den Ordner mit:

```powershell
.\"Spiel verbinden.cmd" "D:\Spiele\Freelancer"
```

## Starten

Es gibt zwei Wege:

| Weg | Wann | So geht's |
| --- | --- | --- |
| **Konsolenfenster** | Zum Ausprobieren | `Server starten.cmd` doppelklicken. Der Server läuft, solange das Fenster offen ist. |
| **Windows-Dienst** | Dauerbetrieb | `Dienst installieren.cmd` doppelklicken und die Windows-Abfrage bestätigen. Der Dienst `FLAtlasServer` startet dann mit Windows. `Dienst entfernen.cmd` nimmt ihn wieder heraus. |

Danach im Browser auf demselben PC **http://127.0.0.1:8080/** öffnen. Weiter geht es mit den [[Erste Schritte|Erste-Schritte]].

## Firewall

Windows fragt beim ersten Start, ob `FLAtlasServer.exe` ins Netz darf. Erlaube den Zugriff für **private Netzwerke**, sonst finden Spieler im LAN den Server nicht. Die Verwaltung selbst lauscht zunächst nur auf `127.0.0.1` und braucht keine Freigabe.

## Aktualisieren

Spätere Versionen installierst du aus der Verwaltung auf der Seite [[Updates]]. Konten, Einstellungen und Backups im Ordner `data` bleiben dabei erhalten.

## Deinstallieren

1. Falls eingerichtet: `Dienst entfernen.cmd` ausführen.
2. Den Ordner `data` sichern, wenn du Konten und Einstellungen behalten willst.
3. Den Programmordner löschen.
