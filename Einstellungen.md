# Einstellungen

**Einstellungen** (ab Administrator) legt fest, wie sich der gewählte Server im Spiel zeigt und verhält.

![Seite Einstellungen](images/settings.png)

## Server

| Feld | Bedeutung |
| --- | --- |
| **Servername** | Name in der Serverliste des Spiels (bis 32 Zeichen). |
| **Beschreibung** | Text in der Serverliste (bis 128 Zeichen). |
| **Server-Passwort** | Spieler brauchen es zum Beitreten (bis 16 Zeichen). Leer lassen ändert nichts; zum Entfernen **Server-Passwort entfernen** ankreuzen. |
| **Maximale Spielerzahl** | 1 bis 128. |
| **Spielport** | UDP-Port des Servers, Standard 2302. Jeder Server auf dem PC braucht einen eigenen. |
| **Sprache der Befehlsantworten im Spiel** | Deutsch oder Englisch für die Antworten auf Chatbefehle. |
| **Spielversion** | Die Versionsnummer, die der Server in der Serverliste meldet. Leer = Originalspiel. Siehe unten. |
| **Spieldaten-Ordner** | Eine Freelancer-Installation (mit `EXE` und `DATA`), aus der der Server Universum, Schiffe, Ausrüstung und Texte liest. Leer = die Installation, mit der der Server eingerichtet wurde. Ändern darf ihn nur der Inhaber. |
| **Spieler dürfen sich gegenseitig beschädigen** | Spielerkampf (PvP) an oder aus. |
| **Neue Spieler zulassen** | Aus: Nur Konten, die es schon gibt, dürfen beitreten. |

Spielerzahl, Spielerkampf, neue Spieler, Spielport, Spielversion und Spieldaten gelten erst nach **Server neu starten**. Dabei werden alle Spieler getrennt. Name, Beschreibung, Passwort und Sprache gelten sofort nach dem Speichern.

### Spielversion und Mods

Das Spiel zeigt in der Serverliste nur Server, deren Versionsnummer zur eigenen `Freelancer.exe` passt. Viele Mods ändern diese Nummer, zum Beispiel auf `1.0.1223.11`. Trägst du hier die Nummer des Mods ein, finden nur Spieler mit dem Mod den Server. Mehr unter [[Mehrere Server und Mods|Mehrere-Server-und-Mods]].

### Spieldaten-Ordner

Der Ordner muss `EXE\freelancer.ini`, `EXE\resources.dll` und `DATA\UNIVERSE` enthalten, sonst lehnt die Verwaltung ihn ab. Alle Spieler brauchen dieselben Spieldaten wie der Server.

## Verbindung

| Feld | Bedeutung |
| --- | --- |
| **Trennen ab Ping (ms, 0 = nie)** | Trennt Spieler mit zu hohem Ping. |
| **Trennen ab Paketverlust (%, 0 = nie)** | Trennt Spieler mit zu viel Paketverlust. |

Der Server trennt einen Spieler erst, wenn der **Mittelwert eine ganze Minute lang** darüber liegt, nie wegen einer einzelnen Spitze. Das gilt sofort. Die aktuellen Werte jedes Spielers siehst du unter [[Spieler online|Spieler-online]].

## Was nicht hier steht

* Adresse und Port der **Web-Verwaltung**: unter [[Server]].
* Deine eigene **Sprache der Verwaltung**: unten links im Menü.
* Startschiff und Startgeld: unter [[Spielstart]].
