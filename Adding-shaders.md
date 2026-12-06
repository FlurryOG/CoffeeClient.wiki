# Add shaders

Shader packs change Minecraft Java Edition's lighting and rendering. Installing the pack into a profile is one step; the game also needs a compatible shader engine.

![Shader browser](https://raw.githubusercontent.com/FlurryOG/CoffeeClient/main/assets/screenshots/shaders.png)

_Interface example using a sample profile and Modrinth listings._

## Set up the profile

1. Select the Java profile you want to use.
2. Check the shader engine's supported Minecraft version and loader. Install the engine as a compatible mod where required by its instructions.
3. Open **Shaders → Browse** and select a pack available for the profile, or use **Import** for a pack you already downloaded.
4. Launch Minecraft and use the shader engine's in-game settings to select the pack.

The name **Shaders** in the launcher is a content category, not a guarantee that a shader engine is installed. Follow the engine and pack authors' compatibility requirements.

## If a pack does not appear

Confirm you opened **Shaders** for the profile you actually launched. Check its **Installed** list and use **Open folder** to inspect that profile's shader files. Make sure you imported a shader pack rather than a mod JAR or an entire modpack export.

If Minecraft has no shader-selection controls, check the engine installation first. A pack alone does not add those controls.

## If performance drops

Compare the same world with the shader disabled. Lower the shader's quality options or choose a lighter pack, then test again. Large visual changes can increase graphics workload; raising Java memory is not a general fix for low shader frame rates.

Coffee Client's Java shader manager does not manage Minecraft for Windows graphics packs.

---

[Wiki home](Home) · [Browse content](Browsing-content) · [Performance troubleshooting](Performance-and-launch-troubleshooting)
