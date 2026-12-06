# Check mod compatibility

Before adding a mod, match three things: **Minecraft version**, **mod loader**, and **required dependencies**. A download's popularity or filename cannot replace those checks.

## Before installation

1. Select the intended profile in the **Library**.
2. Confirm the version and loader shown in the launcher.
3. Open **Mods → Browse** and review the project's available versions.
4. Install a compatible release. Coffee Client resolves required dependencies when the provider makes compatible downloads available.

Manually imported files need the same checks. Coffee Client does not make an incompatible JAR compatible by copying it into a profile.

## Common mismatches

| What you see                              | What to check                                                                                 |
| :---------------------------------------- | :-------------------------------------------------------------------------------------------- |
| The mod works in another profile          | Compare both profiles' Minecraft versions and loaders                                         |
| A mod is absent from search               | Check whether the publisher provides a release for this exact setup                           |
| A loader reports a missing dependency     | Read the named requirement and obtain its compatible release                                  |
| A launch fails after several additions    | Disable the recent additions and re-enable them one at a time                                 |
| A file appears disabled after duplication | Review the duplication warning; an installable compatible replacement may not have been found |

## When the catalog cannot help

Catalog availability varies by profile, provider, and publisher permissions. A project may be unavailable even though you can find a webpage for it. Refresh or retry if there is a service error; do not choose a different game's release merely to bypass a compatibility filter.

For local files, **Find artwork** can identify an exact known file and add its project details. An unmatched file can still appear in **Installed**, but it should not be assumed compatible or eligible for automatic updates.

Stop Minecraft before changing content. Use a [backup](Backing-up-worlds) and a separate test profile when changing an established modded world.

---

[Wiki home](Home) · [Choose a loader](Choosing-a-mod-loader) · [Console and logs](Console-and-logs)
