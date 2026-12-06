# Back up worlds and profiles

Make a separate backup before changing a world's Minecraft version, replacing a modpack, or removing files. Keeping the backup outside the working profile protects it from later edits to that profile.

## Find the right folders

1. Select the profile in Coffee Client.
2. Turn on **Settings → Advanced**.
3. Open **Settings → Files** and note its **Game folder**.
4. Use **Mods**, **Shaders**, or **Texture Packs → Open folder** to check where that profile keeps its content.

Do not assume two profiles share the same folder. Some setups keep game files and content in different directories. Include both when making a complete setup backup.

## Copy a backup

1. Exit Minecraft and wait for it to finish closing.
2. Close Coffee Client before copying a complete profile backup.
3. Copy the relevant folders to a separate location with a recognizable name and date.
4. Check that the copy contains the worlds and other files you intended to preserve.

For Java worlds, look for the world's folder under the game folder's `saves` directory. A complete setup can also need mods, resource packs, shaders, configurations, and game options. A copy of only `saves` does not preserve all modpack requirements.

Coffee Client's [Duplicate profile](Duplicating-profiles) makes an independent setup and copies user data, including worlds and settings. It is useful for experiments, but an extra copy in a separate backup location is still valuable.

## Restore carefully

Keep the current files until you have checked the backup. Restore into a separate compatible profile first where practical, with Minecraft closed. Match the original version, loader, and required mods before opening a modded world. Loading it with missing content or an older game version can change or damage it.

For Bedrock worlds, use Minecraft for Windows' own world-management and export tools. Coffee Client's Java profile folders are not Bedrock backups.

---

[Wiki home](Home) · [Find your files](Files-and-backups) · [Update a modpack](Updating-modpacks)
