## Overview

For the time switch mod to work you must make 2 versions of every room where it should be possible to time switch and set the [Room Name Format Setting](https://github.com/WafflesRVeryNice/Time_Switch/wiki/Settings#enabled-room-name-format) to the room name format you're using, using the [Time Switch Control Trigger](https://github.com/WafflesRVeryNice/Time_Switch/wiki/Triggers#time-switch-control-trigger).

These room must follow one of 2 [Room Name Formats](https://github.com/WafflesRVeryNice/Time_Switch/wiki/Room-Name-Formats).  

Simple - `_xxName`  
Clean - `xxxName_`

where `_` is the timeline, `x` is a character in the identifier and `Name` is anything you want it to be.

> [!IMPORTANT]
> Maps that require time switch to complete must use a [Time Switch Control Trigger](https://github.com/WafflesRVeryNice/Time_Switch/wiki/Triggers#time-switch-control-trigger) to turn on time switch before the player is required to use it  

> [!NOTE]
> It is highly recommended to tutorialise the time switch mechanic or at least include an input prompt using a tutorial bird. See [Tutorial Bird (birb)](https://github.com/WafflesRVeryNice/Time_Switch/wiki#tutorial-bird-birb).  

## Mapping with Time Switch  

### Map Layout  

Time Switch requires 2 versions of each room, simple make the map as normally would and make it again a set number of units away (copy and paste the room and rename it or make a new room and copy & paste the tiles, entities etc).  

In this map the rooms are offset by 200 units, the first room has the default room size (40x23).  

<img src="https://github.com/user-attachments/assets/5ea490d4-da16-45c2-a58e-08e95f5ecc3a" width="478.6" height="305.6">

You may also choose to offset the rooms horizontally (first room uses the default size).  

<img src="https://github.com/user-attachments/assets/1f4b9ed6-c2a9-4410-918a-9cd0354be490" width="478.6" height="305.6">

Time switch is not dependant on room positions, so both of these setups would work with time switch. Even if one is objectively better and it's obviously not the left one.  

<img src="https://github.com/user-attachments/assets/90e9cf03-f081-4d53-b00c-32d245260fbe" width="833.3" height="300">

---

### Tutorial bird (birb)  

To display the time switch button prompt in a tutorial bird enter `mod:TimeSwitch/TimeSwitchBind` into the `control` field.

---

### Room/Asset Loading  

Time switch works the same as a room transition \- all entities (including triggers) in the previous room (that aren't global/persistent) are unloaded and the entities in the new room are loaded in their default state.  

This means that when time switching back to the other timeline all the entities will be loaded in their default state again.  

*Example:*  
If the player causes crumble blocks to disappear in one timeline switches to the other, then switches back, the crumble blocks will reappear, this allows players to stay on crumble blocks indefinitely. The crumble block doesn't have to disappear since reloading the entity resets the timer.  
> [!NOTE]
> If you want a way to fix this, you can request a trigger to allow entities to persist across time switch

---

### Camera

Camera tagets are unaffected by time switch. If there isn't a camera target trigger in the other room the camera will center on Maddie as it normally would when leaving the trigger and if there is another camera target trigger in the other room it will seamlessly transition to the new target.  

When time switching the player will lose any camera offset that they currently have. The camera will (peacfully) center on Maddie. If there's camera offset trigger in the other room, it'll seamlessly transition to the new offset.

> [!NOTE]
> If you want a way to fix this, you can request a setting to preserve camera offsets across time switch

---

### oops (what happens when...)

***The player time switches on the same frame they die***  

On current patch (1.5.4) this happens:  
https://youtu.be/h1iU9rryAeE  

In 1.0.0 this would completely softlock the game. You'd float at the y value where you died and be able to move left/right with Ice Movement<sup>TM</sup>. You cannot access the pause menu or die (again) in this state, so the only option is Alt \+ F4 / task-manager end task.  

I have no idea when or how I fixed this.

***The player time switches into tiles***  

Now they're stuck.  

If they are only partially inside the tile(s) they can sometimes dash out.  

If you replace the tiles with a `Crumble Wall On Rumble` block(s) and place a `Rumble` trigger inside them, the block(s) will crumble before the player gets stuck. However `Rumble` triggers all rumble-based blocks in the room, so it may be better to use Sorbet Helper's `Crumble On Flag Block`.  

***The player time switches while hitting a Badeline boss***  

One of 3 things can happen.  

1. nothing  

2. The player retains the slow-motion effect after time switching, the player keeps the effect until they enter another room or time switch (this is as fun as it sounds).  

3. The player retains the glitch effect after time switching, the player keeps the effect until they enter another room or time switch.  
