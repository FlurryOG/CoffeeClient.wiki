# Save and join servers

**Available in Coffee Client 2.1.92.** Server cards are connection shortcuts for the selected Java profile, not server hosting.

## Save an address

1. Select a Java profile in the **Library**.
2. Find **Servers** below the profile name, player name, Minecraft version and loader fields, above **Launch Minecraft**.
3. Click **+ Add server**. Enter a **Server name** and **Address**, then **Save server**.
4. Use **Copy** to copy its address, **Edit** to change it, or **Remove** and confirm **Remove server** to remove the card. **Cancel** leaves it unchanged.

Each profile can save **up to three servers**. Remove a card to free a slot; editing does not need a free slot. Cards are not shared across profiles, and duplicating a profile starts with no cards. If an older saved list has more than three cards, its entries are kept and can be edited or removed; adding stays unavailable until fewer than three remain.

Enter a hostname or IP address, optionally with a port, not a website URL. An illustrative address is `play.example.org:25565`; it is not a recommended or tested server. IPv6 with a port uses brackets, such as `[2001:db8::1]:25565`. The default port is 25565; allowed ports are 1–65535.

## Join or copy

**Join** launches the saved profile with that server as its connection target. It still needs the appropriate account, game files, loader and compatible mods. A connection shortcut cannot bypass a server's authentication, version or mod requirements.

| Saved Minecraft version | Direct Join in 2.1.92 |
| :--- | :--- |
| Recognized Java `1.20` and later **1.x** release numbers | Uses Minecraft's Quick Play multiplayer argument |
| Recognized Java `1.6`–`1.19.x` release numbers | Uses the older server/port arguments |
| Java `26.x`, snapshots, pre-releases, older or unrecognized versions, and BTA | Unavailable; use **Copy**, launch normally, then open **Multiplayer** |
| Bedrock Edition | Java server cards are not shown; manage servers inside the game |

The 1.x restriction matters: **2.1.92 does not enable direct Join for 26.x**, even though those releases are newer. A supported argument handoff also does not guarantee every modded client accepts it.

Normal **Launch Minecraft** does not remember or reconnect to the last card you joined. It remains a separate launch action.

## What “Not checked” means

Cards do not ping servers, show live online/offline status, or count players. **Not checked** is not an error or an offline result. The cards do not import or replace Minecraft's in-game server list. Server hosting and public friend-sharing were removed from Coffee Client; adding a card does not create a server or public address.

Wait until Minecraft has closed and content work has finished before changing cards. If **Join** is unavailable for your version, **Copy** and in-game Multiplayer are the fallback. If a supported Join fails, inspect [Console and logs](Console-and-logs) before changing settings.

---

[Wiki home](Home) · [Launch Minecraft](Launching-Minecraft) · [Manage profiles](Managing-profiles)
