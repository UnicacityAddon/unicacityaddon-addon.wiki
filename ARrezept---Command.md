> Version: [v1.0.0](https://github.com/rettichlp/UnicacityAddon-1.12.2/releases/tag/v1.0.0) <br>
> Code: [ARezeptGiveCommand.java](https://github.com/rettichlp/UnicacityAddon-1.12.2/blob/main/src/main/java/com/rettichlp/UnicacityAddon/commands/faction/rettungsdienst/ARezeptGiveCommand.java)

### Befehl
`/arezept [Spieler] [Medikament] [Anzahl]`

- Spieler - Spieler auf dem Server 🪄
- Medikament - Medikament (Antibiotika, Hustensaft, Schmerzmittel)  🪄
- Anzahl - Anzahl der Medikamente, die ausgestellt werden sollen

### Funktion
Bei Ausführung des Befehls, wird direkt eine Anfrage, um das `Rezept` auszustellen, an den `Spieler` (Empfänger) gesendet. Die `Anzahl` wird um 1 verringert. Zeitgleich startet ein Timer, der die vergangenen Millisekunden zählt, bis das Rezept angenommen wurde. Wurde das Rezept angenommen, wird berechnet, wie viele Millisekunden in der Zeit vergangen sind. Liegt die vergangene Zeit innerhalb der Spam-Fehler Zeit, wird gewartet, bis diese um ist. Anschließend wird eine weitere Anfrage gesendet um ein Rezept auszustellen. Dieser Vorgang wiederholt sich bis die `Anzahl` auf 0 gesunken ist.