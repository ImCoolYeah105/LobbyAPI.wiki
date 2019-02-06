Welcome to the LobbyAPI wiki!

LobbyAPI is a system for quickly deploying a custom map/minigame lobby. First, read the important information bellow. Then get started by setting up your a [config file](https://github.com/ImCoolYeah105/LobbyAPI/wiki/Config). After that you can check out the other features in the side bar.

Important Information:
* Most API calls are done through function tags. Make sure you are familiar with how these work and how to implement them.
* By default, LobbyAPI spawns a lobby structure in the sky at the world spawn point. If you do not want this to spawn, edit the config *before* adding the datapack.
* When targeting players in your map/game, only target players **not** in the team `lobby`. These players are not currently in the game.
* If you want to edit your game without the lobby affecting you (ie. teleporting you to the lobby), give yourself the tag `lobby_editor`.