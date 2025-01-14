## Enabled Room Name Format

This settings controls whether the mod is on or off and if it's on, what room name format is used.  
This setting can be manually changed in the main menu and in-game, see [User Settings](https://github.com/WafflesRVeryNice/Time_Switch/wiki/Settings#user-settings) or using the [Time Switch Control Trigger](https://github.com/WafflesRVeryNice/Time_Switch/wiki/Triggers#time-switch-control-trigger).  

Options: `off`, `simple`, `clean`

## Timelines (legacy timelines)

This setting controls how timelines are read.  

Options: `automatic detection`, `save to file`, `save to session`  

`automatic detection` allows the use of any 2 characters, except `_` and `-` which disable time switch.  

`save to file` and `save to session` both use "legacy timelines", when using these you must use `a` and `b` to designate timelines.  

> [!NOTE]
> Use of legacy timelines is required for maps that use multiple room name formats but is otherwise unnecessary

`save to file` will save this setting in `SaveData` which is only reset when deleting the save file - this is the recommended option for most maps.

`save to session` will save this setting to `Session` which is where data related to the current playthrough is stored, this is reset on `Return to Map` and `Restart Chapter` and preserved on `Save and Quit` and reloading the level with `F5`*.  

*needs verification

## User Settings

The room name format and legacy timelines settings can be changed in the main menu by player for use in maps that don't support time switch but may accidently have room names compatable with the mod (currently the only known occurence of this is in the start of 7A, using simple format with legacy timelines).  

These are user settings which can be overridden by the [Time Switch Control Trigger](https://github.com/WafflesRVeryNice/Time_Switch/wiki/Triggers#time-switch-control-trigger) (user settings are restored after leaving the map).  

The room name format setting can currently be accessed by players in-game, I plan on making this inaccessable when the setting is changed using the time switch control trigger. For now players are simply warned that changing this may break maps.