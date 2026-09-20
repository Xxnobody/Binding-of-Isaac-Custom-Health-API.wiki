Custom Health API provides plenty of [ModCallbacks](https://moddingofisaac.com/docs/rep/enums/ModCallbacks.html) for modders to utilize. ModCallbacks for CHAPI can be added/removed the same way standard ModCallbacks are using [Mod Reference](https://moddingofisaac.com/docs/rep/ModReference.html). When using a CHAPI ModCallback, utilize the [Enum](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/Enums#callbacks) with `CustomHealthAPI.Enums.Callbacks`.

Name | Function Args | Optional Args | Return Type
----|------|:----:|----
[ON_SAVE](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/ModCallbacks#on_save) | ([HealthBackup](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/Health-Backups), isPreGameExit [boolean]) | - | void
[ON_LOAD](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/ModCallbacks#on_load) | - | - | [HealthBackup](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/Health-Backups)
[PRE_ADD_HEALTH](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/ModCallbacks#pre_add_health) | ([EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html), [HealthDefinition](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/Health-Definitions) Key [string], Amount [int]) | [PlayerType](https://moddingofisaac.com/docs/rep/PlayerType.html) | boolean / <br>(string, int)
[POST_ADD_HEALTH](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/ModCallbacks#post_add_health) | ([PlayerType](https://moddingofisaac.com/docs/rep/PlayerType.html), [EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html), [HealthDefinition](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/Health-Definitions) Key [string], Amount [int]) | - |void
[PRE_RENDER_HP_BAR](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/ModCallbacks#pre_render_hp_bar) | ([EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html), playerSlot [int], renderOffset [Vector], flip [boolean]) | [PlayerType](https://moddingofisaac.com/docs/rep/PlayerType.html) | boolean / table
[POST_RENDER_HP_BAR](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/ModCallbacks#post_render_hp_bar) | ([PlayerType](https://moddingofisaac.com/docs/rep/PlayerType.html), [EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html),  playerSlot [int], renderOffset [Vector], totalHealthRendered [int], flip [boolean], scale [Vector], [Color](https://moddingofisaac.com/docs/rep/Color.html)) | - | void
[PRE_RENDER_HOLY_MANTLE](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/ModCallbacks#pre_render_holy_mantle) | ([EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html), healthIndex [int], extraOffset [Vector], flip [boolean], scale [Vector], [Color](https://moddingofisaac.com/docs/rep/Color.html)) | [PlayerType](https://moddingofisaac.com/docs/rep/PlayerType.html) | table
[POST_RENDER_HOLY_MANTLE](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/ModCallbacks#post_render_holy_mantle) | ([PlayerType](https://moddingofisaac.com/docs/rep/PlayerType.html), [EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html),  playerSlot [int], healthIndex [int]) | - | void

# ON_SAVE
Called whenever Custom Health API saves data.

Returning any value will have no effect on later callback executions.

Name | Function Args | Optional Args | Return Type
----|------|:----:|----
ON_SAVE | ([HealthBackup](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/Health-Backups), isPreGameExit [bool]) | - | void


# ON_LOAD
Called whenever Custom Health API loads data.

Return a [HealthBackup](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/Health-Backups) to have CHAPI load it.

Name | Function Args | Optional Args | Return Type
----|------|:----:|----
ON_LOAD | - | - | [HealthBackup](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/Health-Backups)


# PRE_ADD_HEALTH
Called before Custom Health API adds health to a player.

Return true to force CHAPI to add the health. Returning true will prevent later callback executions.

Return (HealthDefinition Key, Amount) to override the HealthDefinition Key and amount. This will have no effect on later callback executions.

Name | Function Args | Optional Args | Return Type
----|------|:----:|----
PRE_ADD_HEALTH | ([EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html), [HealthDefinition](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/Health-Definitions) Key [string], Amount [int]) | [PlayerType](https://moddingofisaac.com/docs/rep/PlayerType.html) | boolean / <br>(string, int)


# PRE_ADD_HEALTH
Called after Custom Health API adds health to a player.

Returning any value will have no effect on later callback executions.

Name | Function Args | Optional Args | Return Type
----|------|:----:|----
POST_ADD_HEALTH | ([PlayerType](https://moddingofisaac.com/docs/rep/PlayerType.html), [EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html), [HealthDefinition](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/Health-Definitions) Key [string], Amount [int]) | - |void


# PRE_RENDER_HP_BAR
Called before Custom Health API renders a player's Heart HUD.

The playerSlot indicates which player index (1-4) is to be rendered. The renderOffset is a Vector that will offset the Healthbar's position. Flip indicates whether the Healthbar will be flipped.

Return a table `{ PlayerSlot = [int], Offset = [Vector], Flip = [boolean], Prevent = [boolean] }` to override the specified values. This will have no effect on later callback executions unless Prevent is set to true. 

Return true to prevent later callback executions.

Name | Function Args | Optional Args | Return Type
----|------|:----:|----
PRE_RENDER_HP_BAR | ([EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html), playerSlot [int], renderOffset [Vector], flip [boolean]) | [PlayerType](https://moddingofisaac.com/docs/rep/PlayerType.html) | boolean / table


# POST_RENDER_HP_BAR
Called after Custom Health API renders a player's Heart HUD.

The playerSlot indicates which player index (1-4) is to be rendered. The renderOffset is a Vector that will offset the Healthbar's position. Flip indicates whether the Healthbar will be flipped. Scale indicates the scale of the Healthbar. Color indicates the Color of the Healthbar.

Returning any value will have no effect on later callback executions.

Name | Function Args | Optional Args | Return Type
----|------|:----:|----
POST_RENDER_HP_BAR | ([PlayerType](https://moddingofisaac.com/docs/rep/PlayerType.html), [EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html),  playerSlot [int], renderOffset [Vector], totalHealthRendered [int], flip [boolean], scale [Vector], [EntityPlayer](https://moddingofisaac.com/docs/rep/Color.html)) | - | void


# PRE_RENDER_HOLY_MANTLE
Called before Custom Health API renders a player's Holy Mantle icons.

The healthIndex indicates which heart index (1-12) the Holy Mantle will be rendered after. The extraOffset is a Vector that will offset the Mantle's position. Flip indicates whether the Mantle will be flipped. Scale indicates the scale of the Mantle. Color indicates the Color of the Mantle.

Return a table `{ Index = [int], Offset = [Vector], AnimationFilename = [string], AnimationName = [string], Flip = [boolean], Scale = [boolean], Color = [Color], Prevent = [boolean] }` to override the specified values. This will have no effect on later callback executions unless Prevent is set to true.

Name | Function Args | Optional Args | Return Type
----|------|:----:|----
PRE_RENDER_HOLY_MANTLE | ([EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html), healthIndex [int], extraOffset [Vector], flip [boolean], scale [Vector], [Color](https://moddingofisaac.com/docs/rep/Color.html)) | [PlayerType](https://moddingofisaac.com/docs/rep/PlayerType.html) | table


# POST_RENDER_HP_BAR
Called after Custom Health API renders a player's Holy Mantle icons.

The playerSlot indicates which player index (1-4) is to be rendered. The healthIndex indicates which heart index (1-12) the Holy Mantle will be rendered after. 

Returning any value will have no effect on later callback executions.

Name | Function Args | Optional Args | Return Type
----|------|:----:|----
POST_RENDER_HOLY_MANTLE | ([PlayerType](https://moddingofisaac.com/docs/rep/PlayerType.html), [EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html),  playerSlot [int], healthIndex [int]) | - | void