> Version: [v1.1.0](https://github.com/rettichlp/UnicacityAddon-1.12.2/releases/tag/v1.1.0)

### FileManager
Der [FileManager](https://github.com/rettichlp/UnicacityAddon-1.12.2/blob/develop/src/main/java/com/rettichlp/UnicacityAddon/base/io/FileManager.java) sorgt für die Bereitstellung aller Ordner und Dateien. Er ist dafür verantwortlich, nicht existierende Ordner und Dateien zu erstellen und diese dem Addon zur Verfügung zu stellen.

### Ordner und Dateien

#### `unicacityAddon` - Ordner
Alle Dateien, die das Addon benötigt, werden im `unicacityAddon` Ordner gespeichert. Dieser befindet sich im [Minecraft Ordner](https://minecraft.fandom.com/wiki/.minecraft#Locating_.minecraft).

#### `screenshots` - Ordner
Im Addon Ordner befindet sich unter anderem der Screenshot Ordner. In diesem werden alle Screenshots, die im Spiel durch das Addon erstellt wurden ([HotkeyEventHandler](https://github.com/rettichlp/UnicacityAddon-1.12.2/blob/develop/src/main/java/com/rettichlp/UnicacityAddon/events/HotkeyEventHandler.java)).

#### `blacklistData.json` - Datei
Auch die Datei für die Blacklist-Gründe befindet sich in dem Addon Ordner. In dieser werden alle Blacklist-Gründe gespeichert. Diese werden durch den [ASetBlacklistCommand](https://github.com/rettichlp/UnicacityAddon-1.12.2/wiki/ASetBlacklistCommand) ausgelesen und angewendet.

#### `offlineData.json` - Datei
Wir haben uns bewusst und aus Datensicherheitsgründen dazu entschieden, dass wir alle Daten, die den Spieler betreffen, aus dem Spiel nutzen. Wir greifen nicht auf Webseiten wie zum Beispiel dem [ControlPanel](https://cp.unicacity.de/login) zurück, um Daten zu erhalten. Somit muss der Spieler auch nicht seine Login Daten an uns weiter geben.<br>
Das dadurch resultierende Hindernis ist jedoch, dass wir Daten nicht direkt zum Spielstart gewährleisten können. Zum Beispiel kann das Geld auf der Bank erst als Modul angezeigt werden, wenn der Wert im Chat aufgetaucht ist (Kontoauszug, Payday, ...). Um dem entgegen zu wirken, Werden folgende Daten ebenfalls in der `offlineData.json` Datei gespeichert, um direkt zum Spielstart verwendbar zu sein.
- Geld, das auf der Bank ist
- Geld, das auf der Hand ist
- Geld, das beim nächsten Payday als Jobgehalt dazu kommt
- Zeit, die seit dem letzten Payday vergangen ist

Diese Daten werden aus dem Spiel ausgelesen und nur in dieser Datei gespeichert. Die Daten werden weder an einen Server gesendet, noch an Dritte weitergegeben.
> Achtung: Wenn der `unicacityAddon` Ordner und/oder die `offlineData.json` Datei selbstständig an eine weitere Person gesendet werden/wird, erhält diese Person auch den Inhalt der Dateien. Die Weitergabe der Dateien wird abgeraten.