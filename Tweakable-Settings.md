## Commandline Arguments
  - `-xo_disable_map_conf` :: disable loading of map specific `.conf` files (remix variables)  

## Console Commands
  - Map Settings:
    - `xo_debug_toggle_node_vis` :: Toggle debug visualization of bsp leafs using the remix API  
    - `xo_debug_toggle_rayportal_info` :: Toggle debug info for portal pairs spawned via mapsettings  
    - `xo_debug_toggle_sound_print` :: Toggle debug info about played sounds (lights :: mapsettings)  
    - `xo_debug_toggle_model_info` :: Toggle model debug visualization (hidemodel :: mapsettings)  
    - `xo_mapsettings_update` :: Reload the map_settings.toml file + map.conf    
    - `xo_gamesettings_update` :: Reload the game_settings.toml file 
   
  - Remix Variables:
    - `xo_vars_parse_options` :: Re-parse the rtx.conf and resets everything (incl. runtime settings)  
    - `xo_vars_reset_all_options` :: Reset all options (modified by .conf files) to the rtx.conf level  
    - `xo_vars_clear_transitions` :: Clear all ongoing transitions  

  - Culling:
    - `xo_cull_toggle_frustum` :: Toggle __No Frustum Culling__ & __Frustum Culling + Force Current Area__ (default Mode of MapSetting -> CULL -> Mode 0 or 2)

----
<br>
<br>

## GameSettings
- The `game_settings.toml` file in `portal2-rtx` can be used to tweak certain features of the compatibility mod.
- The file will be automatically created (default settings) when launching the compatibility mod.
- Valid modifications of settings are considered and will be written back to the file when it gets re-generated
- Addition or the deletion of settings via future updates should not interfere with _your_ settings as long as the configured setting is still available 
- Use in-game console command `xo_gamesettings_update` to reload the file

<p></p>

- Currently available settings:
> - Enable culling of exit portal areas when the entry portal is not visible from the players POV (++ performance) (`on`)
> - Check each node for potential emissive light strips (rectangular with limited depth) & force-draw node on match. (`on`)
> - Spawn billboard sprites (fake volumetrics) on light props (`off`)
> - Spawns an additional surface on emancipation grills that can be turned into an invisible, but emissive surface using the toolkit (`on`)

----
<br>
<br>

## Making changes to the rtx.conf
- If you intent to tweak remix runtime settings (eg. mark textures) and want to save them afterwards, __make sure__ to use cmd:
  `xo_vars_parse_options` to restore all runtime settings (so they match the rtx.conf settings on disk).
- Why is this important? The map settings logic will tweak remix variables. If you save the runtime settings without resetting them first, you'll overwrite the rtx.conf settings with the per map settings.
- You might want to start the game with the `-xo_disable_map_conf` commandline argument if you intend to, eg. tag a whole bunch of textures in a single session. This will disable map setting config loading.

