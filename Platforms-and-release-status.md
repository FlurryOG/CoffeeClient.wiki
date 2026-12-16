# Platforms and release status

These guides describe the public **Coffee Client 2.1.92** release. Check your installed version in **Settings → Updates** and compare it with the [official release](https://github.com/FlurryOG/CoffeeClient/releases/tag/v2.1.92). A development version number or a pending change is not a published download.

## Released platform choices

| Platform | Java Edition | Bedrock Edition in Coffee Client | Launcher updates |
| :--- | :--- | :--- | :--- |
| Windows | Java profiles and compatible loaders/content | Minecraft for Windows; see [Windows Bedrock](Minecraft-for-Windows) | Automatic for the installed Windows build, not portable/development builds |
| Linux x64 AppImage | Java profiles and compatible loaders/content | **Not playable** | Automatic when the AppImage is writable |
| macOS universal preview, Intel and Apple Silicon | Java profiles and compatible loaders/content; preview limitations apply | **Not playable** | Manual DMG/ZIP download; no automatic updates |

Minecraft is not bundled, and game ownership and third-party requirements still apply. A launcher download for an operating system is not proof that every Minecraft release, mod or loader works there. Historical loaders and native game dependencies can have their own platform limits.

The Mac preview is **unsigned and not notarized**. It may require Apple's normal approval through **System Settings → Privacy & Security**. Use the official download; do not disable system-wide security protections. For update steps, see [Update Coffee Client](Updating-Coffee-Client).

## 2.1.93 preview — NOT RELEASED

Experimental Linux/macOS Bedrock runtime diagnostics and a Linux x64 helper downloader belong to the **2.1.93 preview, NOT the released 2.1.92 interface**. Do not look for those controls in 2.1.92 or treat a source changelog entry as a public release.

Even in that preview, selecting local files or downloading a helper does **not** provide a complete runtime, Store/Xbox authentication, game installation, or Play. Linux and macOS Bedrock are **not playable in Coffee Client yet**; macOS managed downloads are unavailable. There is no live cross-platform Bedrock game updater. These are limitations, not installation instructions or a recommendation to run another launcher.

---

[Wiki home](Home) · [Getting started](Getting-started) · [Minecraft for Windows](Minecraft-for-Windows)
