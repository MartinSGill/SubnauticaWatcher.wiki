# Welcome to the SubnauticaWatcher wiki!

## Installing

1. Clone the repository
1. Open solution in Visual Studio 2017
1. Edit the project settings to put the output location to your subnautica directory
1. Compile the project/solution.
1. Download [dnSpy](https://github.com/0xd4d/dnSpy), unzip it somewhere and start it.
1. Browse to "Managed" folder in Subnautica (`Steam\steamapps\common\Subnautica\Subnautica_Data\Managed`)
1. Make a backup copy of Assembly-CSharp.dll
1. Verify that the `SubnauticaWatcherMod.dll` is in that folder. (If not, go back to step 2.)
1. Open `Assembly-CSharp.dll` from (`Steam\steamapps\common\Subnautica\Subnautica_Data\Managed`)
1. Expand the assembly structure.
1. Find GameInput class
1. Find Awake() method
1. Right-Click and select `Edit Method...`
1. At the bottom left of the new window click on "Add Assembly" icon.
1. Select the `SubnauticaWatcherMod.dll` and click "Open".
1. In the last line of the method (after the "for" loop) add: `SubnauticaWatcherMod.Patching.Patcher.Patch();`
1. Click "Compile"
1. Select menu "File" -> "Save All", then click ok.
1. Close dnSpy
1. Run Subnautica, start/load a game
1. Start a browser (I've only tested with Chrome) and go to http\\:localhost:63030

## Notes about the map

* The data comes from the Wiki and is not entirely accurate.
* If you want to just see the plain map, or different maps, use the "layers" menu at the top right.
* Bottom Left ("P") is the player position
* Bottom Right ("M") is the cursor position




