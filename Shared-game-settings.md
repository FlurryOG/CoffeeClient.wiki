# Shared Java game settings

Coffee Client shares supported Java **keybinds, field of view, audio, accessibility and control preferences** across profiles, including imported Modrinth and CurseForge modpacks. Bedrock settings are separate.

## Change a shared setting

1. Launch a Java profile and change the control or supported setting inside Minecraft.
2. Finish the relevant settings screen so Minecraft saves it. For keybinds, finish the **Controls** screen.
3. Close the game and let it finish saving before launching another profile.
4. Launch the other profile to receive the latest shared values.

Coffee Client observes saved changes while running and captures a final update when the game closes. Another profile receives changes at launch, not by overwriting options while its game is using them. If Coffee Client was closed when changes were saved, it can recover changes from existing profile snapshots on the next Java launch.

## What stays local

Imported packs keep pack-specific **graphics, resource packs and server choices** local; they still share the supported controls, FOV, audio and accessibility preferences above. Regular Java profiles also share supported video settings. Imported packs do not receive Coffee Client's usual automatic mod additions.

Different Minecraft releases support different options. Coffee Client translates supported older key and sound formats, but unsupported bindings or settings may retain a local default. A missing mod's keybinds are not injected into another profile.

If a control appears to revert, confirm Minecraft saved it and check the other profile after a fresh launch. Read [Console and logs](Console-and-logs) for synchronization errors rather than editing shared files blindly. Back up important worlds and configurations before experimenting; separate profile folders do not make every supported option independent.

---

[Wiki home](Home) · [Manage profiles](Managing-profiles) · [Back up worlds](Backing-up-worlds)
