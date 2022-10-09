> Version: [v1.5.0](https://github.com/rettichlp/UnicacityAddon-1.12.2/releases/tag/v1.5.0) <br>

### Wozu wird eine API benötigt?
Für manche Funktionen wie zum Beispiel Hausverbote, braucht man einen zentralen Speicher, um diese allen Spielern zur Verfügung zu stellen. Des Weiteren ist durch einen zentralen Speicher auch eine schnellere Anpassung möglich. Wenn zum Beispiel ein neuer Navipunkt gewünscht war, hätte man auf ein Update warten müssen. Ab der v1.5.0 werden Navipunkte von der API zur Verfügung gestellt und können direkt über das Spiel hinzugefügt werden.<br>
Ein weiterer Grund für eine API war, dass es sicherer ist. Wir haben eine Liste von Navipunkten von [UnicaCity](https://unicacity.de/) bekommen unter der Voraussetzung, dass diese nicht veröffentlicht wird. Bis jetzt haben wir das über ein Environment Secret in GitHub gelöst. Durch die API ist es möglich die Liste über einen [Endpunkt](#Endpunkte) bereit zu stellen. Den Zugriff auf diese Endpunkte können wir besser schützen und die Liste ist nicht mehr durch Dekompilierung zu finden.

### Authorization
Die Autorisierung erfolgt über ein Token, das beim Start des Spiels generiert wird. Diese Token ist mit der UUID des Spielers verknüpft und ermöglicht dadurch ein einfaches Zugriffs-Management. Zum Beispiel bei Hausverboten darf nur der Rettungsdienst sehen, wer das Hausverbot eingetragen hat. Die UUID ermöglicht eine Abfrage, in welcher Fraktion der Spieler ist.

Das von uns generierte Token ist ein Hash aus der UUID des Spielers, einem Secret (Salt) und dem [Mojang Session Token](https://wiki.vg/Authentication). Dieses wird mit dem [Mojang Session Token](https://wiki.vg/Authentication) an den Token [Endpunkt](#Endpunkte) gesendet. Über das mitgelieferte [Mojang Session Token](https://wiki.vg/Authentication) wird das Token validiert und anschließend nur das Token und die UUID des Spielers gespeichert. Das [Mojang Session Token](https://wiki.vg/Authentication) wird nicht weiter benutzt oder [gespeichert](#Speicherung).

### Speicherung
Welche Daten speichern wir?

| Entries        | Fields                                                                                                                                                                                                                            |
|----------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| BlacklistEntry | <li>`reason` Blacklistgrund</li><li>`price` Blacklistpreis</li><li>`kills` Blacklistkillanzahl</li><li>`issuer` UUID des Spielers, der den Blacklistgrund hinzugefügt hat</li>                                                    |
| HouseBanEntry  | <li>`uuid` UUID des Spielers mit dem hausverbot</li><li>`houseBanReasonList` Liste mit Hausverbotgründen des Spielers</li><li>`startTime` Beginn des Hausverbots</li>                                                             |
| HouseBanReason | <li>`reason` Hausverbotgrund</li><li>`days` Anzahl der Tage des Hausverbotgrundes</li><li>`issuer` UUID des Spielers, der den Hausverbotgrund hinzugefügt hat</li>                                                                |
| NaviPointEntry | <li>`name` Name des Navipunktes</li><li>`x` x-Koordinate</li><li>`y` y-Koordinate</li><li>`Z` z-Koordinate</li>                                                                                                                   |
| PlayerGroup    | <li>`uuid` UUID des Spielers</li>                                                                                                                                                                                                 |
| StatisticEntry | <li>`uuid` UUID des Spielers</li><li>`kills` Anzahl der Kills</li><li>`deaths` Anzahl der Tode</li><li>`revives` Anzahl der Revives</li><li>`services` Anzahl der Services</li><li>`playTime` Anzahl der PayDays (Spielzeit)</li> |
| TokenEntry     | <li>`uuid` UUID des Spielers</li><li>`token` Token des Spielers</li><li>`version` Version des Addons</li><li>`time` Zeitpunkt der Registrierung</li>                                                                              |
| WantedEntry    | <li>`reason` Wantedgrund</li><li>`points` Wantedpoints</li><li>`issuer` UUID des Spielers, der den Wantedgrund hinzugefügt hat</li>                                                                                               |

### Endpunkte
Welche Endpunkte stellen wir zur Verfügung?

#### BlacklistController
| No. | Request                                                                                                                                      | Permission            |
|-----|----------------------------------------------------------------------------------------------------------------------------------------------|-----------------------|
| 1   | GET `/blacklistreason/{factionString}`                                                                                                       | `NONE`                |
| 2   | GET `/blacklistreason/{factionString}/add`<br><h5>Parameter:</h5><li>`reason`: String</li><li>`price`: Integer</li><li>`kills`: Integer</li> | `Rettungsdienst[3-6]` |
| 3   | GET `/blacklistreason/{factionString}/remove`<br><h5>Parameter:</h5><li>`reason`: String</li>                                                | `Rettungsdienst[4-6]` |

#### BroadcastController
| No. | Request                                                                | Permission |
|-----|------------------------------------------------------------------------|------------|
| 1   | GET `/broadcast/queue`                                                 | `NONE`     |
| 2   | GET `/broadcast/send`<br><h5>Parameter:</h5><li>`message`: String</li> | `ADMIN`    |

#### HousebanController
| No. | Request                                                                                       | Permission                                                        |
|-----|-----------------------------------------------------------------------------------------------|-------------------------------------------------------------------|
| 1   | GET `/houseban`<br><h5>Parameter:</h5><li>`advanced`: Boolean</li>                            | `advanced: true` - `Rettungsdienst`<br>`advanced: false` - `NONE` |
| 2   | GET `/houseban/add`<br><h5>Parameter:</h5><li>`name`: String</li><li>`reason`: String</li>    | `Rettungsdienst[3-6]`                                             |
| 3   | GET `/houseban/remove`<br><h5>Parameter:</h5><li>`name`: String</li><li>`reason`: String</li> | `Rettungsdienst[4-6]`                                             |

#### HousebanReasonController
| No. | Request                                                                                           | Permission                                                        |
|-----|---------------------------------------------------------------------------------------------------|-------------------------------------------------------------------|
| 1   | GET `/housebanreason`                                                                             | `advanced: true` - `Rettungsdienst`<br>`advanced: false` - `NONE` |
| 2   | GET `/housebanreason/add`<br><h5>Parameter:</h5><li>`reason`: String</li><li>`days`: Integer</li> | `Rettungsdienst[4-6]`                                             |
| 3   | GET `/housebanreason/remove`<br><h5>Parameter:</h5><li>`reason`: String</li>                      | `Rettungsdienst[4-6]`                                             |

#### ManagementController
| No. | Request            | Permission |
|-----|--------------------|------------|
| 1   | GET `/mgmt/health` | `ADMIN`    |
| 2   | GET `/mgmt/user`   | `ADMIN`    |

#### NaviPointController
| No. | Request                                                                                                                           | Permission |
|-----|-----------------------------------------------------------------------------------------------------------------------------------|------------|
| 1   | GET `/navipoint`                                                                                                                  | `NONE`     |
| 2   | GET `/navipoint/add`<br><h5>Parameter:</h5><li>`name`: String</li><li>`x`: Integer</li><li>`y`: Integer</li><li>`z`: Integer</li> | `ADMIN`    |
| 3   | GET `/navipoint/remove`<br><h5>Parameter:</h5><li>`name`: String</li>                                                             | `ADMIN`    |

#### PlayerGroupController
| No. | Request                                                                                    | Permission |
|-----|--------------------------------------------------------------------------------------------|------------|
| 1   | GET `/player/`                                                                             | `NONE`     |
| 2   | GET `/player/groups`                                                                       | `NONE`     |
| 3   | GET `/player/add`<br><h5>Parameter:</h5><li>`name`: String</li><li>`group`: String</li>    | `ADMIN`    |
| 4   | GET `/player/remove`<br><h5>Parameter:</h5><li>`name`: String</li><li>`group`: String</li> | `ADMIN`    |

#### StatisticController
| No. | Request                               | Permission |
|-----|---------------------------------------|------------|
| 1   | GET `/statistic/`                     | `NONE`     |
| 2   | GET `/statistic/addKill`              | `NONE`     |
| 3   | GET `/statistic/addDeath`             | `NONE`     |
| 4   | GET `/statistic/addRevive`            | `NONE`     |
| 5   | GET `/statistic/addService`           | `NONE`     |
| 6   | GET `/statistic/addPlayTime` `v1.6.0` | `NONE`     |

#### TokenController
| No. | Request                                                                                                      | Permission |
|-----|--------------------------------------------------------------------------------------------------------------|------------|
| 1   | GET `/create`<br><h5>Parameter:</h5><li>`authToken`: JWT OAuth Token</li><li>`version`: String `v1.6.0`</li> | `NONE`     |
| 2   | GET `/revoke`                                                                                                | `NONE`     |

#### WantedReasonController
| No. | Request                                                                                           | Permission     |
|-----|---------------------------------------------------------------------------------------------------|----------------|
| 1   | GET `/wantedreason`                                                                               | `NONE`         |
| 2   | GET `/wantedreason/add`<br><h5>Parameter:</h5><li>`reason`: String</li><li>`points`: Integer</li> | `Polizei[4-6]` |
| 3   | GET `/wantedreason/remove`<br><h5>Parameter:</h5><li>`reason`: String</li>                        | `Polizei[4-6]` |