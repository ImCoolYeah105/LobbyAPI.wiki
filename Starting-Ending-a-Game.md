## Extending Start/Stop Events
LobbyAPI will run the function tags `#function lobby:game_start` and `#function lobby:game_end` whenever that event occurs respectfully. On start, set up the game and teleport all players not on the lobby team to the starting positions. When the game ends, clean up any score, tags, or other data that should not carry over to the next game.

On start, all players not already on a team are assigned a team, and the player's gamemode is switched to the mode specified in the config. All team management options are disabled, but players in the lobby can access spectator mode.

On end, all players are teleported back the the lobby and put in adventure mode. Their gamemode is switched to adventure. Team management options become available, and spectator mode is disabled.

## Automatic Start/End Events
If there are enough players on the server, the intermission timer will begin counting down. The game will automatically start when the timer reaches 0.

When all players have left the game and are back in the lobby, the game will automatically end. Note that in a lot of games, at least 1 player is left standing, so this event is unlikely to occur automatically. Consider using a manual trigger.

## Manually Triggering Start/End Events
These can be triggered with the function calls `/function lobby:game/start` and `/function lobby:game/end`. If intermission is enabled, it is recommended to not manually start the game. On the flip side, manually ending the game is required for most minigames.