This is complicated, please follow the steps carefully.  Start from a clean install of KSP 1.12.3.

# 1. Install IVA Mods

* https://github.com/JonnyOThan/RasterPropMonitor/releases/download/v0.31.6/RasterPropMonitor-v0.31.6.zip
* https://ksp.sarbian.com/jenkins/job/ModuleManager/161/artifact/ModuleManager-4.2.1.zip
* https://github.com/DemonEin/DE_IVAExtension/releases/download/v1.0.2/DE_IVAExtension_1.0.2.zip
* https://spacedock.info/mod/1204/ASET%20Props
* https://github.com/linuxgurugamer/ToolbarControl/releases/download/0.1.9.6/ToolbarControl-1.12.0-0.1.9.6.zip
* https://github.com/linuxgurugamer/ClickThroughBlocker/releases/download/0.1.10.17/ClickThroughBlocker-1.12.0-0.1.10.17.zip
* https://spacedock.info/mod/110/QuickStart

Since the VR mod does not support any kind of UI, this mod is useful for getting you directly into the last ship you flew.

## Optional, but useful:

* https://github.com/linuxgurugamer/VesselViewer/releases/download/0.8.8.6/VesselView-1.12.0-0.8.8.6.zip

** NOTE: This mod contains a JSI folder which you MUST merge with the one from RasterPropMonitor.  They are two separate mods in the same directory!  Also, you should delete the MiniAVC.dll file inside the JSI directory that comes with this mod - it's out of date.

# 2. Verify

At this point you should launch the game and verify that you can use the IVA in the mk1pod and mk1 lander can (these are the only supported cockpits right now).  If you can't, you installed something wrong and there's no point in continuing until you fix it.  Leave a ship on the launchpad and exit the game.

# 3. Install VR Mod

1. Download this zip file: https://github.com/JonnyOThan/Kerbal-VR/releases/download/v0.1.0/KerbalVR-0.1.0.zip
2. Run vrinstaller.exe and point it at your KSP install.  This will modify the globalgamemanagers file to enable native unity VR support.  It will make a backup of the old file if you want to restore it.  You can also run ksp with `-vrmode None` on the command line to disable VR (I'd suggest making a shortcut that launches it with VR disabled).
3. Copy the GameData and KSP_x64_Data folders to your root KSP directory (they should merge with the directories that are already there).
4. Launch the game and configure the QuickStart buttons to load up the ship that's on your launchpad.

See the user guide for instructions on how to control the ship: https://github.com/JonnyOThan/Kerbal-VR/wiki/User-Guide