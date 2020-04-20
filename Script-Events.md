# Events Overview

Todo: A brief explanation of how to hook up events and create a script method.


## Module Events

| Script | Description | Notes |
| --- | --- | --- |
| mod_acquire | Runs when a player acquires an item. | |
| mod_activate | Runs when a player activates an item. | |
| mod_enter | Runs when a player enters the server. | |
| mod_exit | Runs when a player exits the server. | |
| mod_abort_cs | Runs when a player aborts a cutscene. | |
| mod_heartbeat | Runs once every six seconds. | If you are iterating over players, don't use this event. Instead, hook the interval_pc_6s event because it will be more performant. |
| mod_load | Runs when the module loads. | Very useful for caching and other one-time actions. |
| mod_chat | Runs when a player sends a chat message. | Recommended to use the NWNX chat event instead of this one. |
| mod_dying | Runs when a player is dying. | |
| mod_death | Runs when a player dies. | |
| mod_equip | Runs when a player equips an item. | Recommended to use the NWNX equip event instead of this one. |
| mod_level_up | Runs when a player levels up. | Don't use this. We never execute it with our system. |
| mod_respawn | Runs when a player respawns. | |
| mod_rest | Runs when a player rests. | The only time we use this is to open the rest menu. Don't use it for any other purpose. |
| mod_unequip | Runs when a player unequips an item. | This event is preferable over the NWNX event if you need to get the item being unequipped. If you don't need that, the NWNX event is recommended instead of this one. |
| mod_unacquire | Runs when a player loses an item. | |
| mod_user_def | Module's user defined event. | We don't have a use for this. Recommended to avoid using this one. |

## Interval Events

| Script | Description | Notes |
| --- | --- | --- |
| interval_pc_6s | Runs on an individual player every six seconds. | OBJECT_SELF is the player in this event. Code absolutely needs to be performant on this event. Avoid using it unless you absolutely need it. |
| interval_pc_1s | Runs on an individual player every second. | OBJECT_SELF is the player in this event. Code absolutely needs to be performant on this event. Avoid using it unless you absolutely need it. |

## Area Events

| Script | Description | Notes |
| --- | --- | --- |
| area_enter | Runs when a creature enters an area. | Be sure to filter area-specific scripts down to the resref of the area. |
| area_exit | Runs when a creature exits an area. | Be sure to filter area-specific scripts down to the resref of the area. |
| area_heartbeat | Runs every six seconds. | Be sure to filter area-specific scripts down to the resref of the area. Avoid using this unless it's absolutely necessary. |
| area_user_def | Area user defined events. | We don't have a use for this. Recommend avoiding using this one. |

## Server Events

| Script | Description | Notes |
| --- | --- | --- |
| app_shutdown | Runs when the application shuts down. | Can be useful to ensure any async threads finish or if any final cleanup needs to be done. |

## NWNX Events

NOTE: Please refer to the NWNX documentation on using these events. The information there will be more accurate and up to date. https://github.com/nwnxee/unified/blob/master/Plugins/Events/NWScript/nwnx_events.nss

| Script (Before) | Script (After) | Description | Notes |
| --- | --- | --- | --- |
| asso_add_bef | asso_add_aft | |
| asso_rem_bef | asso_rem_aft | |