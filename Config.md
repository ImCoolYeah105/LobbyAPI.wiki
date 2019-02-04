## Creating a Config File
The config controls practically the entire datapack. To edit the config, create a new function file and add it the the function tag `#lobby:config`. Then, copy/paste the contents of the [default config](https://github.com/ImCoolYeah105/LobbyAPI/blob/master/data/lobby/functions/config/default.mcfunction) into your function.

## Editing the Config
The config has comments indicating what each option does. They can be changed by simply altering the scoreboard value. Make sure the values are in the specified ranges. If anything is invalid, the datapack will report it in chat and reset the value to default.

## Editing Values in Real Time
While editing values in real time should be avoided, sometimes it is necessary (for example, if you want to change the number of players per team). The config indicates which values can be edited in real-time. The values can be changed by simply setting the scoreboard value. Note there is no error correction for editing values this way, so be *very* careful! 