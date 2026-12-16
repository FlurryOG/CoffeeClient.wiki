# Import a modpack

![Coffee Client interface example](https://raw.githubusercontent.com/FlurryOG/CoffeeClient/main/assets/screenshots/import-modpack.png)

_Interface example using sample profiles._

Coffee Client can make a new profile from a Modrinth `.mrpack` or CurseForge export `.zip`.

1. Get a Modrinth `.mrpack` or CurseForge modpack export `.zip` from a source you trust.
2. In **Launcher**, click **New profile / Import pack**, then open **Import modpack**.
3. Click **Choose file**, or drop the file onto the import area.
4. Review the pack preview. Set its **Profile name**; choose **Include optional mods** only if you want them.
5. Click **Import modpack** and wait for it to finish. Then choose the new profile in the Launcher list.

**Important:** A CurseForge pack needs `manifest.json` inside the ZIP; an arbitrary ZIP of mods is not a modpack export. Coffee Client handles CurseForge access for you. An unavailable service or a publisher-restricted file can stop a download; the error message explains what could not be completed. Import never copies account credentials, and the pack's Minecraft version and loader stay fixed in the normal profile form.

## Settings and profile isolation

Imports keep the pack’s Minecraft version and exact loader version and skip Coffee Client’s usual automatic mod additions. In 2.1.92, imported Java packs still share [keybinds, FOV, audio and supported accessibility/control preferences](Shared-game-settings) with other Java profiles. Pack-specific graphics, resource packs and server choices remain local.

## Before you launch

Make sure your account is selected if you need online play. Let the first launch finish downloading the game and loader files. If a pack asks for optional files that were not included, you can manage content from the profile's Mods, Shaders, and Texture Packs views.

---

[Wiki home](Home) · [Download Coffee Client](https://github.com/FlurryOG/CoffeeClient/releases/latest) · [Get help](Troubleshooting)
