Throughout a run, Custom Health API needs to read through a ton of data every game tick. In order to save processing power, many of the data points are saved to a cache table which is typically found/saved in a [PlayerData](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/PlayerData) table. Below is the basic structure each cache uses for storing data.

# HealthInOrder
`Table`

This is an array of tables containing the [HeartDatas](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/HeartData) for a player, that is sorted as the same sequence that the health bar renders. Each slot in the array has a data structure similar to the following:
 `{ Overlays: HeartData[], Other: HeartData, Red: HeartData }`

# RedHealthInRender
`HeartData[]`

An array of [HeartDatas](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/HeartData) that contains every Red health type [HealthTypes](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/Enums#healthtypes) the player has that is rendered.

# OverlayRenderMasks
`HeartData[][12]`

An array of arrays of [HeartDatas](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/HeartData) that contains every Overlay health type [HealthTypes](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/Enums#healthtypes) the player has that is rendered. This always contains 12 arrays of HeartData (one for each Heart slot).

# OtherHealthInRender
`HeartData[]`

An array of [HeartDatas](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/HeartData) that contains every Container/Soul health type [HealthTypes](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/Enums#healthtypes) the player has that is rendered.

# TotalKeys
`Table`

A table containing HealthDefinition Keys (String) and the amount (int) the cache is tracking for this player. The total amount is equal to the slot each on takes up, meaning Empty Hearts and Black Hearts alike will return 1 for each.

# TotalHPOfKey
`Table`

A table containing HealthDefinition Keys (String) and the amount (int) the cache is tracking for this player. The total amount is equal to how much each heart is full, meaning a Full Soul heart returns 2 and a Rotten Heart returns 1.

# TotalBoneHPBasegame
`Number (int)`

The total number of Bone Hearts the cache is tracking for this player.

# TotalBrokenHP
`Number (int)`

The total number of Broken Hearts the cache is tracking for this player.

# TotalHP
`Number (int)`

The total number of Red Hearts the cache is tracking for this player.

# TotalMaxHP
`Number (int)`

The total number of Containers the cache is tracking for this player.

# TotalRedHPBasegame
`Number (int)`

The total number of Red Hearts in Containers the cache is tracking for this player.

# TotalSoulHPBasegame
`Number (int)`

The total number of Soul Hearts the cache is tracking for this player.