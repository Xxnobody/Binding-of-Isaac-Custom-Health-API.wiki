A HeartData table is the main information Custom Health API stores for each heart a player has. Below is the typical structure saved for each heart.

# Key
**`String`**

The [HealthDefinition](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/Health-Definitions) Key of the stored heart.

# HP
**`Number (int)`**

How much health the stored heart currently has. 0 means it is empty, 1 means it is either half (if HalfCapacity is true) or full.

# HalfCapacity
**`Boolean`**

Whether the stored heart can be halved (e.g. Red, Soul, Black health).