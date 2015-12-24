HaleTracks Wiki

# Overview
Haletracks is a Team Fortress 2 Sourcemod plugin used to track statistical data given by the Freak Fortress 2 plugin.

Data tracking is split into 4 categories, and is created per round.

* General
* Mercs
* Hales
* Minions

##General

| Key  | Description |
| ------------- | ------------- |
| version  | Haletracks plugin version  |
| hostname  | TF2 server name set by server in server.cfg  |
| address  | External IP address of the server  |
| map  | The map the round data was collected on  |
| starttime  | Date and time the round started, recorded when players first respawn, not when players are able to move.  |
| endtime  | Date and time the round ended |
| winteam | 1 - Stalemate, 2 - Red team won, 3 - Blue team won |
| winreason | 1 - Point was captured, 2 - All players of one team died |
| bluescore | |
| redscore | |

##mercs
| Key  | Description |
| ------------- | ------------- |
| team  | 2 - Red Team, 3 - Blue Team  |
| startcount  | Number of mercenaries at round start, calculated when players can move.  |
| endcount  | Number of mercenaries at round end  |
| inroundspawns  | Number of players that spawned on the mercenary team while round is moving  |
| deaths  | Number of mercenaries that have died while round is moving |
| disconnects  | Number of mercenaries that have diconnected while round is moving |
| classdamage | Object of damages per class. |

##hales
| Key  | Description |
| ------------- | ------------- |
| team  | 2 - Red Team, 3 - Blue Team |
| haletitle | Title of hale chosen for round |
| afkcount  | Number of hales that were AFK near round start |
| suicidecount  | Number of hales that have suicided during round moving |
| disconnectcount  | Number of hales that have disconnected during round moving |
| botcount  | Number of hales chosen that were bots |
| haledropped | True if any hale dropped by suicide or disconnect and were not replaced between round start, and round moving. |
| nohale | True if the round started to move without any hales |
| halelist | Object of hales to iterate over |

####halelist
Each object in the halelist object will have a numbered key, starting from 0.

| Key  | Description |
| ------------- | ------------- |
| team  | 2 - Red Team, 3 - Blue Team |
| title | NOT always the same as the parent 'haletitle', but the title for individual hales. |
| health | The remaining health of the hale at round end |
| maxhealth | Maximum health of the hale |
| lives | Number of lives the hale has left, NEVER can be less than 1 |
| maxlives | Maximum lives of the hale |
| isafk | True if hale was AFK near round start |
| isbot | True if hale is a bot |
| issuicide | True if hale suicided |
| isdisconnect | True if hale disconnected |

##Minions

| Key  | Description |
| ------------- | ------------- |
| team  | 2 - Red Team, 3 - Blue Team  |
| startcount  | Number of minions at round start, calculated when players can move.  |
| endcount  | Number of minions at round end  |
| inroundspawns  | Number of players that spawned on the hale team while round is moving  |
| deaths  | Number of minions that have died while round is moving |
| disconnects  | Number of minions that have diconnected while round is moving |
| damagecount | Overall damage done by minions |
| ffdamagecount | Overall Friendly Fire damage done by minions | 