# When something goes wrong

Most problems are easier to narrow down one change at a time.

## Choose a focused guide

| Problem                                             | Guide                                                                            |
| :-------------------------------------------------- | :------------------------------------------------------------------------------- |
| Slow preparation, long launches, or low frame rates | [Performance and launch troubleshooting](Performance-and-launch-troubleshooting) |
| A mod fails after a version or loader change        | [Mod compatibility](Mod-compatibility)                                           |
| Installed shaders do not appear                     | [Adding shaders](Adding-shaders)                                                 |
| Resource-pack changes are not visible               | [Using texture packs](Using-texture-packs)                                       |
| Skin import, preview, application, or cape problems | [Skin and cape troubleshooting](Skin-and-cape-troubleshooting)                   |
| You need to preserve a world before testing         | [Back up worlds](Backing-up-worlds)                                              |

## A profile will not launch

Check that its Minecraft version matches its loader and mods. If you just added a mod, disable it and try again. Imported packs may need their first download to finish before they can launch.

## A modpack import stops

Confirm it is a Modrinth `.mrpack` or an exported CurseForge `.zip`, not a ZIP of loose mods. CurseForge exports normally list files to download; a service outage or a publisher-restricted file can stop the import. Coffee Client handles CurseForge access for you; you do not need to obtain an API key. The failed import does not add a half-finished profile. See [Import a modpack](Importing-modpacks).

## A mod or pack is missing

Check that you selected the intended profile before opening **Mods**, **Shaders**, or **Texture Packs**. Look under **Installed**; a disabled mod stays listed but will not load. A resource pack still needs to be enabled in Minecraft.

## Online play or skins do not work

Go to **Settings → Account** and make sure the correct Microsoft account is active. Applying a Java skin requires a connected account. Bedrock skin changes happen inside Minecraft for Windows.

## Join is disabled or a server says “Not checked”

[Server cards](Server-cards) do not probe server status. **Not checked** does not mean offline. Direct Join in 2.1.92 recognizes eligible 1.x Java releases, not 26.x, snapshots, pre-releases or BTA; use **Copy**, normal launch and Multiplayer for unsupported versions. Remove one saved card to free a slot when a profile already has three.

## Bedrock is unavailable on Linux or macOS

This is a platform limitation, not a missing Java runtime or account setting. **2.1.92 Bedrock gameplay is Windows-only**. The 2.1.93 experimental diagnostics/helper work is **PREVIEW — NOT RELEASED**, and does not enable Linux/macOS Play either. See [Platforms and release status](Platforms-and-release-status).

## An update does not install

Check **Settings → Updates** for its status and release notes. Automatic updates are not available for the unsigned macOS preview, development builds or Windows portable builds; unpacked Linux builds are also excluded. Mac users download a new DMG/ZIP manually. For supported installed Windows builds and writable Linux AppImages, see [Update Coffee Client](Updating-Coffee-Client). A Minecraft game-version change is separate from a launcher update.

When asking for help, include the Coffee Client version, Minecraft version, loader, what you clicked, and the relevant error or log text. Do not share Microsoft sign-in codes or private account details. [Reporting a problem](Reporting-a-problem) provides a practical checklist for the report.

---

[Wiki home](Home) · [Download Coffee Client](https://github.com/FlurryOG/CoffeeClient/releases/latest) · [Get help](Troubleshooting)
