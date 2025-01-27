## Time Switch Control Trigger

This trigger can change the [Room Name Format Setting](https://github.com/WafflesRVeryNice/Time_Switch/wiki/Settings#enabled-room-name-format) and the [Legacy Timelines Setting](https://github.com/WafflesRVeryNice/Time_Switch/wiki/Settings#timelines-legacy-timelines).

![Screenshot 2025-01-13 192352 edited](https://github.com/user-attachments/assets/49525b51-1535-4408-b047-36ae51270a0f)

`Activate` determines when the trigger activates

+ `OnPlayerEnter` - when the player's hitbox first enters the trigger

+ `OnPlayerLeave` - first frame when the player's entire hitbox is outside the trigger (after being inside the trigger)

+ `OnRoomLoad` - same as `OnLevelLoad`, when the room the trigger is in loads, e.g. after a screen transition (triggers after the end of `Awake()`)

If `Only Once` is checked, the trigger will not trigger again until the map is loaded from the start or from a checkpioint*  

*needs verification

## Switch Timeline

Triggers Time Switch. 

`Activate` and `Only Once` work identically to their counterparts in the [Time Switch Control Trigger](https://github.com/WafflesRVeryNice/Time_Switch/wiki/Triggers#time-switch-control-trigger)

> [!NOTE]  
> The trigger will **not** work if the player time switches into the trigger when using `OnPlayerEnter` or time switches into the room when using `OnRoomLoad`

## Disable Player Input

`Player Input` disables/enables the player's ability to control time switch. When disabled the player can only time switch by activating a [Switch Timeline Trigger](https://github.com/WafflesRVeryNice/Time_Switch/wiki/Triggers#switch-timeline).

`Activate` and `Only Once` work identically to their counterparts in the [Time Switch Control Trigger](https://github.com/WafflesRVeryNice/Time_Switch/wiki/Triggers#time-switch-control-trigger)