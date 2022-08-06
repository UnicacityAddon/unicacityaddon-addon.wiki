> Version: [v1.1.0](https://github.com/rettichlp/UnicacityAddon-1.12.2/releases/tag/v1.1.0) <br>
> Code: [ASMSCommand.java](https://github.com/rettichlp/UnicacityAddon-1.12.2/blob/main/src/main/java/com/rettichlp/UnicacityAddon/commands/ASMSCommand.java)

### Befehl
`/asms [Spieler] [Nachricht]`

- Spieler - Spieler auf dem Server 🪄
- Nachricht - Nachricht, die an den `Spieler` gesendet werden soll

### Funktion
Bei der Ausführung des Befehls, wird zunächst `/nummer` mit dem übergebenen `Spieler` ausgeführt. Dadurch wird auf die Nummer zugegriffen. Anschließend wird `/sms` mit der gerade beschafften Nummer und der übergebenen `Nachricht` ausgeführt.