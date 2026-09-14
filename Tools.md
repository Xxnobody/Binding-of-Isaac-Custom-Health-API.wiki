Custom Health API provides several tools for modders to access and manipulate the data within itself. All functions can be access with `CustomHealthAPI.Library`.

# ClearHPCache
**`void CustomHealthAPI.Library.ClearHPCache( EntityPlayer player )`**

Clears the CHAPI health cache for the provided player.

# ResetPlayerData
**`void CustomHealthAPI.Library.ResetPlayerData( EntityPlayer player, Boolean includeOtherData )`**

Clears the CHAPI health data for the provided player. If includeOtherData is provided as true, then this also clears the extra miscellaneous data CHAPI saves for the player. 

# PlayHealthCollectSound
**`void CustomHealthAPI.Library.PlayHealthCollectSound( String key )`**

Plays the health CollectSound of the HealthDefinition using the provided key.

# PlayCustomPickupCollectSound
**`void CustomHealthAPI.Library.PlayCustomPickupCollectSound( Int pickupVariant, Int pickupSubtype )`**

Plays the pickup CollectSound of the PickupDefinition using the provided pickupVariant and pickupSubtype.
