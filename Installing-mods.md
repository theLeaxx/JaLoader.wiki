# Installing Mods in Jalopy

## In-game
- If JaDownloader is enabled, you can open the mods list and search for the mod's install link (e.g. `jaloader://install/author/name`), and an "Install" button will pop up.

## Locating Your Mods Folder

There are several ways to find your mods folder:

- **In-Game:** Check the top-left part of your screen; the mods folder location is displayed. Toggle this on or off in the settings.
- **Via JaPatcher:** If your Jalopy installation is already patched, JaPatcher will display the current mod location.
- **JaLoader < 1.1.0:** Check the contents of `ModsLocation.json` in your Jalopy main folder. Open it with a text editor to see your mods path.

## Placing Your Mods

1. **Manual Method:** Drag and drop your mod files (usually `.dll` or other relevant formats) directly into the mods folder.
   
2. **Fancy Method - JaDownloader:**
   - Enable the `Enable JaDownloader` option in the modloader settings.
   - Mods that support JaDownloader can be automatically installed using this feature.

## Important Note:

- Check for any mod dependencies or specific JaLoader versions required by the mods you intend to install.
  - If you're missing required dependencies or have an incompatible JaLoader version, JaLoader will prompt you with instructions on what steps to take to resolve the issue.

You're done! Your mod is now (most likely) successfully installed and ready for use in-game!