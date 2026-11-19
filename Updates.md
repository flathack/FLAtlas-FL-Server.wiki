# Updates

**Updates** sucht neue Versionen von FLAtlas Server in den GitHub-Releases und installiert sie. Suchen dürfen Administratoren, installieren und einstellen nur der Inhaber.

![Seite Updates](images/updates.png)

## Oben: Version und neuestes Release

* **FLAtlas Server v…** ist die installierte Version. **aktuell** heißt: Es gibt nichts Neueres. **Update auf v… verfügbar** heißt: Es gibt eine neue Version.
* **Jetzt suchen** fragt sofort bei GitHub nach. Darunter steht, wann zuletzt gesucht wurde.
* Darunter das neueste Release mit Datum, Größe und den **Release-Notizen**. **Release auf GitHub** öffnet die Releaseseite.
* **Update installieren** (nur Inhaber, nur wenn eine neue Version da ist).

## Was beim Installieren passiert

1. Der Server lädt das Paket und prüft die **Prüfsumme** des Downloads.
2. Er prüft die Prüfsumme **jeder einzelnen Datei** im Paket.
3. Alle Server werden beendet, die Programmdateien ersetzt, und alles startet neu. **Spieler werden dabei getrennt.**

Die Seite zeigt den Fortschritt: Suche läuft, Lade herunter, Installiere, … ist installiert. Schlägt ein Schritt fehl, steht hier der Grund, und die alte Version läuft weiter.

Ein Update enthält nur Programmdateien dieses Projekts. Die Dateien des Spiels, Konten, Einstellungen und Backups im Ordner `data` bleiben, wie sie sind. Am besten installierst du Updates, wenn wenige Spieler online sind, und kündigst sie unter [[Nachrichten]] an.

## Einstellungen

| Feld | Bedeutung |
| --- | --- |
| **GitHub-Repository** | Woher die Updates kommen, Standard `flathack/FLAtlas-FL-Server`. |
| **Einmal am Tag automatisch suchen** | Die Verwaltung sucht selbst; eine neue Version erscheint dann als Hinweis im Menü. Installiert wird nie automatisch. |
| **Auch Vorabversionen anbieten** | Bietet auch Releases an, die auf GitHub als Vorabversion markiert sind. |

Die Suche fragt nur die öffentliche GitHub-Schnittstelle; dabei werden keine Daten deines Servers gesendet.
