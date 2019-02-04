## Default Structure
By default, the lobby structure is enabled. This will appear in the sky above the world spawn point. There is an option for making the lobby appear at bedrock level. Make sure to add a config *before* adding this datapack if you do not want the lobby structure to spawn (if, for example, it would overwrite some of your map).

## Adding a Custom Structure
If the default structure is disabled, you will need to add a custom one. First build the structure. Then, add a function to the function tag `#lobby:post_init` where you summon an entity with the tag `lobby_spawn`. This entity is killed every reload, so respawning it from the post init tag is mandatory.