# Troubleshoot performance and slow launches

First identify where the delay happens. A slow download, a long game startup, and low frame rates inside Minecraft have different causes.

## The first launch takes a while

Coffee Client may need to download game files, prepare the loader, or prepare a Java runtime. Watch the status and **Console** for the current step. First-time preparation cannot be compared directly with launching an already prepared profile.

If a download fails, keep the relevant error and retry when the connection is stable. Avoid repeatedly pressing **Launch Minecraft** or changing unrelated settings while preparation is still running.

## Minecraft starts slowly

Compare the same profile across more than one launch. Large modpacks can spend time initializing mods after Coffee Client starts the game.

For a new problem, [duplicate the profile](Duplicating-profiles), then test recent content changes in the copy. A plain Vanilla profile can help show whether the slowdown also occurs without the modpack, but it does not prove a particular mod is faulty.

## Frame rates are low in game

1. Compare with shaders disabled.
2. Reduce demanding Minecraft graphics settings, such as render distance, and compare the same area.
3. Test without recently added visual packs or mods in a separate profile.
4. Change one thing at a time and note the result.

More allocated memory does not automatically produce more frames per second. Check the pack author's memory recommendation and leave room for Windows or your operating system and other applications.

## Memory or Java errors

Use **Settings → Advanced → Performance** for the selected Java profile's memory controls, then **Save changes**. Minimum memory must not exceed maximum memory. Avoid giving Minecraft all of your system memory.

If the error names an unsupported Java version or executable, read [Java and memory](Java-and-memory) and the pack's requirements before overriding the Java path. Share the relevant error through [Reporting a problem](Reporting-a-problem) if you cannot identify it.

---

[Wiki home](Home) · [Console and logs](Console-and-logs) · [Troubleshooting](Troubleshooting)
