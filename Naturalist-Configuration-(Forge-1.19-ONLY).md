### THIS ARTICLE ONLY APPLIES IF YOU ARE USING FORGE 1.19! IF YOU ARE USING FORGE 1.18 OR ANY FABRIC VERSION OF THE MOD, YOU DO NOT NEED TO DO THIS!

### 
In 1.19, Forge changed how mods can add mobs to biomes. Configuring mob spawns can no longer be done in a normal config file, it must be done by creating a datapack. As always, if you need help with this, feel free to join our Discord server and ask a question: [https://discord.gg/starfishstudios](https://discord.gg/starfishstudios)

# Datapacks

* To configure mob spawns, you will need to use a datapack. This may sound scary at first, but it is actually very simple.
* If you aren't familiar, datapacks are a powerful Vanilla tool that allows players to change many aspects of the game through simple text (.json) files. 
* Making simple datapack is very easy. In short, you just need to create a folder and fill it up with text files in the right location.
* Naturalist, like all mods, comes with its own datapack. To access this datapack, simply change the mod .jar file to a .zip file and open it. Navigate to the folder called `data`, from which you can create your own datapack.
* For most people, the only important folder inside the data folder is the one titled `naturalist`. It contains most of the things you would want to edit.
* **However, note that the only files you should keep in your final datapack are the ones that you chose to edit. Any files that you did not edit should be deleted from the folder!**

Next, I will explain the most popular data entries that you might want to use to make a datapack for the mod.

### Biome Modifiers
* In 1.19, Forge introduced the biome modifier system for adding and removing mobs to biomes. This system is highly customizable. These files are located in the `/forge/biome_modifier` folder. The name of each file explains what it does.
* To completely disable a mob spawn, first open the .json file for that feature and delete everything in there. Then you must paste this:
```
{
  "type": "forge:none"
}
```
* To increase/decrease the spawn rate of a certain mob, open the file for that mob and increase/decrease the number next to the `"weight"` entry.
* It's really that simple! If you would like to learn more, a full explanation of Biome Modifiers can be found on [this wiki page](https://forge.gemwire.uk/wiki/Biome_Modifiers).

### Tags
* The mod contains many tags that control a lot of its features. They are located inside the `/tags` folder. You can use these mainly to control mob behavior, like which items are used to breed animals, which animals lions will hunt, etc.

### Using the Datapack
* Now that you are done making your changes and are ready to play, it is time to add the datapack to your world.
* When you create a world, just click the Data Packs button and drag your data folder into there. If you want to do this in an already existing world, you can just click the edit button and add the datapack the same way.
* **Remember: the only files that should be in your data folder are the ones that you chose to edit. Any files that you did not edit should be deleted from the folder!**