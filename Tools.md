# Library
Custom Health API provides several tools for modders to access and manipulate the data within itself. All functions can be access with `CustomHealthAPI.Library`.

## ClearHPCache
**`void CustomHealthAPI.Library.ClearHPCache( EntityPlayer player )`**

Clears the [CacheData](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/Cache-Data) for the provided player.

## ResetPlayerData
**`void CustomHealthAPI.Library.ResetPlayerData( EntityPlayer player, Boolean includeOtherData )`**

Clears the [PlayerData](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/Player-Data) for the provided player. If includeOtherData is provided as true, then this also clears the extra miscellaneous data CHAPI saves for the player. 

## PlayHealthCollectSound
**`void CustomHealthAPI.Library.PlayHealthCollectSound( String key )`**

Plays the health CollectSound of the HealthDefinition using the provided key.

## PlayCustomPickupCollectSound
**`void CustomHealthAPI.Library.PlayCustomPickupCollectSound( Int pickupVariant, Int pickupSubtype )`**

Plays the pickup CollectSound of the PickupDefinition using the provided pickupVariant and pickupSubtype.

# Helpers
Custom Health API also comes with many helper functions, some for internal use and some for everyone. All functions can be accessed with `CustomHealthAPI.Helper`.

## CanAffordPrice
`Boolean CustomHealthAPI.Helper.CanAffordPrice( EntityPlayer player, int price )`

Returns true if the provided player can afford the provided price. Number above 0 check the amount of cents they have, while prices under 0 check if they can afford devil deal prices. (See [here](https://moddingofisaac.com/docs/rep/enums/PickupPrice.html) for more information)

## CanAffordPickup
`Boolean CustomHealthAPI.Helper.CanAffordPrice( EntityPlayer player, EntityPickup pickup )`

Returns true if the provided player can afford the provided pickup.

## EmptyAllHealth
`void CustomHealthAPI.Helper.EmptyAllHealth( EntityPlayer player )`

Empties all containers the provided player owns, but does not remove the containers themselves. 

## GetPlayerIndex
`String CustomHealthAPI.Helper.GetPlayerIndex( EntityPlayer player )`

Returns the specific ID of the provided player using their RNG. This ID is set to each player over the course of a run.

## IsFoundSoul
`Boolean CustomHealthAPI.Helper.IsFoundSoul( EntityPlayer player )`

Returns true if the provided player is a Found Soul.

## PlayerHasCoinHealth [REPENTOGON]
`Boolean CustomHealthAPI.Helper.PlayerHasCoinHealth( EntityPlayer player )`

Returns true if the provided player has Coin Health normally.

## PlayerIsBoneHeartOnly
`Boolean CustomHealthAPI.Helper.PlayerIsBoneHeartOnly( EntityPlayer player, Boolean ignoreTheSoul )`

Returns true if the provided player can only gain Bone Health Types (i.e. The Forgotten). If ignoreTheSoul is provided as true, then The Soul PlayerTypes will return false.

## PlayerIsHealthless [REPENTOGON]
`Boolean CustomHealthAPI.Helper.PlayerIsHealthless( EntityPlayer player, Boolean ignoreTaintedSoul )`

Returns true if the provided player doesn't have health normally (i.e. Lost). If ignoreTaintedSoul is provided as true, then Tainted Soul PlayerTypes will return false.

## PlayerIsIgnored
`Boolean CustomHealthAPI.Helper.PlayerIsIgnored( EntityPlayer player )`

Returns true if the provided player has no Health (i.e. Lost) or is not currently loaded (e.g. The Forgotten swapped to the Soul).

## PlayerIsRedHealthless
`Boolean CustomHealthAPI.Helper.PlayerIsSoulHeartOnly( EntityPlayer player, Boolean ignoreTheSoul )`

Returns true if the provided player can't gain Red Health Types (i.e. Blue Baby). If ignoreTheSoul is provided as true, then The Soul PlayerTypes will return false.

## PlayerIsSoulHeartOnly
`Boolean CustomHealthAPI.Helper.PlayerIsSoulHeartOnly( EntityPlayer player, Boolean ignoreTheSoul )`

Returns true if the provided player can only gain Soul Health Types (i.e. Blue Baby). If ignoreTheSoul is provided as true, then The Soul PlayerTypes will return false.

## RemoveAllHealth
`void CustomHealthAPI.Helper.RemoveAllHealth( EntityPlayer player )`

Removes all health and data from the provided player, effectively creating a clean slate health-wise.