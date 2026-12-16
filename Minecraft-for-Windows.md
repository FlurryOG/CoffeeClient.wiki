# Play Minecraft for Windows (Bedrock Edition)

**Windows only in Coffee Client 2.1.92.** Coffee Client can open the registered Minecraft for Windows app. Windows x64 also offers confirmed installation/version changes for available catalog releases. You need a valid game license; Coffee Client does not grant ownership.

## Create a Bedrock profile

1. On Windows, click **New profile / Import pack → New profile**.
2. Choose **Bedrock Edition**, give the profile a name, and choose **Automatic** or an available numbered release.
3. Click **Create profile**, select it in the Library, then click **Play Bedrock**.

**Automatic** opens the installed build; if a fresh installation is needed, it uses the newest listed release. It does not force an already installed game to update on every launch. A numbered choice targets that catalog build. Preview, Education, Dungeons and Legends are not this game.

When the matching game is installed, Coffee Client opens it without Java preparation. If installation or a version change is needed on Windows x64, the launcher checks the selected account, shows the download size and asks for confirmation. An unavailable or ambiguous account check does not establish permission to install. Sign in to the intended account in Coffee Client for those checks; sign-in inside Minecraft for Windows is still separate.

## Download without playing

Selecting a numbered release shows **Download** below **Minecraft version**. This saves its package under **Downloads → Coffee Client → Bedrock** without launching the game or changing Windows settings. **Cancel download** discards partial files; **Downloaded · Open folder** opens the saved package location. A package download alone is not an installation or proof of a license. Play can verify and reuse a matching package when installation is needed.

## Before installing or changing versions

- Back up your Bedrock worlds with the game's own world-management/export tools. Windows shares **one installation** across Coffee Client profiles, so different profile choices do not create isolated Bedrock game installs.
- Allow room for the downloaded package, a staging copy and the installed game. Recent package formats also need an additional installer download.
- Windows may request elevation for recent-package setup. Developer Mode may be enabled temporarily and restored afterward; after a forced interruption or power loss, check its state in Windows Settings.
- Windows may refuse a downgrade. Coffee Client does not uninstall the game to force one. If the selected build cannot be confirmed, read the error; **Automatic** is the choice for opening the installed game, not proof a version change succeeded.

## What remains in the Windows game

Minecraft for Windows manages its own Xbox sign-in, worlds, packs, skins, capes and game settings. Coffee Client's Java mods, shaders, skin library, server cards, Java path and memory controls do not manage Bedrock. Windows owns the external game process; Coffee Client reports that it opened the app and does not offer **Close Game** for it.

Linux and macOS **cannot play Bedrock through Coffee Client yet**. The experimental 2.1.93 diagnostics/helper work is **PREVIEW — NOT RELEASED**, not a playable runtime or an alternative installation guide. See [Platforms and release status](Platforms-and-release-status).

---

[Wiki home](Home) · [Platforms and release status](Platforms-and-release-status) · [Troubleshooting](Troubleshooting)
