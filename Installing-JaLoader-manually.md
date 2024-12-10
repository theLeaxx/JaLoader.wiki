# This method no longer works with versions of JaLoader >= 1.1.0!
Newer versions save some values in the registry, which are harder to manually write. A tutorial will come at some point.

## If you prefer manual installation, there's also a way to do that!

### First, you have to download the latest release of JaLoader from [here](https://github.com/theLeaxx/JaLoader/releases/latest).

After that, open the archive and go into the `Assets` folder.

From there, copy `doorstop_config.ini`, `winhttp.dll` and `discord_game_sdk.dll` to your main game folder, like this:

![image](https://github.com/theLeaxx/JaLoader/assets/101940826/8a530569-6492-43f2-a0ec-b448544a5ae6)

Then, copy `JaLoader.dll`, `JaPreLoader.dll`, `Theraot.Core.dll` and `NAudio.dll` to `Jalopy_Data/Managed`, like this:

![image](https://github.com/theLeaxx/JaLoader/assets/101940826/3457ab0f-f0d9-4d80-8704-0e7a75c8f335)

Now go back into your main game folder, and create a text file named `ModsLocation.json`. In it, write:

* `{`

* `  "ModFolderLocation": "YourDesiredModsLocation"`

* `}`

, where `YourDesiredModsLocation` is, for example, `C:\\Users\\username\\Documents\\Jalopy\\Mods`. 

Make sure the folders exist, and that you're using double slashes (`\\`) instead of single slashes (`\`).

Now go to the mods location you selected, and in it create 3 folders, named `Assemblies`, `Assets` and `Required`.
 
Copy the `JaLoader_UI.unity3d` file from the Assets folder in the archive to the `Required` folder you just created, like this:

![image](https://github.com/theLeaxx/JaLoader/assets/101940826/14554a39-f330-4d81-906a-a2bccb13c7ca)

# You're done! You can now play with JaLoader.