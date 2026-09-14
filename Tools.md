Custom Health API provides several tools for modders to access and manipulate the data within itself. All functions can be access with `CustomHealthAPI.Library`.

# ClearHPCache
**`void CustomHealthAPI.Library.ClearHPCache( EntityPlayer player )`**

Clears the CHAPI health cache for the provided player.

# ResetPlayerData
**`void CustomHealthAPI.Library.ResetPlayerData( EntityPlayer player, Boolean includeOtherData )`**

Clears the CHAPI health data for the provided player. If includeOtherData is provided as true, then this also clears the extra miscellaneous data CHAPI saves for the player. 

# GetHPOfKey
**`int CustomHealthAPI.Library.GetHPOfKey ( EntityPlayer player, String Key )`**

Returns the total amount the provided player has of the provided HealthDefinition Key. If the player has has 2 full Soul Hearts this will return 4. If the player has 2 Red Heart Containers and the provided Key is "RED_HEART", but the player has only 1 full and 1 half full Red Hearts this will return 3.
