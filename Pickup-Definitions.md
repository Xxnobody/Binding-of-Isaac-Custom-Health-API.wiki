A PickupDefinition is a table containing the main information Custom Health API stores for each EntityPickup upon registration of it.

# Variant
**`Number (int)`**

This is the Entity.Variant of a PickupDefinition. It is also used as the main Key for storing/loading the PickupDefinition.


# SubType
**`Number (int)`**

This is the Entity.SubType of a PickupDefinition.


# CollectSound
**`CHAPI Sound`**

The sound played when a pickup of this PickupDefinition is collected. Uses a [CHAPI Sound](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/CHAPI-Sound).


# DropSound
**`CHAPI Sound`**

The sound played when a pickup of this PickupDefinition drops on the ground. Uses a [CHAPI Sound](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/CHAPI-Sound).


# OnDrop
**`void Function(EntityPickup)`**

A function set to a PickupDefinition which is called whenever a Pickup registered to it is spawned. The pickup itself is sent when the function is called.


# CanCollect
**`void Function(EntityPlayer,EntityPickup)`**

A function set to a PickupDefinition which is called whenever a Pickup registered to it is touched by a player. The player and pickup itself is sent when the function is called.


# OnCollect
**`void Function(EntityPlayer,EntityPickup)`**

A function set to a PickupDefinition which is called whenever a Pickup registered to it is collected by a player. The player and pickup itself is sent when the function is called.


# AllowMagneto
**`Boolean`**

Sets whether the Collectible Magneto will pull pickups registered to this PickupDefinition.


# IsBattery
**`Boolean`**

Whether or not this PickupDefinition is a Battery pickup.


# IsBomb
**`Boolean`**

Whether or not this PickupDefinition is a Bomb pickup.


# IsCoin
**`Boolean`**

Whether or not this PickupDefinition is a Coin pickup.


# IsHeart
**`Boolean`**

Whether or not this PickupDefinition is a Heart pickup. This must be set to true for any of the Heart data points below to be registered.


## ManualAddHealth
**`Boolean`**

Sets whether or not heart pickups registered to this PickupDefinition add health manually. The OnCollect function will need to be set in order for these pickups to add health if this is set to true.


## HealthKeys
**`table (Array)`**

An array of [HealthDefinition](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/Health-Definitions) Keys associated with this PickupDefinition.


## HealthAmount
**`Number (int)`**

The amount of health that health pickups registered to this PickupDefinition will heal/add.


## AppleOfSodomValue
**`Number (int)`**

The amount of flies that health pickups registered to this PickupDefinition will spawn from the Apple of Sodom trinket.


## NoKeeperFly
**`Boolean`**

Whether health pickups registered to this PickupDefinition will spawn flies for players playing the keeper, with true meaning it won't spawn flies.


## AllowCandyHeartSoulLocketBonus
**`Boolean`**

Whether health pickups registered to this PickupDefinition will give bonuses to the Candy Heart / Soul Locket collectibles.


## AllowImmaculateConception
**`Boolean`**

Whether health pickups registered to this PickupDefinition will add to the Immaculate Conception collectible's counter.
