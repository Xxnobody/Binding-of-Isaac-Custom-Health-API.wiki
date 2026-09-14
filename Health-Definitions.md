A HealthDefinition table is the main information Custom Health API stores for each heart type upon registration of it. Each HealthDefinition can have many different data points, all of which are described below.

# Key
**`String`**

The main key used to register this HealthDefinition. This is also needed to get the HealthDefinition from CustomHealthAPI later. 

Custom Health API registers all Vanilla HealthDefinition's with the following keys: 
**`RED_HEART, EMPTY_HEART, COIN_HEART, EMPTY_COIN_HEART, ROTTEN_HEART, SOUL_HEART, BLACK_HEART, BONE_HEART, BROKEN_HEART, BROKEN_COIN_HEART, ETERNAL_HEART, GOLDEN_HEART`**.


# Type
**`HealthType (int)`**

The [HealthType](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/Enums#healthtypes) of the HealthDefinition. 


# Kind
**`HealthKind (int)`**

The [HealthKind](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/Enums#healthkinds) of the HealthDefinition.


# MaxHP
**`Number (int)`**

The total amount of damage this HealthDefinition can take. A Red/Soul Heart has a MaxHP of 2, while a Bone/Rotten Heart has a MaxHP of 1. Values registered will always be rounded up to the nearest integer.


# AnimationFilename
**`String / anm2`**

The filepath of the anm2 file for this HealthDefinition. When registering or getting a Red Health Type (e.g. "RED_HEART" and not the Container "EMPTY_HEART"), you must use AnimationFilenames instead.


# AnimationName
**`String | table (array)`**

The name(s) of the animation for this HealthDefinition. For health with more than one value (e.g. "BlackHeartHalf" & "BlackHeartFull"), use an array table starting with the lowest value (e.g. "BlackHeartHalf") and ending with the highest (e.g. "BlackHeartFull"). When registering or getting a Red Health Type (e.g. "RED_HEART" and not the Container "EMPTY_HEART"), you must use AnimationNames instead.


# AnimationFilenames
**`table`**

The filepaths of the anm2s for a Red HealthDefinition. This is utilized instead of the singular AnimationFilename when referring to a Red HealthType. The table consists of a set of HealthDefinition Keys and anm2s that refer to the Container HealthType(s) this red HealthDefinition can fill.

As an example, Rotten Hearts are registered with this table: AnimationFilenames = {EMPTY_HEART = "gfx/ui/CustomHealthAPI/hearts.anm2", BONE_HEART = "gfx/ui/CustomHealthAPI/hearts.anm2"}


# AnimationNames
**`table`**

The names of the animations for a Red HealthDefinition. This is utilized instead of the singular AnimationFilename when referring to a Red HealthType. The table consists of a set of HealthDefinition Keys and Animation Names that refer to the Container HealthType(s) this red HealthDefinition can fill.

As an example, Rotten Hearts are registered with this table: AnimationFilenames = {EMPTY_HEART = {"RottenHeartFull"}, BONE_HEART = {"RottenBoneHeartFull"}}


# SortOrder
**`Number (int)`**

The value used for this HealthDefinition when determining the order of hearts on a players health bar. Higher numbers are ordered farther down the health bar, and two HealthDefinitions with the same SortOrder mix with each other (i.e. Soul/Black Hearts). Custom Health API registers all Vanilla HealthDefinition's with the following SortOrders: 

RED_HEART / EMPTY_HEART / COIN_HEART / EMPTY_COIN_HEART / ETERNAL_HEART / GOLDEN_HEART = 0

ROTTEN_HEART / SOUL_HEART / BLACK_HEART / BONE_HEART = 100

BROKEN_HEART / BROKEN_COIN_HEART = 999999


# AddPriority
**`Number (int)`**

The value used for this HealthDefinition when determining which hearts will override others on a players health bar. Higher numbers overwrite lower ones, Overlay always overlay or overwrite other overlays, Containers will always overwrite Soul or overwrite other containers, and Soul will always overwrite other soul health types. Custom Health API registers all Vanilla HealthDefinition's with the following AddPriorities: 

RED_HEART / COIN_HEART / BONE_HEART / ETERNAL_HEART / GOLDEN_HEART = 0

ROTTEN_HEART / SOUL_HEART = 100

BLACK_HEART = 150

BROKEN_HEART / BROKEN_COIN_HEART = 999999


# HealFlashRO
**`Number (float)`**

The Red Color offset applied by this HealthDefinition to the rendering heart when it is healed. This number starts at 0.0 with 1.0 equaling the full color at 255.


# HealFlashGO
**`Number (float)`**

The Green Color offset applied by this HealthDefinition to the rendering heart when it is healed. This number starts at 0.0 with 1.0 equaling the full color at 255.


# HealFlashBO
**`Number (float)`**

The Blue Color offset applied by this HealthDefinition to the rendering heart when it is healed. This number starts at 0.0 with 1.0 equaling the full color at 255.


# ProtectsDealChance
**`Boolean`**

Whether or not the HealthDefinition protects Angel/Devil chance when taking damage.


##PrioritizeHealing
**`Boolean`**

Whether or not this HealthDefinition will be healed first before adding new health.


# DamageGate
**`Boolean`**

Whether this HealthDefinition will prevent damage when it is empty (e.g. Bone Hearts)


# IgnoreBleeding
**`Boolean`**

Whether or not this HealthDefinition ignores the bleeding condition. Only applies to Overlay types.

# CollectSound
**`SoundEffect (int)`**

The [SoundEffect](https://moddingofisaac.com/docs/rep/enums/SoundEffect.html) associated with this HealthDefinition that is played when collecting a heart.


# PickupEntities
**`table (array)`**

An array containing the various [EntityPickups](https://moddingofisaac.com/docs/rep/EntityPickup.html) associated with this HealthDefinition.


# SumptoriumSplatColor
**`Color`**

The [Color](https://moddingofisaac.com/docs/rep/Color.html) of the Sumptorium Splat when summoned using this HealthDefinition.


# SumptoriumTrailColor
**`Color`**

The [Color](https://moddingofisaac.com/docs/rep/Color.html) of the Sumptorium Trail when summoned using this HealthDefinition.


# SumptoriumCollectSoundSettings [Deprecated]
**`table`**

The sound settings of the Sumptorium when using this HealthDefinition.