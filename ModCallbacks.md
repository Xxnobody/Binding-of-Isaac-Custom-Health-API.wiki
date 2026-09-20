Custom Health API provides plenty of [ModCallbacks](https://moddingofisaac.com/docs/rep/enums/ModCallbacks.html) for modders to utilize. ModCallbacks for CHAPI can be added/removed the same way standard ModCallbacks are using [Mod Reference](https://moddingofisaac.com/docs/rep/ModReference.html). When using a CHAPI ModCallback, utilize the [Enum](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/Enums#callbacks) with `CustomHealthAPI.Enums.Callbacks`.

Name | Function Args | Optional Args | Return Type
----|------|:----:|----
ON_SAVE | ([HealthBackup](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/Health-Backups), isPreGameExit [boolean]) | - | void
ON_LOAD | - | - | [HealthBackup](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/Health-Backups)
PRE_ADD_HEALTH | ([EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html), [HealthDefinition](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/Health-Definitions) Key [string], Amount [int]) | [PlayerType](https://moddingofisaac.com/docs/rep/PlayerType.html) | (boolean or &emsp;&emsp; (string, int))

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
Called whenever Custom Health API is about to add health to a player.

Return true to force CHAPI to add the health. Returning true will prevent later callback executions.

Returning (HealthDefinition Key, Amount) will change the HealthDefinition and amount. Only the latest callback execution sets these values.

Name | Function Args | Optional Args | Return Type
----|------|:----:|----
PRE_ADD_HEALTH | ([EntityPlayer](https://moddingofisaac.com/docs/rep/EntityPlayer.html), [HealthDefinition](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/Health-Definitions) Key [string], Amount [int]) | [PlayerType](https://moddingofisaac.com/docs/rep/PlayerType.html) | (boolean || (string, int))