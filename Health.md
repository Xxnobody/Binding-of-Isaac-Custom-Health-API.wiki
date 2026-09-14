Custom Health API provides several functions to help manipulate the health of players, similar to vanilla but with more features. All functions can be accessed with `CustomHealthAPI.Library`.

# AddHealth
**`void CustomHealthAPI.Library.AddHealth ( EntityPlayer player, String Key, Number amount, Boolean ignoreTaintedMaggieDoubling, Boolean ignoreBethanyCharges, Boolean avoidRemovingBone, Boolean ignoreStrength, Boolean ignoreAlabasterBox, Boolean ignoreHaveAHeart, Boolean ignoreShardOfGlass, Boolean ignoreSpiritShackles, Boolean skipRgonCallbacks )`**

Adds the provided amount of the provided [HealthDefinition](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/Health-Definitions) Key to the provided player, properly calling the PRE_ADD_HEALTH callback. If a negative amount is provided, then health is removed instead.

* If **ignoreTaintedMaggieDoubling** is true, then the health provided will not be doubled for Tainted Magdalene players.
* If **ignoreBethanyCharges** is true, then Bethany and Tainted Bethany players will not be given charges where appropriate. This **does not** let them gain the charges as health.
* If **avoidRemovingBone** is true, Bone health will not be effected when health is removed.
* If **ignoreStrength** is true, Temporary health (i.e. Strength Card) will not be effected when health is removed.
* If **ignoreAlabasterBox** is true, charges will not be added to Alabaster Boxes and instead to the player.
* If **ignoreHaveAHeart** is true, the rules of the challenge Have a Heart will be ignored.
* If **ignoreShardOfGlass** is true, then the Shard of Glass timer will not stop after gaining health from this.
* If **ignoreSpiritShackles** is true, the Spirit Shackles will not be reset after gaining health from this.
* If **skipRgonCallbacks** is true, then Repentogon callbacks such as MC_PRE_PLAYER_ADD_HEARTS will not be called.

# GetHPOfKey
**`int CustomHealthAPI.Library.GetHPOfKey ( EntityPlayer player, String Key )`**

Returns the total amount the provided player has of the provided [HealthDefinition](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/Health-Definitions) Key, with most hearts counting as 2. If the player has has 2 full Soul Hearts this will return 4. If the player has 2 Red Heart Containers and the provided Key is "RED_HEART", but the player has only 1 full and 1 half full Red Hearts this will return 3. If the player has 1 Rotten Heart, this will return 1.

# GetHealthInOrder
**`Table[] CustomHealthAPI.Library.GetHealthInOrder( EntityPlayer player )`**

Returns an ordered array of tables containing Red and Other [HeartData](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/Heart-Data)s for the provided player. Each table in the array uses the following data structure: {Red = HeartData, Other = HeartData}

# RemoveRedKey
**`void CustomHealthAPI.Library.RemoveRedKey ( EntityPlayer player, Number(int) index )`**

Removes the Red Health at the provided index from the provided player.

# RemoveOtherKey
**`void CustomHealthAPI.Library.RemoveOtherKey ( EntityPlayer player, Number(int) index )`**

Removes the Container/Soul Health at the provided index from the provided player.

# CanPickHeart
**`Boolean CustomHealthAPI.Library.CanPickHeart( EntityPlayer player, EntityPickup pickup )`**

Returns true if the provided pickup is a heart and if the provided player can gain the heart.

# CanPickHeart
**`Boolean CustomHealthAPI.Library.CanPickHeart( EntityPlayer player, String key )`**

Returns true if the provided player can pickup a heart using the provided [HealthDefinition](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/Health-Definitions) Key.