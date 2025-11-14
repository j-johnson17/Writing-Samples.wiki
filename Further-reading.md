- Links to patchers
- Wrye Bash for more complicated load orders? 
___
## Compatibility
- Mods dependent on official **Creation content** (formerly "Creation Club" or "CC"), including the Anniversary Edition (AE) upgrade or the free update included in Skyrim Special Edition (SE) upon the Anniversary release, will likely have issues in VR as those files were not added to an official VR release. While there is a process for using files from a non-VR installation, it is not strictly supported by many mods and is outside the scope of this guide.
  - There is some confusion in the community regarding the AE/SE terminology. It is recommended to note the game version instead when setting up new mods unless a mod's instructions state otherwise.
    - 1.4.15: Skyrim VR latest version
    - 1.5.x: Skyrim SE versions before Anniversary Update, often referred to as "SE" in mod installers
    - 1.6.x: Skyrim SE versions after Anniversary Update, including the four free Creation plugins, often referred to as "AE" in installers
- Texture and sound replacers for Skyrim Special Edition are usually compatible with Skyrim VR.
- Quest mods are generally compatible, though quests which expect the player to interact with crafting interfaces (enchanting tables, alchemy labs, smithing) may have issues due to how Skyrim VR handles these interfaces.
- Mods will often have VR patches to address this, either in their Files section or uploaded by another mod author as a separate mod.
- Mods that affect combat and perks may have features that are not applicable to VR, such as attack speed changes, which depends on animations that do not play while using VR controllers. These mods may still work but will lack said features.

### LOOT
The [load order optimization tool (LOOT)](https://loot.github.io/) is an invaluable program for mod users. While Vortex and other mod managers feature implementations of this tool, a separate LOOT install on your PC will have additional load order management features that may be of use. It may provide clearer indication of conflicts or link to mods' compatibility notes.

## Common issues
- Vortex used for other Skyrim SE/VR collections
- No SKSEVR button in Vortex
  - Dashboard, tools, add tool. Navigate to game folder and find "sksevr_loader.exe".
- CTD on opening or game says plugins missing (SKSEVR failed to load)
  - To avoid this, ensure Steam is running before launching the game from Vortex or launch from the SteamVR Library.
  - If Steam isn't running yet, launching the SKSE loader from Vortex will instead open Steam first and run the game without SKSE. In Skyrim VR, the game may or may not crash on startup.

