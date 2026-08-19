Here you'll find documentation on the various Library functions for Custom Health API. All off these methods can be access using `CustomHealthAPI.Library`.

# Health Registry
There are six main health Registry methods, each requiring a 'key' and a HealthDefinition table (See [Health Definitions](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/Health-Definitions) for more information). Key's should follow the the standard CHAPI format of full capitalization (e.g. "RED_HEART").

## RegisterRedHealth
`void RegisterRedHealth ( Key [as String], info [as HealthDefinition] )`

Registers a Red Health Type, which will fill Empty Containers, Bone Hearts, etc.

## RegisterSoulHealth
`void RegisterSoulHealth ( Key [as String], info [as HealthDefinition] )`

Registers a Soul Health Type, such as Soul or Black hearts.

## RegisterHealthContainer
`void RegisterHealthContainer ( Key [as String], info [as HealthDefinition] )`

Registers a Container that can hold the various registered Red Health Types.

## RegisterHealthOverlay
`void RegisterHealthOverlay ( Key [as String], info [as HealthDefinition] )`

Registers an overlay such as Golden Hearts.

## RegisterAfterHealthIcon
`void RegisterAfterHealthIcon ( key [as String], info [as HealthDefinition] )`

Registers a health icon that appears after a health bar such as the Holy Mantle indicator.

## RegisterBelowHealthIcon
`void RegisterBelowHealthIcon ( key [as String], info [as HealthDefinition] )`

Registers a health icon that appears below a health bar.

# Pickup Registry
The registry Custom Health API uses to keep track of the various health pickups. Stuff like Red Hearts, Scarred Hearts, Soul Hearts, etc.

## RegisterHeartPickup
`void RegisterHeartPickup ( var [as Entity.Variant], subt [as Entity.SubType], info [as PickupDefinition] )`

Registers a pickup as a Heart entity.