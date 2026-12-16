# Read logs

![Coffee Client interface example](https://raw.githubusercontent.com/FlurryOG/CoffeeClient/main/assets/screenshots/console.png)

_Interface example using sample profiles._

A useful error message is usually close to the time the problem happened.

## Launcher and game

Open **Console** near the top of Coffee Client. Use **Launcher**, **Game**, and **Chat** to narrow the message source, and **All**, **Warnings**, **Errors**, and **Fatal** for the severity view. Errors and Fatal are separate filters; stack traces stay with their messages. Chat detection is best-effort and depends on the format Minecraft emits. Try the action again, then read the newest entries rather than an older message from a different profile.

## Download retries are not necessarily crashes

In 2.1.92 an asset warning with **Retrying** describes a failed download attempt. If a later recovered summary and **Game assets are ready** appear, preparation recovered; exhausted or invalid downloads stop preparation with an error. A ready message still does not prove Minecraft reached its title screen. Keep the final error and nearby context when a launch stops.

Retry diagnostics include bounded nested connection/error codes without raw request URLs or user paths. Do not infer a specific DNS, IPv6 or GPU fault from a generic connection error alone. Game warnings and game exit codes are separate evidence.

When reporting a problem, include what you clicked, the profile type, Minecraft version, and the relevant error text. Remove account tokens, sign-in codes, personal paths, and private addresses before sharing logs publicly.

---

[Wiki home](Home) · [Download Coffee Client](https://github.com/FlurryOG/CoffeeClient/releases/latest) · [Get help](Troubleshooting)
