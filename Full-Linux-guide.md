## This guide assumes you already have Steam and Jalopy installed, and JaPatcher >=5.1.2 downloaded, and extracted.

# Pre-requirements

First, we need to find Jalopy's game files location, by opening Steam, right clicking on Jalopy, then on `Manage`, then on `Browse local files`

This will open a file browser, just copy the location from the navigation bar, and store it somewhere temporarily (e.g. clipboard)

We also need to tell wine to use the native `winhttp.dll`, found in the game folder.

To do this, right click on Jalopy (in Steam), then on Properties, in General, and write `WINEDLLOVERRIDES="winhttp=n,b" %command%`
<img width="822" height="588" alt="image" src="https://github.com/user-attachments/assets/34e997b7-792a-44eb-a055-c520906a41ee" />


# Patching

Next, run `JaPatcher.exe`, either via Wine, either add it as a Non-Steam game in your Steam library, and run it.

<img width="420" height="182" alt="image" src="https://github.com/user-attachments/assets/56fe70d5-175b-4387-9273-c65def7467fa" />

A small message should appear, press OK, after which a small window with a large text box should appear.

<img width="519" height="142" alt="image" src="https://github.com/user-attachments/assets/bf8663f4-2177-4e59-b1e8-2db13124fea3" />

Paste the path to Jalopy there, as instructed, then press OK.

<img width="581" height="311" alt="image" src="https://github.com/user-attachments/assets/60d056fb-a8dd-43e5-ba22-9a741e86cf6b" />

Now press "Install", and select your desired mod location.

Done!

# JaPatcher won't start!

If JaPatcher complains about a missing DLL (while it exists), or refuses to start, or wine throws a "Could not load mono into this process" error, all you need to do is:

1. Install winetricks, select the default wine prefix, and select Install a Windows DLL or component
2. Select `dotnet35`, `dotnet40`, `dotnet45`, `dotnet46`, `dotnet48`, and click OK
3. Install every one of them using the installer