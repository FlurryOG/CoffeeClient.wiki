# Update a modpack carefully

Updating Coffee Client, updating individual mods, and replacing a complete modpack release are different operations. A pack release can change configurations and other files as well as mods.

## Keep the original setup

1. Stop Minecraft and [back up the profile](Backing-up-worlds).
2. Read the pack author's release notes and any world-migration instructions.
3. Obtain the newer Modrinth `.mrpack` or CurseForge export `.zip`.
4. [Import it as a new profile](Importing-modpacks), using a name that distinguishes it from the old release.
5. Launch the new profile on its own before moving any worlds or personal settings into it.

This lets you check the newer release while keeping the original setup available. Do not overwrite the original profile's files merely because both releases use the same pack name.

## Moving a world

Follow the pack author's instructions first. With the game closed, work from a backup copy of your world. Keep the old world until you have verified the new setup.

A Minecraft-version or content change can affect a world's saved data. Opening an existing world without its required mods, or trying to downgrade it afterward, may not be safe. A successful launch of the new pack does not prove every old world will work.

## Why not click Update all?

**Mods → Check updates** checks known individual mods against the selected Minecraft version and loader. **Update all** is not a complete modpack-release migration and does not reproduce all of a pack author's configuration changes.

Imported profiles retain the pack's Minecraft version and exact loader version. Use the supplied setup unless the pack author recommends a change. Do not assume a newer mod release is part of the newer pack release.

---

[Wiki home](Home) · [Import a modpack](Importing-modpacks) · [Update individual mods](Updating-mods)
