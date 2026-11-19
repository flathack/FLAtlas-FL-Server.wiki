# Mehrere Server und Mods

Eine Verwaltung betreut beliebig viele Spielserver auf einem PC, zum Beispiel einen Server mit dem Originalspiel und einen mit einem Mod.

## So funktioniert es

* `FLAtlasServer.exe` ist die **Verwaltung**. Sie startet jeden Spielserver als eigenen Prozess mit eigenem Datenordner und überwacht ihn.
* Die Spielserver haben keine eigene Oberfläche. Sie antworten nur der Verwaltung auf diesem PC.
* Jeder Server hat **eigene** Konten, Einstellungen, Spielmechaniken, Backups, Anti-Cheat-Regeln und Spielrollen.
* **Gemeinsam** sind die Admin-Zugänge und die Team-Nachrichten.
* Stürzt ein Server ab, startet die Verwaltung ihn neu, höchstens dreimal in zehn Minuten.

## Einen zweiten Server anlegen

1. Unter [[Server]] auf **Neuer Server** klicken (nur Inhaber).
2. Eine **Kennung** wählen, zum Beispiel `mod-test`. Sie bestimmt den Ordner `data\instances\mod-test`.
3. Einen eigenen **Spielport** wählen, zum Beispiel `2303`. Zwei Server können sich keinen Port teilen.
4. Optional einen **Spieldaten-Ordner** angeben, siehe unten.
5. In der Auswahl oben links den neuen Server wählen und unter [[Einstellungen]] Name und Beschreibung setzen.

Denk an die Firewall und gegebenenfalls die Portweiterleitung für den neuen Port.

## Einen Mod betreiben

1. Den Mod in eine **eigene Kopie** der Freelancer-Installation einspielen, zum Beispiel `D:\Spiele\Freelancer-Mod`. Die Kopie muss `EXE\freelancer.ini`, `EXE\resources.dll` und `DATA\UNIVERSE` enthalten.
2. Unter [[Einstellungen]] → **Spieldaten-Ordner** diesen Ordner eintragen (nur Inhaber).
3. Unter **Spielversion** die Versionsnummer des Mods eintragen, wenn er eine eigene hat, zum Beispiel `1.0.1223.11`.
4. **Server neu starten**.

Der Server liest dann Universum, Schiffe, Ausrüstung und Texte aus dem Mod. [[Karte]], [[Spielstart]] und die Kürzel bei den Befehlen folgen automatisch.

### Warum die Spielversion?

Das Spiel zeigt in der Serverliste nur Server, deren Version zur eigenen `Freelancer.exe` passt. Mods ändern diese Nummer oft, damit Spieler ohne Mod den Server gar nicht erst sehen. Leer lässt den Server die Version des Originalspiels melden.

Alle Spieler brauchen dieselben Spieldaten wie der Server, also dieselbe Version des Mods.

## Hinweise

* Mods mit schnelleren Schiffen oder anderen Preisen brauchen oft höhere Grenzwerte unter [[Anti-Cheat]]. Lass neue Regeln zuerst auf **Nur melden**.
* Kürzel für Kaufbeschränkungen, Arena-Basis und `/npc spawn` kommen aus den Spieldaten des jeweiligen Servers.
