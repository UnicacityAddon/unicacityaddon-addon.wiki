> Version: [v1.0.0](https://github.com/rettichlp/UnicacityAddon-1.12.2/releases/tag/v1.0.0) <br>
> Code: [ASUCommand.java](https://github.com/rettichlp/UnicacityAddon-1.12.2/blob/develop/src/main/java/com/rettichlp/UnicacityAddon/commands/faction/polizei/ASUCommand.java)

### Befehl
`/modifywanteds [Spieler] [GF/SF/SSF/S/DA5/DA10/DA15/FSA/WSA/WGV]`

- Spieler - Spieler auf dem Server 🪄 
- Modifikatoren - Modifikatoren der WPs 🪄 

### Funktion
Der Befehl bearbeitet die aktuellen Wantedpunkte eines Spielers. Hierfür werden entweder WPs addiert / subtrahiert oder ein Modifikator wie WSA wird angehängt.

### Modifikatoren
- gf ➜ Gute Führung `-5 WPs`
- sf ➜ Schlechte Führung `+10 WPs`
- ssf ➜ Sehr schlechte Führung `+15 WPs`
- s ➜ Stellung `-5 WPs`
- da5 ➜ Drogenabnahme >= 5g `-5 WPs`
- da10 ➜ Drogenabnahme >= 10g `-10 WPs`
- da15 ➜ Drogenabnahme >= 15g `-15 WPs`
- fsa ➜ Führerscheinabnahme `Anhang an den WP Grund`
- wsa ➜ Waffenscheinabnahme `Anhang an den WP Grund`
- wgv ➜ Widerstand gegen Vollstreckungsbeamte `+5 WPs`