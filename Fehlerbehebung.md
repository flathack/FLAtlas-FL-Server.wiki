# Fehlerbehebung

## Der Server erscheint nicht in der Serverliste des Spiels

* **Spielversion prüfen.** Das Spiel zeigt nur Server mit passender Versionsnummer. Spielst du mit einem Mod, muss unter [[Einstellungen]] → **Spielversion** dieselbe Nummer stehen wie bei deiner `Freelancer.exe`; ohne Mod das Feld leer lassen. Danach **Server neu starten**.
* **Direkt verbinden.** In der Serverliste die **LAN-Adresse** des Server-PCs mit Port eingeben, zum Beispiel `192.168.0.10:2302`.
* **Nicht `127.0.0.1`.** Das Netzwerkverfahren des Spiels lauscht nur auf echten Netzwerkkarten. Auch auf demselben PC die LAN-Adresse nehmen.
* **Firewall.** `FLAtlasServer.exe` muss in privaten Netzwerken erlaubt sein, mit dem UDP-Spielport.
* **Läuft der Server?** Unter [[Server]] muss **Läuft** stehen, und im [[Serverprotokoll]] die Zeile `Server läuft und nimmt Anmeldungen an.`

## Spieler aus dem Internet kommen nicht auf den Server

* Am Router eine **Portweiterleitung** für den Spielport (UDP, Standard 2302) auf den Server-PC einrichten.
* Spieler verbinden sich mit deiner öffentlichen IP-Adresse oder einem DynDNS-Namen.
* Manche Internetanschlüsse (DS-Lite, CGNAT) erlauben keine eingehenden Verbindungen. Dann hilft nur ein VPN wie Tailscale, ZeroTier oder ein Mietserver.

## Die Web-Verwaltung öffnet sich nicht

* Läuft der Server? Bei `Server starten.cmd` muss das Fenster offen sein, beim Dienst prüfst du `FLAtlasServer` in `services.msc`.
* Richtige Adresse: Standard ist **http://127.0.0.1:8080/** (http, nicht https).
* Von einem anderen PC aus geht es erst, wenn unter [[Server]] → **Web-Verwaltung** die Adresse `0.0.0.0` steht und die Verwaltung neu gestartet wurde. Die Firewall muss den Port erlauben.
* Ist Port 8080 schon von einem anderen Programm belegt, ist die Verwaltung dort nicht erreichbar. Dann das andere Programm beenden oder bei gestopptem Server in `data\manager\settings.json` den Wert `webPort` ändern.

## „Zu viele Fehlversuche“

Nach mehreren falschen Passwörtern sperrt die Anmeldung für einige Minuten. Warten und erneut versuchen. Ein vergessenes Passwort setzt der Inhaber unter [[Admin-Zugänge]] neu.

## Ein Server startet nicht oder stürzt ab

* Die letzten Zeilen im [[Serverprotokoll]] nennen meist den Grund.
* Häufige Ursachen: Der Spielport ist schon belegt (zwei Server mit demselben Port), oder der Spieldaten-Ordner ist keine vollständige Freelancer-Installation.
* Die Verwaltung startet einen abgestürzten Server höchstens dreimal in zehn Minuten neu. Danach steht er auf **Abgestürzt**, bis du ihn unter [[Server]] wieder startest.

## Eine Aktion bei Konto oder Charakter geht nicht

„Das Konto ist online. Bitte den Spieler zuerst trennen.“ – Die meisten Änderungen an Charakteren gehen nur offline. Den Spieler unter [[Spieler online|Spieler-online]] trennen und es gleich danach erneut versuchen.

## Ein Spieler wurde vom Anti-Cheat getrennt oder gesperrt

* Unter [[Anti-Cheat]] → **Meldungen** stehen Regel, Wert und Grenze.
* War es ein Fehlalarm, die Regel auf **Nur melden** stellen oder die Grenze erhöhen (Mods brauchen oft höhere Werte) und die Sperre unter [[Konten]] aufheben.

## Ein Spieler steckt fest oder hat einen kaputten Charakter

* Unter [[Charaktere]] **Versetzen** auf eine Basis oder **Reparieren**.
* Oder mit **Zurücksetzen** auf einen Stand vor dem Problem; der aktuelle Stand wird vorher gesichert.

## Das Update schlägt fehl

* Die Seite [[Updates]] nennt den Grund. Die bisherige Version läuft dann weiter.
* Bei einem Fehler in der Prüfsumme den Download mit **Jetzt suchen** und **Update installieren** wiederholen.
* Ohne Internet oder bei blockiertem GitHub schlägt schon die Suche fehl. Dann das ZIP von der Releaseseite laden und über den Programmordner entpacken, nachdem du Server und Dienst beendet hast; der Ordner `data` bleibt erhalten.

## Noch Fragen?

Im [Discord von FL Atlas](https://discord.gg/fY9qweRWGn) helfen wir gern. Bitte nenne Serverversion (unter [[Über]]), Spielversion, Mod und was das [[Serverprotokoll]] zeigt.
