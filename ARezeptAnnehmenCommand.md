> Version: [v1.0.0](https://github.com/rettichlp/UnicacityAddon-1.12.2/releases/tag/v1.0.0) <br>
> Code: [ARezeptAcceptCommand.java](https://github.com/rettichlp/UnicacityAddon-1.12.2/blob/main/src/main/java/com/rettichlp/UnicacityAddon/commands/faction/rettungsdienst/ARezeptAcceptCommand.java)

### Befehl
`/arezeptannehmen [Anzahl]`

Aliases: `/arannehmen`
- Anzahl - Anzahl der Medikamente, die angenommen werden sollen

### Funktion
Bei Ausführung des Befehls, wird direkt `/annehmen` ausgeführt. Bei jeder weiteren Anfrage für ein Rezept, wird berechnet, wie lang die letzte Ausführung des `/annehmen` Befehls zurückliegt. Liegt diese Zeit innerhalb der Spam-Fehler Zeit, wird die verbleibende Zeit gewartet. Bei jeder Ausführung von `/annehmen` wird die `Anzahl` um 1 verringert. Dieser Vorgang wiederholt sich bis die `Anzahl` auf 0 gesunken ist.