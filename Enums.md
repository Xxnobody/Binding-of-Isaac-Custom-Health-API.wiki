All enums Custom Health API provides/uses for its various methods and callbacks. Enums can be access using `CustomHealthAPI.Enums`.

# Callbacks
* ON_SAVE
* ON_LOAD
* PRE_ADD_HEALTH
* POST_RENDER_HP_BAR
* PRE_RENDER_HOLY_MANTLE
* POST_HEALTH_DAMAGED
* PRE_PLAYER_DAMAGE
* POST_PLAYER_DAMAGE
* POST_PLAYER_GENESIS
* POST_GENESIS
* PRE_ETERNAL_HEAL
* PRE_SPIRIT_SHACKLES_HEAL
* PRE_RENDER_UNKNOWN_CURSE
* CAN_PICK_HEALTH
* POST_RESYNC_PLAYER
* POST_PLAYER_INITIALIZE
* POST_PLAYER_REVIVED
* GET_MAX_HP_CONVERSION
* PRE_HEALTH_DAMAGED
* PRE_BLOOD_OATH_DAMAGE
* PRE_GLASS_CANNON_HEAL
* PRE_NOKILL_HEAL
* POST_CHANGE_PLAYER_TYPE
* PRE_SUMPTORIUM_CLOT_SELECT
* PRE_SUMPTORIUM_CLOT_INIT
* POST_SUMPTORIUM_CLOT_INIT
* PRE_SUMPTORIUM_CLOT_ABSORB
* POST_SUMPTORIUM_CLOT_ABSORB
* POST_ADD_HEALTH
* POST_RENDER_HOLY_MANTLE
* POST_RENDER_UNKNOWN_CURSE
* POST_UPDATE_HEALTH_STATE
* PRE_HEARTBREAK_HEAL
* GET_MAX_HP_CAP
* PRE_RENDER_LIVES
* POST_RENDER_LIVES
* PRE_RENDER_HEARTS
* POST_RENDER_HEARTS
* PRE_RENDER_HP_BAR
* POST_OVERLAY_BROKEN
* POST_RESET_HOLY_MANTLES
* PRE_HEALTH_RENDER
* POST_HEALTH_RENDER
* PRE_AFTER_HEALTH_ICON_RENDER
* POST_AFTER_HEALTH_ICON_RENDER
* PRE_BELOW_HEALTH_ICON_RENDER
* POST_BELOW_HEALTH_ICON_RENDER
* PRE_CHECK_SWAP_TWIN_RENDERING
* POST_LOAD_HEALTH_FROM_BACKUP
* PRE_YUM_HEART_HEAL
* POST_YUM_HEART_HEAL
* GET_ALABASTER_BOX_OWNER
* PRE_SYNC_GULLET_HEARTS
* POST_SYNC_GULLET_HEARTS
* GET_GULLET_HEART_KEY
* SHOULD_RENDER_BELOW_HEALTH_ICON


# CallbackPriorities
* FIRST = -9223372036854775808
* EARLY = -920
* LATE = 920
* LAST = inf

# HealthKinds
* NONE = -1
* HEART = 0
* COIN = 1


# HealthTypes
* Red = 0
* SOUL = 1
* CONTAINER = 2
* OVERLAY = 3
* AFTER_HEALTH_ICON = 4
* BELOW_HEALTH_ICON = 5


# MantleType
* UNKNOWN = -2
* NONE = -1
* HOLY = 0
* WOODEN_CROSS = 1
* BLANKET = 2
* HOLY_CARD = 3


# OverlayFlags
* REVERSE_ORDER = 1 << 0  -- Overlay from Left-to-Right instead of the default Right-to-Left
* FILLED_CONTAINER = 1 << 1  -- Regular heart containers filled with any red health
* EMPTY_CONTAINER = 1 << 2  -- Regular empty heart containers
* FILLED_BONE = 1 << 3  -- Heart containers with innate HP (ie, bone hearts) that are currently filled with any red health
* EMPTY_BONE = 1 << 4  -- Empty heart containers with innate HP (ie, bone hearts)
* SOUL = 1 << 5  -- Soul health
* BROKEN = 1 << 6  -- Broken hearts (containers that cannot hold any health)
* RED = OverlayFlags.FILLED_CONTAINER | OverlayFlags.FILLED_BONE
* ANY_HP = OverlayFlags.RED | OverlayFlags.SOUL | OverlayFlags.EMPTY_BONE
* CONTAINER = OverlayFlags.FILLED_CONTAINER | OverlayFlags.EMPTY_CONTAINER
* BONE = OverlayFlags.FILLED_BONE | OverlayFlags.EMPTY_BONE
* ANY_CONTAINER = OverlayFlags.CONTAINER | OverlayFlags.BONE
* NONBROKEN = OverlayFlags.ANY_HP | OverlayFlags.ANY_CONTAINER
* ALL = OverlayFlags.NONBROKEN | OverlayFlags.BROKEN


# OverlayFlagSets
* GOLDEN = { CustomHealthAPI.Enums.OverlayFlags.ANY_HP }
* ETERNAL = {CustomHealthAPI.Enums.OverlayFlags.RED | CustomHealthAPI.Enums.OverlayFlags.EMPTY_CONTAINER, CustomHealthAPI.Enums.OverlayFlags.ALL | CustomHealthAPI.Enums.OverlayFlags.REVERSE_ORDER}


# OverlayMode
* NORMAL = 0  -- Standard overlay behaviour - overlays fill overtop hearts end to end and can move if the size of the health bar changes.
* STICKY_STRICT = 1  -- Once overlayed on a heart, stay overlayed on THAT specific heart only, until it is removed or becomes ineligible for overlaying.
* STICKY_LITE = 2  -- Like sticky, but if the overlayed heart is removed, tries to move to another nearby heart if possible.


# PlayerSlot
* STRAWMAN = -1
* PLAYER_ONE = 0
* PLAYER_TWO = 1
* PLAYER_THREE = 2
* PLAYER_FOUR = 3
* ESAU = 4
* PLAYER_ONE_ESAU = 4
* PLAYER_TWO_ESAU = 5
* PLAYER_THREE_ESAU = 6
* PLAYER_FOUR_ESAU = 7