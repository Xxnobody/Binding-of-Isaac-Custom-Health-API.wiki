Custom Health API has the ability to save and load player health in the form of json backups. All functions can be accessed with `CustomHealthAPI.Library`.

Backup data consists of a table storing [PlayerData](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/Player-Data), and uses the follwoing structure:

`{Mainplayers: {"PlayerID": PlayerData, "AnotherPlayerID": PlayerData}, Subplayers: {}}`

Main players contains most PlayerTypes, with Subplayers containing any Soul PlayerTypes.

# GetHealthBackup
`String CustomHealthAPI.Library.GetHealthBackup ( EntityPlayer player )`

This returns a JSON string health backup of every player/subplayer. If a player is provided it instead only returns a health backup of that player instead.

# LoadHealthFromBackup
`void CustomHealthAPI.Library.LoadHealthFromBackup ( String backup, EntityPlayer player )`

This takes a JSON string health backup and loads the data in it, overwriting every player that can be found.  If a player is provided it instead only loads the health backup of that player if they can be found.