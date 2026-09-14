Custom Health API comes with many helper functions, some for internal use and some for everyone. All functions can be accessed with `CustomHealthAPI.Helper`.

# PlayerIsHealthless
`Boolean CustomHealthAPI.Helper.PlayerIsHealthless( EntityPlayer player, Boolean ignoreTaintedSoul)`

Returns true if the provided player doesn't have health normally (i.e. Lost). If ignoreTaintedSoul is provided as true, then Tainted Soul PlayerTypes will return false.
