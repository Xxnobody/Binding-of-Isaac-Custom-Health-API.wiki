Throughout a run, Custom Health API needs to read through a ton of data every game tick. In order to save processing power, many of the data points are saved to a cache table which is typically found/saved in a [PlayerData](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/PlayerData) table. Below is the basic structure each cache uses for storing data.

# HealthInOrder
`Table`

This is an array of tables containing the [HeartDatas](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/HeartData) for a player, that is sorted as the same sequence that the health bar renders. Each slot in the array has a data structure similar to the following: `{ Overlays: HeartData[], Other: HeartData, Red: HeartData }`

# RedHealthInRender
`HeartData[]`

An array of [HeartDatas](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/HeartData) that contains every Red health type [HealthTypes](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/Enums#healthtypes) the player has that is rendered.

# OverlayRenderMasks
`HeartData[][12]`

An array of arrays of [HeartDatas](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/HeartData) that contains every Overlay health type [HealthTypes](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/Enums#healthtypes) the player has that is rendered. This always contains 12 arrays of HeartData (one for each Heart slot).

# OtherHealthInRender
`HeartData[]`

An array of [HeartDatas](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/HeartData) that contains every Container/Soul health type [HealthTypes](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/Enums#healthtypes) the player has that is rendered.