# Overview
Haletracks is a Team Fortress 2 Sourcemod plugin used to track statistical data given by the Freak Fortress 2 plugin.

For development, please reference the [Data Breakdown](https://github.com/Cyken-Zeraux/HaleTracks/wiki/Data-Breakdown) and the rest of this page.

#Operation

Haletracks works in 3 states.
## State 1 - Round Start
HT's state will be 1 when the round first starts with the 'teamplay_round_start' or 'arena_round_start' events.
Data is reset and defaults are set to be overwritten during the round.

####Convars
Convars are reloaded every time this state is initialized. This means that any convars changed during a round wont be active until the next round.

####Pre-Round Drops
A 'Drop' would be when a hale disconnects or suicides while the round is preparing. Normally FF2 will prevent a suicide, or optionally will replace a hale, but HT will independantly calculate hale spawns and drops. If the number of drops is higher than spawns, then the 'haledropped' data key will be true.

##State 2 - Round Moving
HT's state will be 2 when the round starts to move with the 'teamplay_round_active' event. This is when players and the hale can normally move from their spawn and the battle takes place. Naturally this is where most of the data detection is activated.

####NoHale
'NoHale' is when a round starts without any hales because the server did not replace the dropped hale(s). This is calculated at round moving.

####Hale AFK near round start
HT impliments an independent AFK tracker that will only track hale eye movement, preventing any 3rd party attacks, including airblasts, from causing the hale to not be detected, unlike popular AFK managers which track both eyes and position.

This tracker works transparently and will not kick or interact with the hale in any way as AFK managers do, instead it will simply log in the HT output data that the hale was AFK.

There are some instances where a player may just move their character and not use a mouse for the user-set detection period. This is a known side effect of such detection, however it is very rare in normal circumstances.

####Hale Suicides
HT will detect suicides by a combination of event values from the 'player_death' event. No commands are hooked to, instead any sort of suicide command will be counted as suicide.
List of known commands counted as suicide:
* sm_slay
* kill
* explode
* spectate
* changeteam
* changeclass
* bot_kill

####Mercenaries
Mercenary stats are mostly self explanatory. The damage counters under 'classdamage' are calculated by adding the damages of each class together as they happen in the 'player_hurt' event. 

####Minions
Minions are players on the hales team that are not hales. This is calculated as such, and get most of the same detection's as mercenaries.

##State 3 - Round End
HT's state will be 3 when the round ends with the 'arena_win_panel' event. All data is compiled into strings that fit the JSON format and is added to 

##Performance
Using a stat tracker that slows down your server is counter productive to statistical accuracy. HaleTracks takes advantage of 'down times' of a round, being the round start and round end, to make gameplay during the round seamless. Along with this, the nature of ADT arrays are used to avoid needless iterations by updating both an Indexed array, and a 'Push' array.

//TO-DO: Add benchmarks baby.
Example:

```
new Handle:g_HTRACKS_array;
new Handle:g_HTRACKS_arrayIndex;
g_HTRACKS_array = CreateArray();
g_HTRACKS_arrayIndex = CreateArray(1, MaxClients+1);


//Optimized
new client = 6;
new y = GetArrayCell(g_HTRACKS_arrayIndex, client);
if (y == 1) {
    //true    
}

//Unoptimized
new size = GetArraySize(g_HTRACKS_array);
new client = 6;
for(new z = 0; z < size; z++) {
    new y = GetArrayCell(g_HTRACKS_array, z);
    if(y == client)
    {
        //true
    }    
}
```



##Semantics
HaleTracks is in the process of complying to the Sourcemod 1.7 Transitional Syntax to ensure future compatibility and make an example for other plugins.



