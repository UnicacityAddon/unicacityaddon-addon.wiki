> Version: [v1.1.0](https://github.com/rettichlp/UnicacityAddon-1.12.2/releases/tag/v1.1.0) <br>
> Code: [ASetBlacklistCommand.java](https://github.com/rettichlp/UnicacityAddon-1.12.2/blob/main/src/main/java/com/rettichlp/UnicacityAddon/commands/faction/badfaction/ASetBlacklistCommand.java)

### Befehl
`/asetbl [Spieler...] [Grund]`

- Spieler - Spieler auf dem Server 🪄 
- Grund - Blacklist Grund 🪄 

### Funktion
Der Befehl ist eine Vereinfachung des `/bl set` Befehls. Statt die Anzahl der Kills und den Freikauf-Preis selber anzugeben, muss nur der Grund angegeben werden. Aus der Blacklist Datei wird dann automatisch die Anzahl der Kills und der Preis ausgelesen. Die Daten werden dann mittels `/bl set` an den Server gesendet.

### Blacklist Datei
Die Datei ist im [unicacityAddon Ordner](https://github.com/rettichlp/UnicacityAddon-1.12.2/wiki/Filesystem) gespeichert. Die Datei kann mit eigenen Blacklist Gründen gefüllt werden. Somit gibt es auch die Möglichkeit, dass eine Fraktion ihre eigene Blacklist Datei zur Verfügung stellt und diese jeder zeit anpassbar ist und nur an die Member gesendet werden muss. Diese können dann die Dateien austauschen.

**Aufbau der Datei**
Die Datei ist im JSON Format. Das Schema ist folgendes:
```JSON
{
    "blacklistEntryList": [
        {
            "reason": "Blacklist-Grund-Eins",
            "kills": 10,
            "price": 1000
        },
        {
            "reason": "Blacklist-Grund-Zwei",
            "kills": 20,
            "price": 2000
        },
        {
            "reason": "Blacklist-Grund-Drei",
            "kills": 30,
            "price": 3000
        }
    ]
}
```
Der Text kann in die Datei kopiert und angepasst werden. Es gibt keine beschränkte Anzahl an Gründen.