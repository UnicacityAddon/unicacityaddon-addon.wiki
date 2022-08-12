> Version: [v1.0.0](https://github.com/rettichlp/UnicacityAddon-1.12.2/releases/tag/v1.0.0) <br>
> Code: [ASUCommand.java](https://github.com/rettichlp/UnicacityAddon-1.12.2/blob/develop/src/main/java/com/rettichlp/UnicacityAddon/commands/faction/polizei/ASUCommand.java)

### Befehl
`/asu [Spieler...] [Grund] (-v/-b/-fsa/-wsa)`

- Spieler - Spieler auf dem Server 🪄 
- Grund - Wanted Grund 🪄 
- Modifikatoren - Modifikatoren der WPs 🪄 

### Funktion
Der Befehl ist eine Vereinfachung des `/su` Befehls. Statt die Anzahl der WPs und den Grund vollständig selber zu schreiben, muss nur der Grund und der eventuelle Modifikator dafür angegeben werden. Der Grund mit den dazugehören WPs wird dann aus einer lokalen Liste von uns ausgelesenen und eingefügt.

### Modifikatoren
- -v ➜ Versuchte/r/s `WPs / 2`
- -b ➜ Beihilfe bei der/dem `-10 WPs`
- -fsa ➜ Führerscheinabnahme `Anhang an den WP Grund`
- -wsa ➜ Waffenscheinabnahme `Anhang an den WP Grund`