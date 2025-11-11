# Preface

Viewed as VR title, Skyrim becomes one of the most complete VR experiences available several years after its release. It features a richer world, characters, and stories than many VR titles. 

However, the base game no longer receives official support from its developers and has several issues which must be addressed using community mods. Unfortunately, many Skyrim mod authors do not support the VR version of the game. While this limits the selection of VR-supported mods, there are several notable active mod developers dedicated to supporting VR. 

This guide is intended to help users unfamiliar with installation and setup of mods for Skyrim VR so that the game has the essentials for users to start playing or use as a basis for adding other mods. 

## Who is this guide for? 

This guide is **intended for PC users with a VR-ready setup and a legal copy of Skyrim VR on Steam**. Users should have the game installed and run SteamVR at least once to configure their playspace and system to the user's liking. 

# Requirements
- [Vortex](https://www.nexusmods.com/site/mods/1): mod manager used to download the mod collection
  - NexusMods account: to download mods and use Vortex
```
- link to collection here
```

# Setup
1. Launch the unmodified Skyrim VR once
2. Install Vortex and connect your NexusMods account when asked
3. Download the collection
   - Users without a Premium Nexus account will be asked to download each mod individually 

With the collection properly installed, the game can be played right away from the sksevr_loader.exe. However, doing so via Desktop shortcuts 
1. In Vortex, click *Open* and select *Game Folder*. 
2. In the File Explorer that appears, copy the folder path. 
3. In Steam find the *Games* drop down at the top left of the screen. Select *Add a Non-Steam Game to My Library* from the drop down, then *Browse* in the window that appears. 
4. Paste the copied path into the File explorer
5. Select sksevr_loader.exe and press OK
6. Add selected programs
7. In the Library page, right click on the *sksevr_loader* and navigate to *Properties*. Enable *Include in VR Library*. 

# Common issues

- Game says SKSE didn't load
  - To avoid this, ensure Steam is running before launching the game from Vortex or launch from the SteamVR Library. 
  - If Steam isn't running yet, launching the SKSE loader from Vortex will instead open Steam first and run the game without SKSE. In Skyrim VR, the game may or may not crash on startup. 

## Compatibility
- Mods dependent on the official Anniversary Edition (AE) update, Creation (formerly "Creation Club (CC)") content, or the free update included in Skyrim Special Edition (SE) upon the Anniversary release (Survival Mode, ResourcePack.esl, Saints & Seducers, Rare Curios, Fishing) will may have issues if those files are missing. While there is a process for using files from a non-VR installation, it is not strictly supported by many mods and is outside the scope of this guide. 
  - There is some confusion in the community regarding the AE/SE terminology. It is recommended to note the game version instead when setting up new mods unless a mod's instructions state otherwise. 
    - 1.4.15: Skyrim VR latest version 
    - 1.5.x: Skyrim SE versions before Anniversary Update
    - 1.6.x: Skyrim SE versions after Anniversary Update, including the four free Creation plugins
- Texture and sound replacers for Skyrim Special Edition should largely be compatible with Skyrim VR
- Quest mods are generally compatible
- Patches
  - `restore mention of USSEP's relevance to guide` The latest Unofficial Skyrim Special Edition Patch (USSEP) version to be compatible with Skyrim VR is several revisions out of date. A patch exists to make it possible to use USSEP with Skyrim VR. 
  - Using an unsupported version of USSEP may cause incompatibilities with patches for other USSEP versions included in some mods. 
- Mods that affect combat and perks may have features that are not applicable to VR, such as attack speed changes, which depends on animations that do not play while using VR controllers. 

## Troubleshooting

# Further reading