> Version: [v1.0.0](https://github.com/rettichlp/UnicacityAddon-1.12.2/releases/tag/v1.0.0) <br>
> Code: [ReinforcementCommand.java](https://github.com/rettichlp/UnicacityAddon-1.12.2/blob/develop/src/main/java/com/rettichlp/UnicacityAddon/commands/faction/ShareLocationCommand.java)

### Befehl
`/sharelocation [Spieler...] (-d)`

Aliases: `sloc`, `shareloc`

- Spieler - Spieler auf dem Server 🪄
- (-d) - D-Chat Parameter

### Funktion
Der Befehl sendet eine Mitteilung der eigenen, aktuellen Position an die eingegebenen Spieler. Fügt man -d an das Ende des Befehls an, werden diese S-Locs über den D-Chat versendet.

![Sloc](https://i.imgur.com/vaNGJ4Q.png)

### Personalisierung der Nachrichten
Mittels folgenden Platzhaltern lässt sich in unserem Addon die Nachricht des S-Loc vollständig verändern.
Diese Platzhalter werden von dem Addon dann durch die jeweiligen Textstellen ersetzt.
Für die Farben werden die [Formatierungscodes](https://minecraft.fandom.com/wiki/Formatting_codes) von Minecraft verwendet.

#### Positionsmitteilung (sloc)
- %sender% ➜ `Absender des S-Loc`
- %x% ➜ `X Koordinate des S-Loc`
- %y% ➜ `Y Koordinate des S-Loc`
- %z% ➜ `Z Koordinate des S-Loc`

Beispiel: `&c&lPosition! &7- &b%sender% &7- &b%x% &7| &b%y% &7| &b%z%` <br>
➥ Resultiert in oben gezeigtem S-Loc