> Version: [v1.0.0](https://github.com/rettichlp/UnicacityAddon-1.12.2/releases/tag/v1.0.0) <br>
> Code: [ReinforcementCommand.java](https://github.com/rettichlp/UnicacityAddon-1.12.2/blob/develop/src/main/java/com/rettichlp/UnicacityAddon/commands/faction/ReinforcementCommand.java)

### Befehl
`/reinforcement (-d/-r/-rd/-e/-ed/-m/-lb/-da/-ct/-p/-b/-gn/-t/-td)`

Aliases: `/callreinforcement`, `/reinf`, `/verstärkung`

- Reinforcement-Typ - Typ des Reinforcements 🪄 

### Funktion
Der Befehl sendet mittels des Typ-Parameter einen Unterstützungsruf in den `F-Chat` oder `D-Chat`. Mittels eines Typ-Parameters kann dann vor dem Reinforcement ein bestimmter Präfix stehen.

Wenn in der Config keine Bündnisfraktion angegeben wurde, werden alle Reinforcements, die eigentlich in den `D-Chat` gesendet werden, in den `F-Chat` gesendet. 

### Reinforcement Typen
- d ➜ Normaler Reinforcement `D-Chat`
- r ➜ Rammen! `F-Chat`
- rd ➜ Rammen! `D-Chat`
- e ➜ Dringend! `F-Chat`
- ed ➜ Dringend! `D-Chat`
- m ➜ Medic benötigt! `D-Chat`
- lb ➜ Leichenbewachung! `D-Chat`
- da ➜ Drogenabnahme! `D-Chat`
- ct ➜ Contract! `F-Chat`
- p ➜ Plant! `D-Chat`
- b ➜ Bombe! `D-Chat`
- gn ➜ Geiselnahme! `D-Chat`
- t ➜ Training! `F-Chat`
- td ➜ Training! `D-Chat`

![Reinforcement](https://i.imgur.com/aLGRQgI.png)

### Personalisierung der Nachrichten
Mittels folgenden Platzhaltern lassen sich in unseren Einstellungen die Nachrichten für den Reinforcement selbst und dessen Annahme verändern.
Diese Platzhalter werden von dem Addon dann durch die jeweiligen Textstellen ersetzt.
Für die Farben werden die [Formatierungscodes](https://minecraft.fandom.com/wiki/Formatting_codes) von Minecraft verwendet.

#### Reinforcement
- %type% ➜ `Reinforcement Typ`
- %sender% ➜ `Absender des Reinforcement`
- %navipoint% ➜ `Navipunkt des Reinforcements`
- %distance% ➜ `Entfernung zum Reinforcement`

#### Annahme des Reinfs
- %sender% ➜ `Person welche den Reinforcement akzeptiert hat`
- %target% ➜ `Absender des angenommenen Reinforcement`
- %distance% ➜ `Entfernung bis zum Reinforcement`

Beispiel (oben gezeigter Reinforcement):
```
&c&l%type% &b%sender% &7- &b%navipoint% &7- &3%distance%m
```
Beispiel UCUtils:
```
Reinforcement:
&c%type% &2%sender% &abenötigt Unterstützung in der Nähe von %navipoint%! (%distance% Meter entfernt)

Reinforcement Antwort:
&2%sender% &akommt zum Verstärkungsruf von %target%! (%distance% Meter entfernt)
```