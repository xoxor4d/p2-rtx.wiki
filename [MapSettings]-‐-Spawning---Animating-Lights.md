Creating lights using the remix toolset is not always trivial. 

1. Requires _stable_ hashes
2. Requires _stable_ & _unique_ meshes if you want to do per map lighting (if you want to create lights in a specific area that should not replicate to other maps). 
3. Animating lights is not _yet_ possible

<br>

## [LIGHTS] Section in Map Settings:
- to create lights via the compatibility mod, open the `map_settings.toml` file in `root/portal2-rtx`
- add your map as a new entry:
```toml
    sp_a1_intro2 = [
           # lights
        ]
```

<br>

- to define a single, static light that spawns when the map loads and persist until the next map loads:
```toml
    sp_a1_intro2 = [
            { points = [
                { position = [100.0, 200.0, 300.0], radiance = [50.0, 50.0, 50.0], scalar = 1.5, radius = 5.0 },
            ]}
        ]
```

<br>

- if you want to animate the lights properties:
```toml
    sp_a1_intro2 = [
            { points = [
                { position = [100.0, 200.0, 300.0], radiance = [50.0, 50.0, 50.0], scalar = 1.5, radius = 5.0 },

                # add a second point
                # no need to define a position if you dont want to move it
                # the very last point always needs a 'timepoint' to define the time it takes to reach this point (in sec.)
                { radiance = [50.0, 0.0, 0.0], scalar = 4.0, radius = 5.0, timepoint = 2 }, 

            ], loop = 1 } # add loop = 1
        ]
```
> - The light gets brighter and will become fully red after 2 seconds.
> - It will immediately switch back to it's initial state and re-start the loop (`loop = 1`)