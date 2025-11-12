# Installation
1. Install and launch Skyrim VR once without mods before proceeding
2. Install Vortex and connect your Nexus Mods account when asked
3. Download the [mod collection](https://www.nexusmods.com/games/skyrimspecialedition/collections/wq6cuu)
    - Users without a Premium Nexus account will be asked to download each mod individually in Vortex

## Optional files
- The Unofficial Skyrim Special Edition Patch (USSEP) is a commonly used mod that fixes many issues in the base game and is a common dependency for other popular mods. However, the latest USSEP version to be compatible with Skyrim VR is several revisions out of date. A patch exists to make it possible to use USSEP with Skyrim VR and is included in the collection.
  - Using an unsupported version of USSEP may cause incompatibilities with mods dependent on other USSEP versions.

## Additional mods

On the collection page, another mod with additional control bindings is mentioned for users with specific VR headsets. They are not needed otherwise. 
- [VRIK bindings for Rift, Index, WMR headsets](https://www.nexusmods.com/skyrimspecialedition/mods/23416?tab=files&file_id=118293&nmm=1)

### Compatibility
- Mods dependent on official Creation content (formerly "Creation Club" or "CC"), including the Anniversary Edition (AE) upgrade or the free update included in Skyrim Special Edition (SE) upon the Anniversary release, will likely have issues in VR as those files were not added to an official VR release. While there is a process for using files from a non-VR installation, it is not strictly supported by many mods and is outside the scope of this guide.
  - There is some confusion in the community regarding the AE/SE terminology. It is recommended to note the game version instead when setting up new mods unless a mod's instructions state otherwise.
    - 1.4.15: Skyrim VR latest version
    - 1.5.x: Skyrim SE versions before Anniversary Update
    - 1.6.x: Skyrim SE versions after Anniversary Update, including the four free Creation plugins
- Texture and sound replacers for Skyrim Special Edition are usually compatible with Skyrim VR. 
- Quest mods are generally compatible, though quests which expect the player to interact with crafting interfaces (enchanting tables, alchemy labs, smithing) may have issues due to how Skyrim VR handles these interfaces. 
  - Mods will often have VR patches to address this, either in their Files section or uploaded by another mod author as a separate mod. 
- Mods that affect combat and perks may have features that are not applicable to VR, such as attack speed changes, which depends on animations that do not play while using VR controllers. These mods may still work but will lack said features. 

# Configuration
- Vortex: LOOT, overwrites

## Launching from SteamVR

With the collection properly installed, the game can be played right away using SKSEVR. However, doing so via Desktop shortcuts or Vortex can be cumbersome. Adding sksevr_loader.exe to the SteamVR Library will make this simpler and more convenient. 

1. In Vortex, click *Open* and select *Game Folder*. 
2. In the File Explorer that appears, copy the folder path. 
3. In Steam find the *Games* drop down at the top left of the screen. Select *Add a Non-Steam Game to My Library* from the drop down, then *Browse* in the window that appears. 
4. Paste the copied path into the File explorer. 
5. Select "sksevr_loader.exe" and press *OK*. 
6. *Add selected programs*. 
7. In the Library page, right click on the *sksevr_loader* and navigate to *Properties*. Enable *Include in VR Library*. 

# Common issues
- Vortex used for other Skyrim SE/VR collections
- No SKSEVR button in Vortex
  - Dashboard, tools, add tool. Navigate to game folder and find "sksevr_loader.exe". 
- CTD on opening or game says plugins missing (SKSEVR failed to load)
  - To avoid this, ensure Steam is running before launching the game from Vortex or launch from the SteamVR Library.
  - If Steam isn't running yet, launching the SKSE loader from Vortex will instead open Steam first and run the game without SKSE. In Skyrim VR, the game may or may not crash on startup.