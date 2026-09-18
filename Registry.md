Here you'll find documentation on the various registry functions for Custom Health API. All off these methods can be access using `CustomHealthAPI.Library`.

# Health Registry
There are six main health Registry methods, each requiring a 'key' and a HealthDefinition table (See [Health Definitions](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/Health-Definitions) for more information). Key's should follow the the standard CHAPI format of full capitalization (e.g. "RED_HEART").

## RegisterRedHealth
`void RegisterRedHealth ( string Key, HealthDefinition info )`

Registers a Red HealthType using the provided key and info. These fill Empty Containers, Bone Hearts, etc.

## RegisterSoulHealth
`void RegisterSoulHealth ( string Key, HealthDefinition info )`

Registers a Soul HealthType using the provided key and info. These don't require containers and render after them, like Soul or Black hearts.

## RegisterHealthContainer
`void RegisterHealthContainer ( string Key, HealthDefinition info )`

Registers a Container HealthType using the provided key and info. These can hold the various registered Red Health Types.

## RegisterHealthOverlay
`void RegisterHealthOverlay ( string Key, HealthDefinition info )`

Registers an Overlay HealthType using the provided key and info. These render over hearts, like Golden and Eternal Hearts.

## RegisterAfterHealthIcon
`void RegisterAfterHealthIcon ( string Key, HealthDefinition info )`

Registers an Icon HealthType using the provided key and info. These appear after a health bar such as the Holy Mantle indicator.

## RegisterBelowHealthIcon
`void RegisterBelowHealthIcon ( string Key, HealthDefinition info )`

Registers a Icon HealthType using the provided key and info. Like Icons but renders below a health bar.

# Pickup Registry
The registry Custom Health API uses to keep track of the various health pickups. Stuff like Red Hearts, Scarred Hearts, Soul Hearts, etc.

## RegisterPickupEntity
`void RegisterPickupEntity ( Number(int) Var, Number(int) Sub, PickupDefinition Info )`

Registers a pickup to Custom Health API using Entity.SubType, Entity.SubType, and a [PickupDefinition](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/Pickup-Definitions).

## RegisterHeartPickup
`void RegisterHeartPickup ( Number(int) Variant, Number(int) SubType, PickupDefinition Info )`

Registers a pickup as a Heart entity using Entity.SubType, Entity.SubType, and a [PickupDefinition](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/Pickup-Definitions). This can also be achieved by setting Info.IsHeart to true while using RegisterPickupEntity instead.


# Registry Tools
Custom Health API Also provides several tools to help work with its registry.

## DefineContainerForRedHealth
`void DefineContainerForRedHealth ( String RedKey, String ContainerKey, table AnimationFilenames, table AnimationNames )`

A useful function for converting a Container to a certain Red Health type.

## GetHealthDefinition
`HealthDefinition GetHealthDefinition ( String Key )`

Returns a HealthDefinition of the supplied key if one exists.

## GetInfoOfKey
`Variable GetInfoOfKey ( String Key, String Var )`

A nil-safe function for getting the value of a HealthDefinition using a Key and Var.

## GetInfoOfHealth
`Variable GetInfoOfHealth ( HealthDefinition Info, String Var )`

A nil-safe function for getting the value of a HealthDefinition using a Var.

## GetPickupHeartKeys
`array GetPickupHeartKeys ( Entity pickup )`

Returns an array of every HealthDefinition key registered to the supplied pickup.

## GetPickupHearts
`array GetPickupHearts ( Entity pickup )`

Returns an array of every HealthDefinition registered to the supplied pickup.

## GetPickupDefinition
`PickupDefinition GetPickupDefinition ( Number(int) Variant, Number(int) SubType )`

Returns a PickupDefinition using the supplied Entity.Variant and Entity.SubType if one exists.

## GetDefinitionFromPickup
`PickupDefinition GetDefinitionFromPickup ( Entity pickup )`

Returns a PickupDefinition of the supplied pickup if one exists.


