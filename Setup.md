# Installation
1. Install and launch Skyrim VR once without mods before proceeding
2. Install Vortex and connect your Nexus Mods account when asked
3. Download the [mod collection](https://www.nexusmods.com/games/skyrimspecialedition/collections/wq6cuu)
    - Users without a Premium Nexus account will be asked to download each mod individually in Vortex

If you will not be installing the Optional files in the collection, see the [instructions on launching via SteamVR](###launching-from-steamvr) next. 

## Optional files
- The Unofficial Skyrim Special Edition Patch (USSEP) is a commonly used mod that fixes many issues in the base game and is a common dependency for other popular mods. However, the latest USSEP version to be compatible with Skyrim VR is several revisions out of date. A patch exists to make it possible to use USSEP with Skyrim VR and is included in the collection.
  - Using an unsupported version of USSEP may cause incompatibilities with mods dependent on other USSEP versions.

## Additional mods

On the collection page, another mod with additional control bindings is mentioned for users with specific VR headsets. They are not needed otherwise. 
- [VRIK bindings for Rift, Index, WMR headsets](https://www.nexusmods.com/skyrimspecialedition/mods/23416?tab=files&file_id=118293&nmm=1)

## Configuration

### Load order notes
If you wish to install mods before playing, be sure to Sort your load order in the Plugins tab of Vortex. 

### Conflicts
If you install many mods, especially those which require patches, you will need to Manage file conflicts in Vortex. Mod files that load later in the order will have their changes applied last and not be overwritten by the conflicting mod. This is also referred to as a mod "winning" a conflict. 
- Patches must load after their dependencies to function
- Check the mod pages of any conflicting mods for notes on resolving their load order conflicts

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