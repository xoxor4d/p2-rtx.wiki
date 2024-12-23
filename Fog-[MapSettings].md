> [!NOTE]
> I'll try to keep this wiki updated. This wiki does not cover each and every subsetting.  
> Please always refer to the comments in the `map_settings.toml` file. It will always reflect the latest functionality.

----

- To change or configure fog for a specific map, open the `map_settings.toml` file in `root/portal2-rtx` and add or edit an existing entry under `[FOG]`

```toml
[FOG]
    sp_a1_intro1 = { distance = 150000, color = [180, 160, 120] }
    sp_a1_intro2 = { distance = 20000, color = [250, 250, 250] }
```

> - `distance:  larger distance == less fog`  
> - `color:     R G B (0-255) transmission`

<br>

TODO: add link to configvar wiki  
You can further tweak how the fog looks by modifying remix runtime settings. This can also be done per map by utilizing the `[CONFIGVARS]` section.