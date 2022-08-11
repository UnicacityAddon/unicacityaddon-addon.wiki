> Version: [v1.2.0](https://github.com/rettichlp/UnicacityAddon-1.12.2/releases/tag/v1.2.0) <br>
> Code: [AFbankEinzahlenCommand.java](https://github.com/rettichlp/UnicacityAddon-1.12.2/blob/develop/src/main/java/com/rettichlp/UnicacityAddon/commands/faction/AFbankEinzahlenCommand.java)

### Befehl
`/afbank [einzahlen/auszahlen] [Betrag]`

- Ein-/Auszahlen - Aktionstyp 🪄 
- Betrag - Endgültiger Betrag welcher genutzt werden soll

### Funktion
Der Befehl zahlt Steuersicher das Geld in die Fraktionskasse ein.
Hierfür werden zuerst 4$ eingezahlt um zu prüfen ob es schon Steuern gibt und daraufhin wird in 1000er Schritten der restliche Betrag eingezahlt.
Sollten in der Zeit Steuern auftreten wird das Einzahlen unterbrochen und du bekommst eine Nachricht welche sagt, wie viel Geld du noch einzahlen / an deinen Leader überweisen musst.<br>
<br>
In diesem Beispiel wurde `/afbank einzahlen 2200 ausgeführt.`<br><br>
![Example](https://i.imgur.com/Aai8zWE.png)