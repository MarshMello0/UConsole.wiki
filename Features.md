# UConsole Features

## Custom Commands
During Runtime you can add your own custom commands with actions when a user types them in with 
`uConsole.AddCommand(string command, string description, Action action)`
Example, if you wanted to have a command to give you a weapon you could do
`uConsole.AddCommand("giveweapon", "Spawns a weapon in front of the player for them to pick up", SpawnWeapon)`
![Example of a custom command added called ping](https://github.com/MarshMello0/UConsole/blob/master/Images/Add%20Custom%20commands.PNG?raw=true)
## Hide Console
While in-game you can use "`" to hide and show the console, this can be easily changed on the script under Console Key
![The UConsole script showing where to change the default key](https://github.com/MarshMello0/UConsole/blob/master/Images/UConsole%20Script.PNG?raw=true)
![Example of what the HUD looks like with the console hidden](https://github.com/MarshMello0/UConsole/blob/master/Images/Hide%20Console.PNG?raw=true)
## In-Game HUD
There is an in-game HUD in the top right of the screen which can be enabled and disabled with the command `uconsole.hud false` in UConsole or changing the public variable enableHUD to false and then calling ToggleHud()
![Example what the hud looks like in game](https://github.com/MarshMello0/UConsole/blob/master/Images/In%20Game%20Hud.PNG?raw=true)