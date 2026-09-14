Custom Health API saves data for each player in a table consisting of several data types. It is recommended to NOT change this data manually, and to use the functions provided by Custom Health API instead. There are a couple Helper functions available to help access this data as needed and can be accessed with `CustomHealthAPI.Helper`.

# GetSavedata
`PlayerData CustomHealthAPI.Helper.GetSavedata( EntityPlayer player )`

Returns the PlayerData of the provided player. This can return nil so extra steps should be taken to prevent errors.

# HasSavedata
`Boolean CustomHealthAPI.Helper.HasSavedata( EntityPlayer player )`

Returns true if the provided player has PlayerData.

# SetSavedata
`void CustomHealthAPI.Helper.HasSavedata( EntityPlayer player, PlayerData saveData )`

Overwrites the PlayerData of the provided player with the provided saveData.

# ClearSavedata
`void CustomHealthAPI.Helper.ClearSavedata( EntityPlayer player )`

Clears the provided player's PlayerData.

# ResetSavedata
`PlayerData CustomHealthAPI.Helper.ResetSavedata( EntityPlayer player )`

Clears the provided player's PlayerData, then returns a new PlayerData.


# Player Data Structure
A typical PlayerData is saved with the following attributes.

## Save
The Save section of a PlayerData consists of all of the player's health data and health cache.

### Cached

The CacheData Custom Health API is using/saving for this player.

### RedHealthMasks

RedHealthMasks contains an array of arrays that has all of the Red Health types stored as [HeartData](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/Heart-Data)s. This array does not include Health Containers, see OtherHealthMasks below.

The data structure looks similar to this: 
`{ RedHealthMasks: [[{Key:"RED_HEART",HP:2}, {Key:"RED_HEART",HP:2}], [{Key:"ROTTEN_HEART",HP:1}]], }`

### OtherHealthMasks

OtherHealthMasks contains an array of arrays that has all of the Soul Health types stored as [HeartData](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/Heart-Data)s.

The data structure looks similar to this: 
`{ OtherHealthMasks: [[{Key:"EMPTY_HEART",HalfCapacity:false,HP:0}, {Key:"EMPTY_HEART",HalfCapacity:false,HP:0}], [{Key:"SOUL_HEART",HP:2},{Key:"BLACK_HEART",HP:2},{Key:"BONE_HEART",HalfCapacity:false,HP:1}]], }`

### OverlayHealthMaskLayers

OverlayHealthMaskLayers contains an array of arrays that has all of the Overlay Health types stored as [HeartData](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/Heart-Data)s.

The data structure looks similar to this: 
`{ OverlayHealthMaskLayers: [[[{Key:"ETERNAL_HEART",HP:1}]],[[{Key:"GOLDEN_HEART",HP:0}]]], }`

## Persist
The Persist section of a PlayerData contains all other data points Custom Health API keeps track of over the course of a run for each player.

### HasFunGuyTransformation
`Boolean`
Tracks whether the player has the FunGuy transformation.

### HasLeviathanTransformation
`Boolean`

Tracks whether the player has the Leviathan transformation.

### HasSeraphimTransformation
`Boolean`

Tracks whether the player has the Seraphim transformation.

### LastDogmaNum
`Number (int)`

Tracks the amount of Dogma Collectibles this player has.

### LastNumGulletHearts
`Number (int)`

Tracks the amount of Greed's Gullet Collectibles this player has.

### SpawnedAsKeeper
`Boolean`

Tracks whether the player started the run as the Keeper player type.

### WoodenCrossesBrokenThisFloor
`Number (int)`

Tracks the amount of Wooden Cross Mantles this player has broken by being hit.
