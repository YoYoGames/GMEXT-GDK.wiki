<a id="top"></a>

# **Xbox Live Module**

The GDK extension allows your Microsoft Store game to use all features from the Xbox Live services including stats, leaderboards, achievements and rich presence. This module contains all the functions that are available to handle Xbox Live services.

Xbox Live services can either be **Event-Based** or **Title-Managed** and **this choice is made on the Partner Center** (check the [help article on the Partner Center](https://gamemaker.zendesk.com/hc/en-us/articles/4411044955793-Microsoft-Partner-Center-Guide-for-Windows-Store-Xbox-Developers) for more information). The functions below are grouped according to these two systems.

## Event-Based Functions

The following functions are provided for event-based stats/leaderboards/achievements (Microsoft recommends using these for **stats** and **leaderboards** but not **achievements**):

* [xboxone_stats_setup](xbox_live#xboxone_stats_setup)
* [xboxone_check_privilege](xbox_live#xboxone_check_privilege)
* [xboxone_fire_event](xbox_live#xboxone_fire_event)
* [xboxone_read_player_leaderboard](xbox_live#xboxone_read_player_leaderboard)

## Title-Managed Functions

The following functions are provided for title-managed stats/leaderboards/achievements (Microsoft recommends using these for **achievements**):

* [xboxone_stats_add_user](xbox_live#xboxone_stats_add_user)
* [xboxone_stats_remove_user](xbox_live#xboxone_stats_remove_user)
* [xboxone_stats_flush_user](xbox_live#xboxone_stats_flush_user)
* [xboxone_stats_get_stat](xbox_live#xboxone_stats_get_stat)
* [xboxone_stats_get_stat_names](xbox_live#xboxone_stats_get_stat_names)
* [xboxone_stats_set_stat_int](xbox_live#xboxone_stats_set_stat_int)
* [xboxone_stats_set_stat_real](xbox_live#xboxone_stats_set_stat_real)
* [xboxone_stats_set_stat_string](xbox_live#xboxone_stats_set_stat_string)
* [xboxone_stats_delete_stat](xbox_live#xboxone_stats_delete_stat)
* [xboxone_stats_get_leaderboard](xbox_live#xboxone_stats_get_leaderboard)
* [xboxone_stats_get_social_leaderboard](xbox_live#xboxone_stats_get_social_leaderboard)
* [xboxone_achievements_set_progress](xbox_live#xboxone_achievements_set_progress)
* [xboxone_get_achievement](xbox_live#xboxone_get_achievement)
* [xboxone_get_achievements](xbox_live#xboxone_get_achievements)

## General Functions

The following functions can be used regardless of whether Event-Based or Title-Managed services are used:

* [xboxone_set_rich_presence](xbox_live#xboxone_set_rich_presence)
* [~~xboxone_gamertag_for_user~~ :no_entry:](xbox_live#xboxone_gamertag_for_user)
* [xboxone_unique_modern_gamertag_for_user](xbox_live#xboxone_unique_modern_gamertag_for_user)
* [xboxone_modern_gamertag_suffix_for_user](xbox_live#xboxone_modern_gamertag_suffix_for_user)
* [xboxone_modern_gamertag_for_user](xbox_live#xboxone_modern_gamertag_for_user)
* [xboxone_sprite_add_from_gamerpicture](xbox_live#xboxone_sprite_add_from_gamerpicture)

## Constants

This module includes a set of predefined constants that can be utilized for various purposes. Browse through the available constants to find values relevant to your needs and enhance the efficiency of your code.

* [xboxlive_achievement_filter](xbox_live#xboxlive_achievement_filter)
* [xboxlive_achievement_message_type](xbox_live#xboxlive_achievement_message_type)
* [xboxone_privilege](xbox_live#xboxone_privilege)
* [xboxone_privilege_result](xbox_live#xboxone_privilege_result)
* [XboxAchievementMediaAssetType](xbox_live#xboxachievementmediaassettype)
* [XboxAchievementRewardType](xbox_live#xboxachievementrewardtype)
* [XboxAchievementProgressState](xbox_live#xboxachievementprogressstate)
* [XboxAchievementType](xbox_live#xboxachievementtype)
* [XboxAchievementParticipationType](xbox_live#xboxachievementparticipationtype)

## Structs

The following structs describe the achievements returned by [xboxone_get_achievements](xbox_live#xboxone_get_achievements):

* [XboxAchievementTimeWindow](xbox_live#xboxachievementtimewindow)
* [XboxAchievementTitleAssociation](xbox_live#xboxachievementtitleassociation)
* [XboxAchievementRequirement](xbox_live#xboxachievementrequirement)
* [XboxAchievementProgression](xbox_live#xboxachievementprogression)
* [XboxAchievementMediaAsset](xbox_live#xboxachievementmediaasset)
* [XboxAchievementReward](xbox_live#xboxachievementreward)
* [XboxAchievementInformation](xbox_live#xboxachievementinformation)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# xboxone_achievements_set_progress

This function can be used to update the progress of an achievement. You supply the `user_id` as returned by the function [xboxone_get_user](base#xboxone_get_user), a string containing the `achievement`'s numeric ID (as assigned in the Partner Center when it was created), and finally the `progress` value to set (from 0 to 100).

The function may return one of the following errors:

|Error|Description|
|----|----|
|-1|Invalid `user_id` was specified.|
|-2|Xbox Live context could not be retrieved.|

> [!WARNING]
>
>  IMPORTANT Note that the achievement system will refuse updates that are lower than the current progress value.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [System Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/System.htm).

<br>

**Syntax:**

> ```gml
> xboxone_achievements_set_progress(user_id, achievement, progress)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[Pointer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The user ID pointer|
|achievement|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The achievement identification string (obtained from the Partner Center)|
|progress|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The new progress value of the achievement (is a value between 0 and 100)|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

(negative if error, otherwise the System Request ID)

<br>

**Triggers:**

> [System Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/System.htm)



|Key|Type|Description|
|----|----|----|
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"achievement result"`|
|requestID|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the request that fired this callback|
|achievement|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The achievement ID string passed to the function call|
|progress|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The updated progress value|
|error|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|This will be: `0` if the progress update was successful; `xboxone_achievement_already_unlocked` if the achievement was unlocked in a previous request; or a negative number with the error code if request fails|

<br>

**Example:**

```gml
requestId = xboxone_achievements_set_progress(user_id, "KilledFirstBoss", 100);
```
In the code above we're setting the `"KilledFirstBoss"` achievement as 100% complete, the function call will then return a request ID (`requestId`) that can be used inside an [System Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/System.htm) event.
```gml
if (async_load[? "event_type"] == "achievement result")
{
    if (async_load[? "requestID"] == requestId)
    {
        if (async_load[? "error"] >= 0)
        {
            show_debug_message("Request succeeded");
        }
    }
}
```
The code above matches the response against the correct **event_type** and **requestID**, and prints a debug message if the request was successful.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# xboxone_get_achievement

This function queries Xbox Live for the details of the given achievement, for the user specified.

The function may return one of the following errors:

|Error|Description|
|----|----|
|-1|Invalid `user_id` was specified.|
|-2|Xbox Live context could not be retrieved.|

> [!WARNING]
>
>  IMPORTANT Note that the achievement system will refuse updates that are lower than the current progress value.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [System Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/System.htm).

<br>

**Syntax:**

> ```gml
> xboxone_get_achievement(user_id, achievement)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[Pointer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The user ID pointer|
|achievement|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The achievement identification string (obtained from the Partner Center)|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

(negative if error, otherwise the System Request ID)

<br>

**Triggers:**

> [System Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/System.htm)



|Key|Type|Description|
|----|----|----|
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"achievement info"`|
|requestID|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the request that fired this callback.|
|achievement|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The achievement ID string passed to the function call.|
|progress|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The progress value.|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The UTF-8 encoded localized achievement name.|
|progress_state|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The state of a user's progress towards the earning of the achievement: `0` - unknown; `1` - achieved; `2` - not started; `3` - in progress.|
|userID|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The user ID pointer.|
|error|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|This will be: `0` if the progress update was successful; `xboxone_achievement_already_unlocked` if the achievement was unlocked in a previous request; or a negative number with the error code if the request failed.|

<br>

**Example:**

```gml
requestId = xboxone_get_achievement(user_id, "KilledFirstBoss");
```
In the code above we're setting the `"KilledFirstBoss"` achievement as 100% complete, the function call will then return a request ID (`requestId`) that can be used inside an [System Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/System.htm) event.
```gml
if (async_load[? "event_type"] == "achievement info")
{
    if (async_load[? "requestID"] == requestId)
    {
        if (async_load[? "error"] >= 0)
        {
            show_debug_message("Request succeeded");
            if (async_load[? "progress_state"] == 3) show_debug_message("We are almost there: " + string(async_load[? "progress"]));
            else if (async_load[? "progress_state"] == 1) show_debug_message("We did it!!");
        }
    }
}
```
The code above matches the response against the correct **event_type** and **requestID**, and prints a debug message if the request was successful.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# xboxone_get_achievements

Tries to obtain the state of many Xbox achievements of the specified criteria in one call, if that is possible. Triggers an Async - Social event.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [System Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/System.htm).

<br>

**Syntax:**

> ```gml
> xboxone_get_achievements(user_id, title_id=undefined, ach_type=undefined, unlocked_only=undefined, order_by=undefined, skip_items=undefined, max_items=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|User ID of the user to obtain the achievements of|
|title_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Title ID of the game to obtain the achievements from, defaults to the current Title ID if possible|
|ach_type|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Which achievement types to retrieve, defaults to All|
|unlocked_only|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether to obtain only unlocked achievements, defaults to false|
|order_by|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Achievement sort type, defaults to DefaultOrder|
|skip_items|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|How many achievements to skip, defaults to 0, so none|
|max_items|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|How many achievements to obtain in one call, defaults to 0, so as much as possible|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

This will be: `0` if the progress update was successful; `xboxone_achievement_already_unlocked` if the achievement was unlocked in a previous request; or a negative number with the error code if the request failed.

The function may return one of the following errors:

|Error|Description|
|----|----|
|-1|Invalid `user_id` was specified.|
|-2|Xbox Live context could not be retrieved.|

> [!WARNING]
>
>  IMPORTANT Note that the achievement system will refuse updates that are lower than the current progress value.

<br>

**Triggers:**

> [System Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/System.htm)



|Key|Type|Description|
|----|----|----|
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string "achievements info"|
|userID|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The user ID pointer.|
|error|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|This will be: `0` if the progress update was successful; `xboxone_achievement_already_unlocked` if the achievement was unlocked in a previous request; or a negative number with the error code if the request failed.|
|succeeded|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|whether the last HRESULT value indicated a failure or not|
|requestID|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the request that fired this callback.|
|achievements|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [XboxAchievementInformation](xbox_live#xboxachievementinformation)|an array of achievement information structs|

<br>

**Example:**

```gml
/// @desc Create
user_id = xboxone_get_activating_user(); // Don't actually use this in a real game!
req_id = xboxone_get_achievements(user_id);
/// @desc Async - System
if (async_load[? "event_type"] == "achievements info") {
	var al_req_id = async_load[? "requestID"];
	var al_user_id = async_load[? "userID"];
	if (al_req_id == req_id && al_user_id == user_id) {
		if (async_load[? "succeeded"]) {
			var al_achievements = async_load[? "achievements"];
			var al_achnum = array_length(al_achievements);
			for (var i = 0; i < al_achnum; i++) {
				var al_ach = al_achievements[i];
				show_debug_message("Name: " + al_ach.name + ", desc: " + al_ach.lockedDescription);
			}
		} else {
			// can't load achievements, tell the player
		}
		req_id = -1;
	}
}
```
The code above requests all achievements of the current user for the current title, then prints their names and locked descriptions.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# xboxone_check_privilege

With this function you can check whether the given user has a privilege. If you set the `attempt_resolution` argument to `true` and the privilege isn't enabled, it will also open a system dialogue (suspending the game) to prompt the user to upgrade their account or to get the privilege in a different way as required. If the user then acquires the required privilege, the function will return `true`.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [System Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/System.htm).

<br>

**Syntax:**

> ```gml
> xboxone_check_privilege(user_id, privilege_id, attempt_resolution)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[Pointer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The user ID pointer|
|privilege_id|[xboxone_privilege](xbox_live#xboxone_privilege)|The privilege to check for|
|attempt_resolution|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Requests for this privilege|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [System Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/System.htm)



|Key|Type|Description|
|----|----|----|
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"check_privilege_result"`|
|result|[xboxone_privilege_result](xbox_live#xboxone_privilege_result)|One or more (bit-wise combined) of the `xboxone_privilege_result_*` constants|
|privilege|[xboxone_privilege](xbox_live#xboxone_privilege)|The privilege you have requested|

<br>

**Example:**

```gml
var user_one = xboxone_get_activating_user();
xboxone_check_privilege(user_one, xboxone_privilege_multiplayer_sessions, true);
```
In the code above we are getting the ID of the user that launched the game (using the function [xboxone_get_activating_user](base#xboxone_get_activating_user)) and checking if they have privilege for multiplayer sessions and requesting for attempting resolution.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# xboxone_fire_event

This function can be used to fire a stat event. The `event_name` argument is the name of the event to be fired as defined in the Partner Center console for your game, and the following additional parameters will also depend on what you have a set up for the stat.

The function will return 0 if the event was sent (and should be received/processed by the server) or -1 if there was an error (e.g. your events manifest file is outdated).

> [!NOTE]
>
>  The first two parameters for an event usually default to the `user_id` (obtained from the [xboxone_get_user](base#xboxone_get_user) function) and the game's `scid` (obtained from the Microsoft Partner Center).

<br>

**Syntax:**

> ```gml
> xboxone_fire_event(event_name, params=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|event_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the event to be triggered|
|params|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|One or more arguments specifying the parameters to be passed to the event as individual arguments|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

(-1 on error, 0 if the function was successful)

<br>

**Example:**

```gml
var uid = xboxone_get_activating_user();
var result = xboxone_fire_event("PlayerSessionStart", uid, global.scid, 0, 42, 42);
```
In the code above we are firing the `"PlayerSessionStart"` event and passing some parameters, including the player's ID and the game's SCID as the first two parameters for the specified event.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# xboxone_read_player_leaderboard

This function allows you to read a leaderboard starting at the specified user, regardless of the user's rank or score, and ordered by percentile rank. You supply the `user_id` as returned by the function [xboxone_get_user](base#xboxone_get_user) and a `friendfilter` that is one of the [xboxlive_achievement_filter](xbox_live#xboxlive_achievement_filter) constants.

> [!WARNING]
>
>  IMPORTANT This function requires [xboxone_stats_setup](xbox_live#xboxone_stats_setup) before it can be used.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> xboxone_read_player_leaderboard(ident, user_id, numitems, friendfilter)
> ```

|Argument|Type|Description|
|----|----|----|
|ident|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The leaderboard ID (if filter is `xboxlive_achievement_filter_all_players`) or stat to read|
|user_id|[Pointer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The user ID pointer|
|numitems|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of items to retrieve|
|friendfilter|[xboxlive_achievement_filter](xbox_live#xboxlive_achievement_filter)|One of the `xboxlive_achievement_filter_*` constants|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

(-1 on error, any other value otherwise)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)



|Key|Type|Description|
|----|----|----|
|id|[xboxlive_achievement_message_type](xbox_live#xboxlive_achievement_message_type)|The constant `xboxlive_achievement_leaderboard_info`|
|leaderboardid|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique ID of the leaderboard as defined on the provider dashboard.|
|numentries|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of entries in the leaderboard that you have received.|
|PlayerN|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the player, where **N** is position within the received entries list.|
|PlayeridN|[Pointer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The unique user ID of the player **N**|
|RankN|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The rank of the player **N** within the leaderboard.|
|ScoreN|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The score of the player **N**|

<br>

**Example:**

```gml
var uid = xboxone_get_activating_user();
xboxone_read_player_leaderboard("MyLeaderboard", uid, 10, xboxlive_achievement_filter_all_players);
```
In the code above we are querying the leaderboard with the ID `"MyLeaderboard"` for the first 10 entries including all players.
We can catch the triggered callback using the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.
```gml
if (async_load[? "id"] == xboxlive_achievement_leaderboard_info)
{
    global.numentries = async_load[? "numentries"];
    for (var i = 0; i < numentries; i++)
    {
        global.playername[i] = async_load[? "Player" + string(i)];
        global.playerid[i] = async_load[? "Playerid" + string(i)];
        global.playerrank[i] = async_load[? "Rank" + string(i)];
        global.playerscore[i] = async_load[? "Score" + string(i)];
    }
}
```
The code above matches the response against the correct **id** and stores the information of the top player names, ids, ranks and scores in global arrays.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# xboxone_set_rich_presence

This function is used to set the rich presence string for the given user. A Rich Presence string shows the user's in-game activity after the name of the game that the user is playing, separated by a hyphen. This string is displayed under a player's Gamertag in the "Friends & Clubs" list as well as in the player's Xbox Live profile.
When using this function you need to supply the `user_id` for the user, and then you can flag the user as currently active in the game or not (using `true`/`false`). The next argument is the `rich_presence_string` ID to show, and then finally you can (optionally) supply a `scid` string. Note that this is an optional argument -- if you have called [xboxone_stats_setup](xbox_live#xboxone_stats_setup) you don't need to pass the `scid` here.

> [!TIP]
>
>  For more information on rich presence and how to set up the strings to use in the Partner Center, please see the Microsoft's [Rich Presence](https://docs.microsoft.com/en-us/gaming/xbox-live/features/social/presence/config/live-presence-config2) documentation.

> [!WARNING]
>
>  IMPORTANT On the Windows platform it is not possible to check your rich presence string during development (when it's a sandboxed project).

<br>

**Syntax:**

> ```gml
> xboxone_set_rich_presence(user_id, is_user_active, rich_presence_id, scid=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[Pointer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The user ID pointer|
|is_user_active|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Flag the user as active or not|
|rich_presence_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The rich present ID (defined in the Partner Center)|
|scid|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|:eight_pointed_black_star: OPTIONAL The Service Configuration ID string|

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
var user_one = xboxone_get_activating_user();
xboxone_set_rich_presence(user_one, true, "Playing_Challenge", global.scid);
```
In the code above we are getting the active user (using the function [xboxone_get_activating_user](base#xboxone_get_activating_user)) and setting its current presence string. We are providing a scid (`global.scid`), otherwise we were required to first call the function [xboxone_stats_setup](xbox_live#xboxone_stats_setup).

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# xboxone_gamertag_for_user

> :no_entry: This function was **deprecated** with version 3.0.1.

This function is used to get the gamer tag for the given user. This tag is displayed in a player's "Friends & Clubs" list as well as in the player's Xbox Live profile.

> [!NOTE]
>
>  For more information on gamer tags, please see the Microsoft's [Modern Gamertag](https://docs.microsoft.com/en-us/gaming/gdk/_content/gc/live/features/identity/user-profile/gamertags/live-modern-gamertags-overview) documentation.

<br>

**Syntax:**

> ```gml
> xboxone_gamertag_for_user(user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The user unique ID|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
var _user = xboxone_get_activating_user();
var _tag = xboxone_gamertag_for_user(_user);
show_debug_message(_tag);
```
In the code above we are getting the active user (using the function [xboxone_get_activating_user](base#xboxone_get_activating_user)) and getting its current gamertag.

<br>

**Versioning:**

* `3.0.1` - Function deprecated
<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# xboxone_unique_modern_gamertag_for_user

This function returns the [modern gamertag](https://learn.microsoft.com/en-us/gaming/gdk/_content/gc/live/features/identity/user-profile/gamertags/live-modern-gamertags-overview) (including the suffix) of a locally signed in user or a player in the current game session. If the player does not have a modern gamertag, the classic gamertag is returned instead.

> [!NOTE]
>
>  For more information on gamer tags, please see the Microsoft's [Modern Gamertag](https://docs.microsoft.com/en-us/gaming/gdk/_content/gc/live/features/identity/user-profile/gamertags/live-modern-gamertags-overview) documentation.

<br>

**Syntax:**

> ```gml
> xboxone_unique_modern_gamertag_for_user(user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The user unique ID|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
var _user = xboxone_get_activating_user();
var _tag = xboxone_unique_modern_gamertag_for_user(_user);
show_debug_message(_tag);
```

<br>

**Versioning:**

* `3.0.1` - Function added
<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# xboxone_modern_gamertag_suffix_for_user

This function returns the modern gamertag suffix of a locally signed in user or a player in the current game session (e.g. `"#1234"`). If the player does not have a modern gamertag or the modern gamertag does not include a suffix, an empty string is returned.

> [!NOTE]
>
>  For more information on gamer tags, please see the Microsoft's [Modern Gamertag](https://docs.microsoft.com/en-us/gaming/gdk/_content/gc/live/features/identity/user-profile/gamertags/live-modern-gamertags-overview) documentation.

<br>

**Syntax:**

> ```gml
> xboxone_modern_gamertag_suffix_for_user(user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The user unique ID|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
var _user = xboxone_get_activating_user();
var _tag = xboxone_modern_gamertag_suffix_for_user(_user);
show_debug_message(_tag);
```

<br>

**Versioning:**

* `3.0.1` - Function added
<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# xboxone_modern_gamertag_for_user

This function returns the modern gamertag (excluding suffix) of a locally signed in user or a player in the current game session.

> [!NOTE]
>
>  For more information on gamer tags, please see the Microsoft's [Modern Gamertag](https://docs.microsoft.com/en-us/gaming/gdk/_content/gc/live/features/identity/user-profile/gamertags/live-modern-gamertags-overview) documentation.

<br>

**Syntax:**

> ```gml
> xboxone_modern_gamertag_for_user(user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The user unique ID|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
var _user = xboxone_get_activating_user();
var _tag = xboxone_modern_gamertag_for_user(_user);
show_debug_message(_tag);
```

<br>

**Versioning:**

* `3.0.1` - Function added
<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# xboxone_stats_setup

This function needs to be called before you can use any of the other Xbox stat functions, and simply initializes the required libraries on the system. The `user_id` argument is the user ID as returned by the function [xboxone_get_user](base#xboxone_get_user), while the `scid` and `title_id` are the unique ID's for your game on the Microsoft Partner Center.

<br>

**Syntax:**

> ```gml
> xboxone_stats_setup(user_id, scid, title_id)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[Pointer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The user ID pointer.|
|scid|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Service Configuration ID (SCID)|
|title_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|(hex)|The title ID (as shown in `"MicrosoftGame.Config"`)|

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
var user_id = xboxone_get_user(0);
xboxone_stats_setup(user_id, "00000000-0000-0000-0000-000000000000", 0xFFFFFFFF);
```
In the code above first we retrieve the user ID of the user with index 0 (using the [xboxone_get_user](base#xboxone_get_user) function) and use it to set up the event-based stat system.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# xboxone_stats_add_user

This function can be used to add the given user to the statistics manager. This must be done before using any of the other stats functions to automatically sync the game with the Xbox Live server and retrieve the latest values. You supply the `user_id` as returned by the function [xboxone_get_user](base#xboxone_get_user), and the function will return -1 if there was an error or the `user_id` is invalid, or an async request ID if the function was successfully called.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> xboxone_stats_add_user(user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[Pointer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The user ID pointer|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

(-1 on error, otherwise an async request ID)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)



|Key|Type|Description|
|----|----|----|
|id|[xboxlive_achievement_message_type](xbox_live#xboxlive_achievement_message_type)|The constant `xboxlive_achievement_stat_event`|
|event|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"LocalUserAdded"`.|
|userid|[Pointer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The user ID associated with the request.|
|error|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|0 if successful, some other value on error.|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|:eight_pointed_black_star: OPTIONAL A string with an error message|

<br>

**Example:**

```gml
for(var i = 0; i < xboxone_get_user_count(); i++)
{
    user_id[i] = xboxone_get_user(i);
    xboxone_stats_add_user(user_id[i]);
}
```
In the code above we are looping through all the available users (using the function [xboxone_get_user_count](base#xboxone_get_user_count)) getting their user ID (using the [xboxone_get_user](base#xboxone_get_user) function) and adding them to the statistics manager.
We can catch the triggered callbacks using the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "event"] == "LocalUserAdded")
{
    if (async_load[? "error"] != 0)
    {
        show_debug_message("Error while adding user to statistics manager");
    }
}
```
The code above matches the response against the correct **event**, providing a failure message if **error** is not 0.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# xboxone_stats_delete_stat

This function can be used to delete a stat from the stat manager for the given user ID. You supply the user ID as returned by the function [xboxone_get_user](base#xboxone_get_user), then the stat string to delete. This clears the stat value and removes it from the stat manager, meaning it will no longer be returned by the functions [xboxone_stats_get_stat_names](xbox_live#xboxone_stats_get_stat_names) and [xboxone_stats_get_stat](xbox_live#xboxone_stats_get_stat).

<br>

**Syntax:**

> ```gml
> xboxone_stats_delete_stat(user_id, stat_name)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[Pointer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The user ID pointer.|
|stat_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The stat to be deleted.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

(-1 on error, any other value otherwise)

<br>

**Example:**

```gml
for (var i = 0; i < xboxone_get_user_count(); i++)
{
    user_id[i] = xboxone_get_user(i);
    xboxone_stats_delete_stat(user_id[i], "highScore");
}
```
In the code above we are looping though all the available users (using the function [xboxone_get_user_count](base#xboxone_get_user_count)) getting their user ID (using the [xboxone_get_user](base#xboxone_get_user) function) and deleting the stat `highScore` from each one of them.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# xboxone_stats_flush_user

This function can be used to flush the stats data for the given user from the statistics manager to the live server, ensuring that the server is up to date with the current values.  To use the function, you supply the `user_id` as returned by the function [xboxone_get_user](base#xboxone_get_user), and then give a priority value (0 for low priority and 1 for high priority). The function will will return -1 if there was an error or the user ID was invalid, or an async request ID if the function was successfully called.

> [!WARNING]
>
>  IMPORTANT According to Xbox documentation, developers should be careful not to call this too often as the Xbox system will rate-limit the requests, and the GDK Extension will also automatically flush stats approximately every 5 minutes.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> xboxone_stats_flush_user(user_id, high_priority)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[Pointer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The user ID pointer.|
|high_priority|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not flush is high priority.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

(-1 on error, otherwise an async request ID)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)



|Key|Type|Description|
|----|----|----|
|id|[xboxlive_achievement_message_type](xbox_live#xboxlive_achievement_message_type)|The constant `xboxlive_achievement_stat_event`|
|event|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"StatisticUpdateComplete"`.|
|userid|[Pointer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The user ID associated with the request.|
|error|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|0 if successful, some other value on error.|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A string with an error message|

<br>

**Example:**

```gml
for(var i = 0; i < array_length(user_ids); i++)
{
    xboxone_stats_flush_user(user_ids[i]);
}
```
In the code above we are looping though an array of user ids (`user_ids`) and flushing their local data to the live server.
We can catch the triggered callbacks using the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "event"] == "StatisticsUpdateComplete")
{
    if (async_load[? "error"] != 0)
    {
        show_debug_message("Error while updating user statistics");
    }
}
```
The code above matches the response against the correct **event**, providing a failure message if **error** is not 0.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# xboxone_stats_get_leaderboard

This function can be used to retrieve a global leaderboard with ranks for a given statistic. You supply the user ID (as returned by the function [xboxone_get_user](base#xboxone_get_user)), the stat string (as defined when you registered it as a "Featured Stat"), and then you specify a number of details about what leaderboard information you want to retrieve. Note that you can only retrieve a global leaderboard for `int` or `real` stats, but not for `string` stats.

> [!WARNING]
>
>  IMPORTANT Stats used in global leaderboards must be registered as "Featured Stats" in the Partner Center otherwise an error will be returned. If you want local (social) leaderboards, then please see the function [xboxone_stats_get_social_leaderboard](xbox_live#xboxone_stats_get_social_leaderboard).
> 
> [[Warning: IMPORTANT The user ID passed into this function should first be added to the statistics manager using the [xboxone_stats_add_user](xbox_live#xboxone_stats_add_user) function.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> xboxone_stats_get_leaderboard(user_id, stat, num_entries, start_rank, start_at_user, ascending)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[Pointer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The user ID pointer.|
|stat|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The stat to create the global leaderboard from.|
|num_entries|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of entries from the leaderboard to retrieve.|
|start_rank|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The rank in the leaderboard to start from (set to `0` if `start_at_user` is set to true).|
|start_at_user|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Set to `true` to start at the user ID.|
|ascending|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Set to `true` or ascending or `false` for descending order.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)



|Key|Type|Description|
|----|----|----|
|id|[xboxlive_achievement_message_type](xbox_live#xboxlive_achievement_message_type)|The constant `xboxlive_achievement_leaderboard_info`|
|event|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"GetLeaderboardComplete"`.|
|userid|[Pointer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The user ID associated with the request.|
|error|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|0 if successful, some other value on error.|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A string with an error message **[OPTIONAL]**|
|displayName|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique ID for the leaderboard as defined on the provider dashboard.|
|numentries|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of entries in the leaderboard that you have received.|
|PlayerN|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the player, where **N** is position within the received entries list.|
|PlayeridN|[Pointer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The unique user ID of the player **N**|
|RankN|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The rank of the player **N** within the leaderboard.|
|ScoreN|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The score of the player **N**|

<br>

**Example:**

```gml
xboxone_stats_get_leaderboard(user_id, "GlobalTime", 20, 1, false, true);
```
In the code above we are querying a leaderboard for the stat `"GlobalTime"` with the first 20 entries starting on rank 1 in ascending order.
We can catch the triggered callback using the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.
```gml
if (async_load[? "id"] == achievement_leaderboard_info)
{
    if (async_load[? "event"] == "GetLeaderboardComplete")
    {
        global.numentries = async_load[? "numentries"];
        for (var i = 0; i < numentries; i++)
        {
            global.playername[i] = async_load[? "Player" + string(i)];
            global.playerid[i] = async_load[? "Playerid" + string(i)];
            global.playerrank[i] = async_load[? "Rank" + string(i)];
            global.playerscore[i] = async_load[? "Score" + string(i)];
        }
    }
}
```
The code above matches the response against the correct **id** and **event** and stores the information of the top player names, ids, ranks and scores in global arrays.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# xboxone_stats_get_social_leaderboard

This function can be used to retrieve a social leaderboard with ranks for a given statistic. You supply the user ID (as returned by the function [xboxone_get_user](base#xboxone_get_user)), the stat string (as defined when you created it using the `xboxone_stats_set_stat_*` functions), and then you specify a number of details about what leaderboard information you want to retrieve.

Note that you can only retrieve a social leaderboard for int or real stats, but not for string stats, and that if you flag the `favourites_only` argument as `true`, then the results will only contain data for those friends that are marked by the user as "favorites".

> [!WARNING]
>
>  IMPORTANT The user ID passed into this function should first be added to the statistics manager using the [xboxone_stats_add_user](xbox_live#xboxone_stats_add_user) function.

> [!TIP]
>
>  Stats used in social leaderboards do not need to be registered as "Featured Stats" in the Partner Center.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> xboxone_stats_get_social_leaderboard(user_id, stat, num_entries, start_rank, start_at_user, ascending, favourites_only)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[Pointer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The user ID pointer.|
|stat|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The stat to create the global leaderboard from.|
|num_entries|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of entries from the leaderboard to retrieve.|
|start_rank|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The rank in the leaderboard to start from (set to `0` if `start_at_user` is set to true).|
|start_at_user|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Set to `true` to start at the user ID.|
|ascending|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Set to `true` or ascending or `false` for descending order.|
|favourites_only|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Set to `true` to show only friends that are marked as favourites.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)



|Key|Type|Description|
|----|----|----|
|id|[xboxlive_achievement_message_type](xbox_live#xboxlive_achievement_message_type)|The constant `xboxlive_achievement_leaderboard_info`|
|event|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"GetLeaderboardComplete"`.|
|userid|[Pointer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The user ID associated with the request.|
|error|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|0 if successful, some other value on error.|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A string with an error message **[OPTIONAL]**|
|displayName|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique ID for the leaderboard as defined on the provider dashboard.|
|numentries|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of entries in the leaderboard that you have received.|
|PlayerN|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the player, where **N** is position within the received entries list.|
|PlayeridN|[Pointer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The unique user ID of the player **N**|
|RankN|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The rank of the player **N** within the leaderboard.|
|ScoreN|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The score of the player **N**|

<br>

**Example:**

```gml
xboxone_stats_get_social_leaderboard(user_id, "GlobalTime", 20, 1, false, true, true);
```
In the code above we are querying a leaderboard for the stat `"GlobalTime"` with the first 20 entries starting on rank 1 in ascending order, selecting only friends marked as favourites.
We can catch the triggered callback using the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).
```gml
if (async_load[? "id"] == achievement_leaderboard_info)
{
    if (async_load[? "event"] == "GetLeaderboardComplete")
    {
        global.numentries = async_load[? "numentries"];
        for (var i = 0; i < numentries; i++)
        {
            global.playername[i] = async_load[? "Player" + string(i)];
            global.playerid[i] = async_load[? "Playerid" + string(i)];
            global.playerrank[i] = async_load[? "Rank" + string(i)];
            global.playerscore[i] = async_load[? "Score" + string(i)];
        }
    }
}
```
The code above matches the response against the correct **id** and **event** and store the information of the top favourite friends player names, ids, ranks and scores in global arrays.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# xboxone_stats_get_stat

This function can be used to retrieve a single stat value from the stat manager for the given user. You supply the `user_id` as returned by the function [xboxone_get_user](base#xboxone_get_user), and then the `stat_name` as defined when you created it using one of the `xboxone_stats_set_stat_*` functions. The return value can be either a string or a real (depending on the stat being checked) or the GML constant `undefined` if the stat does not exist or there has been an error.

> [!WARNING]
>
>  IMPORTANT The user ID passed into this function should first be added to the statistics manager using the [xboxone_stats_add_user](xbox_live#xboxone_stats_add_user) function.

<br>

**Syntax:**

> ```gml
> xboxone_stats_get_stat(user_id, stat_name)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[Pointer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The user ID pointer.|
|stat_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The statistic to get.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm) or [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

(The value for the given stat) or undefined

<br>

**Example:**

```gml
if (game_over == true)
{
    if (xboxone_stats_get_stat(user_id, "PercentDone") < 100)
    {
        var _val = (global.LevelsFinished / global.LevelsTotal)*100;
        xboxone_stats_set_stat_real(user_id, "PercentDone", _val);
    }
}
```
In the code above we are checking if the given user complete percentage (`"PercentDone"`) is less then 100 and if so updated it to a new value (using the [xboxone_stats_set_stat_real](xbox_live#xboxone_stats_set_stat_real) function).

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# xboxone_stats_get_stat_names

This function can be used to retrieve all the defined stats from the stat manager for the given user. You supply the user ID as returned by the function [xboxone_get_user](base#xboxone_get_user), and the function returns an array of strings containing the statistics for the user. If an error occurs or the user has no stats, an empty array will be returned.

> [!WARNING]
>
>  IMPORTANT The user ID passed into this function should first be added to the statistics manager using the [xboxone_stats_add_user](xbox_live#xboxone_stats_add_user) function.

<br>

**Syntax:**

> ```gml
> xboxone_stats_get_stat_names(user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[Pointer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The user ID pointer.|

<br>

**Returns:**

> [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

Array with all the stat names

<br>

**Example:**

```gml
var _stats = xboxone_stats_get_stat_names(user_id);
for (var i = 0; i < array_length(_stats); i++)
{
    xboxone_stats_delete_stat(user_id, _stats[i]);
}
```
In the code above we are getting an array of stat names (`_stats`) for a given user and looping through it deleting each stat (using the [xboxone_stats_delete_stat](xbox_live#xboxone_stats_delete_stat) function).

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# xboxone_stats_remove_user

This function can be used to remove (unregister) the given user from the statistics manager, performing a flush of the stat data to the live server. According to the Xbox documentation the game does not have to remove the user from the stats manager, as the GDK Extension will periodically flush the stats anyway.

To use the function, you supply the `user_id` as returned by the function [xboxone_get_user](base#xboxone_get_user), and the function will return -1 if there was an error or the user ID was invalid, or any other value if the function was successfully called.

> [!WARNING]
>
>  IMPORTANT The user ID passed into this function should first be added to the statistics manager using the [xboxone_stats_add_user](xbox_live#xboxone_stats_add_user) function.

> [!WARNING]
>
>  IMPORTANT Removing the user can return an error if the statistics that have been set on the user are invalid (such as the stat names containing non-alphanumeric characters).

> [!TIP]
>
>  If you want to flush the stats data to the live server at any time without removing the user, you can use the function [xboxone_stats_flush_user](xbox_live#xboxone_stats_flush_user).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> xboxone_stats_remove_user(user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[Pointer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The user ID pointer.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

(-1 on error, any other value otherwise)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)



|Key|Type|Description|
|----|----|----|
|id|[xboxlive_achievement_message_type](xbox_live#xboxlive_achievement_message_type)|The constant `xboxlive_achievement_stat_event`|
|event|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"LocalUserRemoved"`.|
|userid|[Pointer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The user ID associated with the request.|
|error|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|0 if successful, some other value on error.|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A string with an error message|

<br>

**Example:**

```gml
for(var i = 0; i < array_length(user_ids); i++)
{
    xboxone_stats_remove_user(user_ids[i]);
}
```
In the code above we are looping through an array of user ids (`user_ids`) and removing them from the statistics manager.
We can catch the triggered callbacks using the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).
```gml
if (async_load[? "event"] == "LocalUserRemoved")
{
    if (async_load[? "error"] != 0)
    {
        show_debug_message("Error while removing user from statistics manager");
    }
}
```
The code above matches the response against the correct **event**, providing a failure message if **error** is not 0.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# xboxone_stats_set_stat_int

This function can be used to set the value of a stat for the given user ID. You supply the user ID as returned by the function [xboxone_get_user](base#xboxone_get_user), then the stat string to set (if the stat string does not already exist then a new stat will be created and set to the given value) and a value (an **integer** ) to set the stat to. Note that the stat name must be alphanumeric only, with no symbols or spaces.

> [!WARNING]
>
>  IMPORTANT The user ID passed into this function should first be added to the statistics manager using the [xboxone_stats_add_user](xbox_live#xboxone_stats_add_user) function.

> [!TIP]
>
>  When setting a stat value, any previous values will be overwritten, therefore it is up to you to determine if the stat value should be updated or not (i.e. check that the high score is actually the highest) by comparing to the current stat value with the new one before setting it.

<br>

**Syntax:**

> ```gml
> xboxone_stats_set_stat_int(user_id, stat_name, stat_value)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[Pointer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The user ID pointer.|
|stat_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The statistic to set.|
|stat_value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The value to set the stat to.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

(-1 on error, any other value otherwise)

<br>

**Example:**

```gml
var _highscore = 123;
xboxone_stats_set_stat_int(users_ids[0], "Highscore", _highscore);
```
In the code above we are setting the stat `"Highscore"` of the selected user (`user_ids[0]`) to a new value, overwriting any previous recorded value.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# xboxone_stats_set_stat_real

This function can be used to set the value of a stat for the given user ID. You supply the user ID as returned by the function [xboxone_get_user](base#xboxone_get_user), then the stat string to set (if the stat string does not already exist then a new stat will be created and set to the given value) and a value (a **real**) to set the stat to. Note that the stat name must be alphanumeric only, with no symbols or spaces.

> [!WARNING]
>
>  IMPORTANT The user ID passed into this function should first be added to the statistics manager using the [xboxone_stats_add_user](xbox_live#xboxone_stats_add_user) function.

> [!TIP]
>
>  When setting the stat value, any previous values will be overwritten, therefore it is up to you to determine if the stat value should be updated or not (i.e. check that the high score is actually the highest) by comparing to the current stat value with the new one before setting it.

<br>

**Syntax:**

> ```gml
> xboxone_stats_set_stat_real(user_id, stat_name, stat_value)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[Pointer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The user ID pointer.|
|stat_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The statistic to set.|
|stat_value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The value to set the stat to.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

(-1 on error, any other value otherwise)

<br>

**Example:**

```gml
var _bestTime = 123.45;
xboxone_stats_set_stat_real(users_ids[0], "BestTime", _bestTime);
```
In the code above we are setting the stat `"BestTime"` of the selected user (`user_ids[0]`) to a new value, overwriting any previous recorded value.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# xboxone_stats_set_stat_string

This function can be used to set the value of a stat for the given user ID. You supply the user ID as returned by the function [xboxone_get_user](base#xboxone_get_user), then the stat string to set (if the stat string does not already exist then a new stat will be created and set to the given value) and a value (a **string**) to set the stat to. Note that the stat name must be alphanumeric only, with no symbols or spaces.

> [!WARNING]
>
>  IMPORTANT The user ID passed into this function should first be added to the statistics manager using the [xboxone_stats_add_user](xbox_live#xboxone_stats_add_user) function.

> [!TIP]
>
>  When setting the stat value, any previous values will be overwritten, therefore it is up to you to determine if the stat value should be updated or not (i.e. check that the high score is actually the highest) by comparing to the current stat value with the new one before setting it.

<br>

**Syntax:**

> ```gml
> xboxone_stats_set_stat_string(user_id, stat_name, stat_value)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[Pointer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The user ID pointer.|
|stat_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The statistic to set.|
|stat_value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value to set the stat to.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

(-1 on error, any other value otherwise)

<br>

**Example:**

```gml
xboxone_stats_set_stat_string(users_ids[0], "Team", "YoYo Games");
```
In the code above we are setting the stat `"Team"` of the selected user (`user_ids[0]`) to a new value, overwriting any previous recorded value.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# xboxone_sprite_add_from_gamerpicture

With this function you can get the gamer picture for a given user.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Image Loaded Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Image_Loaded.htm).

<br>

**Syntax:**

> ```gml
> xboxone_sprite_add_from_gamerpicture(user_id, image_size, x_orig, y_orig)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[Pointer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The user ID to get the gamer picture for.|
|image_size|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Size of the sprite to be returned, pass 1 for 64x64, 2 for 208x208 and 3 for 424x424. Any other value defaults to 1.|
|x_orig|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Indicate the x position of the origin in the sprite.|
|y_orig|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Indicate the y position of the origin in the sprite.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

(The sprite id, only valid after the async event)

<br>

**Triggers:**

> [Image Loaded Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Image_Loaded.htm)



|Key|Type|Description|
|----|----|----|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The complete path to the file you requested.|
|id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the resource that you have loaded. This will be the same as the variable that you have assigned the resource to.|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Returns a value of less than 0 for an error.|

<br>

**Example:**

```gml
current_user_sprite = xboxone_sprite_add_from_gamerpicture(user_id, 2, 0, 0);
```
In the code above we request the gamer picture to be loaded as a sprite with an origin of 0, 0 and a size of 208x208.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# XboxAchievementMediaAssetType

Enumeration values that indicate the media asset type associated with the achievement.

These constants are referenced by the following structs:

* [XboxAchievementMediaAsset](xbox_live#xboxachievementmediaasset)

<br>

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# XboxAchievementRewardType

Enumeration values that indicate the reward type for an achievement.

These constants are referenced by the following structs:

* [XboxAchievementReward](xbox_live#xboxachievementreward)

<br>

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# XboxAchievementProgressState

Enumeration values that indicate the state of a player's progress towards unlocking an achievement.

These constants are referenced by the following structs:

* [XboxAchievementInformation](xbox_live#xboxachievementinformation)

<br>

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# XboxAchievementType

Enumeration values that indicate the achievement type.

These constants are referenced by the following structs:

* [XboxAchievementInformation](xbox_live#xboxachievementinformation)

<br>

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# XboxAchievementParticipationType

Enumeration values that indicate the participation type for an achievement.

These constants are referenced by the following structs:

* [XboxAchievementInformation](xbox_live#xboxachievementinformation)

<br>

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# xboxlive_achievement_filter



These constants are referenced by the following functions:

* [xboxone_read_player_leaderboard](xbox_live#xboxone_read_player_leaderboard)

<br>

|Member|Description|
|----|----|
|`xboxlive_achievement_filter_all_players`||
|`xboxlive_achievement_filter_friends_only`||
|`xboxlive_achievement_filter_favorites_only`||
|`xboxlive_achievement_filter_friends_alt`||
|`xboxlive_achievement_filter_favorites_alt`||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# xboxlive_achievement_message_type



These constants are referenced by the following functions:

* [xboxone_read_player_leaderboard](xbox_live#xboxone_read_player_leaderboard)
* [xboxone_stats_add_user](xbox_live#xboxone_stats_add_user)
* [xboxone_stats_flush_user](xbox_live#xboxone_stats_flush_user)
* [xboxone_stats_get_leaderboard](xbox_live#xboxone_stats_get_leaderboard)
* [xboxone_stats_get_social_leaderboard](xbox_live#xboxone_stats_get_social_leaderboard)
* [xboxone_stats_remove_user](xbox_live#xboxone_stats_remove_user)

<br>

|Member|Description|
|----|----|
|`xboxlive_achievement_our_info`|Previously `achievement_our_info`|
|`xboxlive_achievement_friends_info`|Previously `achievement_friends_info`|
|`xboxlive_achievement_leaderboard_info`|Previously `achievement_leaderboard_info`|
|`xboxlive_achievement_achievement_info`|Previously `achievement_achievement_info`|
|`xboxlive_achievement_pic_loaded`|Previously `achievement_pic_loaded`|
|`xboxlive_achievement_challenge_completed`|Previously `achievement_challenge_completed`|
|`xboxlive_achievement_challenge_completed_by_remote`|Previously `achievement_challenge_completed_by_remote`|
|`xboxlive_achievement_challenge_received`|Previously `achievement_challenge_received`|
|`xboxlive_achievement_challenge_list_received`|Previously `achievement_challenge_list_received`|
|`xboxlive_achievement_challenge_launched`|Previously `achievement_challenge_launched`|
|`xboxlive_achievement_player_info`|Previously `achievement_player_info`|
|`xboxlive_achievement_purchase_info`|Previously `achievement_purchase_info`|
|`xboxlive_achievement_msg_result`|Previously `achievement_msg_result`|
|`xboxlive_achievement_stat_even`|Previously `achievement_stat_even`|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# xboxone_privilege



These constants are referenced by the following functions:

* [xboxone_check_privilege](xbox_live#xboxone_check_privilege)

<br>

|Member|Description|
|----|----|
|`xboxone_privilege_internet_browsing`||
|`xboxone_privilege_social_network_sharing`||
|`xboxone_privilege_share_kinect_content`||
|`xboxone_privilege_video_communications`||
|`xboxone_privilege_communications`||
|`xboxone_privilege_user_created_content`||
|`xboxone_privilege_multiplayer_sessions`||
|`xboxone_privilege_sessions`||
|`xboxone_privilege_fitness_upload`||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# xboxone_privilege_result



These constants are referenced by the following functions:

* [xboxone_check_privilege](xbox_live#xboxone_check_privilege)

<br>

|Member|Description|
|----|----|
|`xboxone_privilege_result_aborted`|The check was aborted|
|`xboxone_privilege_result_banned`|The user is banned|
|`xboxone_privilege_result_no_issue`|There are no privilege issues with the user|
|`xboxone_privilege_result_purchase_required`|The user must purchase something additional, usually a subscription, for access|
|`xboxone_privilege_result_restricted`|The user is restricted from access, usually through parental controls|
|`xboxone_privilege_result_unknown`|Unknown result|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# XboxAchievementTimeWindow

Represents an interval of time during which an achievement can be unlocked.

This struct is referenced by the following structs:

* [XboxAchievementInformation](xbox_live#xboxachievementinformation)

<br>

|Member|Type|Description|
|----|----|----|
|startDate|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The start date and time of the achievement time window. (date-time value or 0)|
|endDate|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The end date and time of the achievement time window. (date-time value or 0)|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# XboxAchievementTitleAssociation

Represents the association between a title and achievements.

This struct is referenced by the following structs:

* [XboxAchievementInformation](xbox_live#xboxachievementinformation)

<br>

|Member|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The UTF-8 encoded localized name of the title.|
|titleId|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The title ID.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# XboxAchievementRequirement

Represents requirements for unlocking the achievement.

This struct is referenced by the following structs:

* [XboxAchievementProgression](xbox_live#xboxachievementprogression)

<br>

|Member|Type|Description|
|----|----|----|
|id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The UTF-8 encoded achievement requirement ID.|
|currentProgressValue|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A UTF-8 encoded value that indicates the current progress of the player towards meeting the requirement.|
|targetProgressValue|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The UTF-8 encoded target progress value that the player must reach in order to meet the requirement.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# XboxAchievementProgression

Represents progress details about the achievement, including requirements.

This struct is referenced by the following structs:

* [XboxAchievementInformation](xbox_live#xboxachievementinformation)

<br>

|Member|Type|Description|
|----|----|----|
|requirements|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [XboxAchievementRequirement](xbox_live#xboxachievementrequirement)|The actions and conditions that are required to unlock the achievement.|
|timeUnlocked|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The timestamp when the achievement was first unlocked. (date-time value or 0)|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# XboxAchievementMediaAsset

Represents a media asset for an achievement.

This struct is referenced by the following structs:

* [XboxAchievementReward](xbox_live#xboxachievementreward)
* [XboxAchievementInformation](xbox_live#xboxachievementinformation)

<br>

|Member|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The UTF-8 encoded name of the media asset, such as "tile01".|
|mediaAssetType|[XboxAchievementMediaAssetType](xbox_live#xboxachievementmediaassettype)|The type of media asset.|
|url|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The UTF-8 encoded URL of the media asset.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# XboxAchievementReward

Represents a reward that is associated with the achievement.

This struct is referenced by the following structs:

* [XboxAchievementInformation](xbox_live#xboxachievementinformation)

<br>

|Member|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The UTF-8 encoded localized reward name.|
|description|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The UTF-8 encoded description of the reward.|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The UTF-8 encoded title-defined reward value (data type and content varies by reward type).|
|rewardType|[XboxAchievementRewardType](xbox_live#xboxachievementrewardtype)|The reward type.|
|valueType|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The UTF-8 encoded property type of the reward value string.|
|mediaAsset|[XboxAchievementMediaAsset](xbox_live#xboxachievementmediaasset) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The media asset associated with the reward. If the reward type is gamerscore, this will be undefined. If the reward type is in_app, this will be a media asset. If the reward type is art, this may be a media asset or undefined.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# XboxAchievementInformation

These structs are returned in an array by [xboxone_get_achievements](xbox_live#xboxone_get_achievements) inside the Async event.

This struct is referenced by the following functions:

* [xboxone_get_achievements](xbox_live#xboxone_get_achievements)

<br>

|Member|Type|Description|
|----|----|----|
|id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The UTF-8 encoded achievement ID.|
|serviceConfigurationId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Service Configuration ID (SCID) that is associated with the achievement.|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The UTF-8 encoded localized achievement name.|
|titleAssociations|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [XboxAchievementTitleAssociation](xbox_live#xboxachievementtitleassociation)|The game/app titles associated with the achievement.|
|progressState|[XboxAchievementProgressState](xbox_live#xboxachievementprogressstate)|The state of a user's progress towards the earning of the achievement.|
|progression|[XboxAchievementProgression](xbox_live#xboxachievementprogression)|The progression object containing progress details about the achievement, including requirements.|
|mediaAssets|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [XboxAchievementMediaAsset](xbox_live#xboxachievementmediaasset)|The media assets associated with the achievement, such as image IDs.|
|platformsAvailableOn|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The UTF-8 encoded collection of platforms that the achievement is available on.|
|isSecret|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the achievement is secret.|
|unlockedDescription|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The UTF-8 encoded description of the unlocked achievement.|
|lockedDescription|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The UTF-8 encoded description of the locked achievement.|
|productId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The UTF-8 encoded product_id the achievement was released with. This is a globally unique identifier that may correspond to an application, downloadable content, etc.|
|type|[XboxAchievementType](xbox_live#xboxachievementtype)|The type of achievement, such as a challenge achievement.|
|participationType|[XboxAchievementParticipationType](xbox_live#xboxachievementparticipationtype)|The participation type for the achievement, such as group or individual.|
|available|[XboxAchievementTimeWindow](xbox_live#xboxachievementtimewindow)|The time window during which the achievement is available. Applies to Challenges.|
|rewards|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [XboxAchievementReward](xbox_live#xboxachievementreward)|The collection of rewards that the player earns when the achievement is unlocked.|
|estimatedUnlockTime|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The estimated time that the achievement takes to be earned.|
|deepLink|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A UTF-8 encoded deep link for clients that enables the title to launch at a desired starting point for the achievement.|
|isRevoked|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A value that indicates whether or not the achievement is revoked by enforcement.|

<br>


---
