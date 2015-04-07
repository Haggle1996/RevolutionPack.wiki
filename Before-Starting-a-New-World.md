##Alternate Terrain Generator (ATG) or Biomes O' Plenty (BoP)
When starting a new world, you have a couple of world type options -- either Biomes O' Plenty or ATG-Alternate Terrain Generator. I highly recommend changing your world type to ATG -- it generates more realistic rolling hills and surface forms, using the BoP biomes. However, on minimal-memory machines, ATG may cause problems some hiccups during world generation (there are some workarounds, however). Combined with the Big Trees and Streams mods, an ATG world will be unique and intriguing compared to most Minecraft worlds.

I also recommend enabling cheats -- just in case -- but if you're the kind that's susceptible to temptation, you can leave it off. We have another alternative in-game.

##Single Player Performance Hints
If you're playing in single-player mode, I highly recommend you use Admin Commands Toolbox to move the default spawn and pre-generate the chunks around your starting base (server operators can perform this operation too). All you need to do is execute a few commands. (Note: if you did not enable cheats, you'll need to perform a workaround for these to work: press ESC to open up the in-game menu. Click 'Open to LAN'. Set 'Allow Cheats' to On. Then click 'Start LAN World'.)

To move the spawn point:
    /setspawn x y z
Where x, y, and z are the corresponding map coordinates. This will set your default world spawn coordinates (for all players) to those coordinates.

(Optional) To purge extra chunks:
    /purgechunks
This will purge all unloaded chunks. E.g., those not loaded by a player or chunk loader.

To pre-generate chunks:
    /pregenspawn n
Where n is the chunk radius around spawn to pre-generate. I recommend 25. After completing /pregenspawn, you should save and quit your world, then reload it. World generation tends to make your game glitchy -- reloading cleans up the memory and any stray entities that should be unloaded.
