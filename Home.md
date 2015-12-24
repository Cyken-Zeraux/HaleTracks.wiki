HaleTracks Wiki

# Overview
Haletracks is a Team Fortress 2 Sourcemod plugin used to track statistical data given by the Freak Fortress 2 plugin.

Data tracking is split into 4 categories, and is created per round.

* General
* Mercs
* Hales
* Minions

##General

"version": "1.1",
		"hostname": "Test Futon",
		"address": "74.127.175.190",
		"map": "arena_badlands",
		"starttime": "12-21-15 22:11:20", 
		"endtime": "12-21-15 22:11:44", 
		"winteam": 3,
		"winreason": 2,
		"bluescore": 2,
		"redscore": 0, 


| First Header  | Second Header |
| ------------- | ------------- |
| hostname  | TF2 server name set by server in server.cfg  |
| address  | External IP address of the server  |
| map  | The map the round data was collected on  |
| starttime  | Date and time the round started, recorded when players first respawn, not when players are able to move.  |
| endtime  | Date and time the round ended |
| winteam | 1 - Stalemate, 2 - Red team won, 3 - Blue team won |
| winreason | 1 - Point was captured, 2 - All players of one team died |
| bluescore | |
| redscore | |