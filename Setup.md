# Installation

<!-- ## Quick start -->

1. Launch Skyrim VR once without mods before proceeding
2. [Install Vortex and connect your Nexus Mods account when asked](https://youtu.be/xwi6Rywkxeg?t=22) (Official Nexus Mods video guide)
    - **Important**: Select *Skyrim VR* as the game to manage
3. Download the [mod collection](https://www.nexusmods.com/games/skyrimspecialedition/collections/wq6cuu)
    - Users with a Premium Nexus account will only be asked about optional files. Other users will be directed to each mod page to install each mod. 
      - Free users: When directed by Vortex, click Download for each link in the required mods. Skipping any of the required mods may cause issues. 
    - See the next section on [Optional files](#optional-files) to decide whether you wish to install any of these
4. Click *Deploy Mods* so the enabled mods will load with your game. 

If you will not be installing the Optional files in the collection, see the [instructions on launching via SteamVR](#launching-from-steamvr) next. 

## Configuration

### Load order

If you wish to install other mods, be sure to Deploy Mods and Sort your load order in the Plugins tab of Vortex after doing so. 
- By default, all mods will be deployed after a enabling or disabling one of them, and plugins will Auto-sort once enabled and deployed. 

### Conflicts

If you install many mods, especially those which require patches, you will need to _Manage Rules_ in Vortex to resolve file conflicts. Mod files that load later in the order will have their changes applied last and not be overwritten by the conflicting mod. This is also referred to as a mod "winning" a conflict. 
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

## Optional files

The Unofficial Skyrim Special Edition Patch (USSEP) is a commonly used mod that fixes many issues in the base game and is a common dependency for other popular mods. However, the latest USSEP version to be compatible with Skyrim VR is several revisions out of date. A patch exists to make it possible to use USSEP with Skyrim VR and is included in the collection.

> [!Note]
> Using an unsupported version of USSEP may cause incompatibilities with mods dependent on other USSEP versions.

The remaining optional files are VR-specific mods, immersion mods, and quality of life mods which are intended to enhance the experience of first time players. 
- As with the required files, VR conversions of other mods seen in the collection depend on files from the original. Install both the original and its VR equivalent if desired. 

## Additional mods

On the collection page, another mod, [VRIK bindings for Rift, Index, WMR headsets](https://www.nexusmods.com/skyrimspecialedition/mods/23416?tab=files&file_id=118293&nmm=1), is mentioned for users with those VR headsets. They are not needed otherwise. 

