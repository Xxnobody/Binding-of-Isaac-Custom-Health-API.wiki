Custom Health API provides several tools for modders to access and manipulate the data within itself. All functions can be access with `CustomHealthAPI.Library`.

# CanPickHeart
**`Boolean CanPickHeart ( EntityPlayer player, EntityPickup pickup )`**

Returns true if the provided player can gain the provided pickup.

# CanPickKey
**`Boolean CanPickKey ( EntityPlayer player, String Key )`**

Returns true if the provided player can gain the provided HealthDefinition Key.

# ClearHPCache
**`void GetHPOfKey ( EntityPlayer player )`**

Clears the CHAPI health cache for the provided player.

# GetHPOfKey
**`int GetHPOfKey ( EntityPlayer player, String Key )`**

Returns the total amount the provided player has of the provided HealthDefinition Key. If the player has has 2 full Soul Hearts this will return 4. If the player has 2 Red Heart Containers and the provided Key is "RED_HEART", but the player has only 1 full and 1 half full Red Hearts this will return 3.
