> Version: [v1.2.0](https://github.com/rettichlp/UnicacityAddon-1.12.2/releases/tag/v1.2.0) <br>
> Code: [NaviCommand.java](https://github.com/rettichlp/UnicacityAddon-1.12.2/blob/main/src/main/java/com/rettichlp/UnicacityAddon/commands/NaviCommand.java)

### Befehl
`/navi [Navipunkt]`

- Navipunkt - Navipunkt auf dem Server 🪄

### Funktion
Unicacity stellt einen `/navi` Befehl zur Verfügung. Dieser kann aber nur Koordinaten oder Punkte anzeigen, die durch ein GUI auswählbar sind. Da es jedoch weit mehr Navipunkte gibt, war dieser extra `/navi` Befehl notwendig. Durch Unicacity wurde uns eine Liste aller [Navipunkte](https://github.com/rettichlp/UnicacityAddon-1.12.2/blob/main/src/main/java/com/rettichlp/UnicacityAddon/base/location/NaviPoint.java) zur Verfügung gestellt. Auch kann mittels `/navi [Hausnummer]` nun schneller als mit `/navi Haus:[Hausnummer]` zu Häusern navigiert werden. Von diesen werden die Koordinaten genommen und als `/navi x/y/z` ausgeführt.