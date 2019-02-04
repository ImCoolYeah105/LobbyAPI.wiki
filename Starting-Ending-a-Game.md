## Extending Start/Stop Events
LobbyAPI will run the function tags `#function lobby:game_start` and `#function lobby:game_end` whenever that event occurs respectfully. On start, set up the game and teleport all players not on the lobby team to the starting positions. When the game ends, clean up any score, tags, or other data that should not carry over to the next game.

## Automatically
If there are enough players on the server, the intermission timer will begin counting down.