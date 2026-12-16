# Skin and cape troubleshooting

Coffee Client's skin library is for Minecraft Java Edition. Minecraft for Windows manages its skins and capes inside that game. For Java, select the intended Microsoft account under **Settings → Account** before applying a skin or managing a cape.

## A skin will not import

Check that the file is a readable PNG with dimensions of **64 × 64** or **64 × 32**, and is no larger than **1 MiB**. The library holds up to **50** skins. An identical PNG already in the library is skipped, even if you renamed the file. If you have reached the limit, export any skin you want to keep before deleting an entry, then try again. See [Skins](Skins).

## The preview or model looks wrong

Select the skin in **Skins** and check whether **Classic** or **Slim** matches the skin you chose. Save the change if needed. The preview lets you turn the character and inspect its appearance before applying it. If a saved skin no longer displays, try importing a copy of the original PNG; do not delete your only copy while investigating.

## A skin will not apply

Make sure the correct Java account is signed in and selected, then choose the skin and click **Apply skin**. Read any message in the wardrobe and check your connection if the action fails. A local skin in the library is not applied to the account until you choose to apply it.

## A cape is missing or did not change

Select the correct account under **Settings → Account**, then open **Skins → Capes** and use **Refresh**. In 2.1.92 this gallery is **view-only**: clicking a cape changes its preview, not the account. Return to **Skins**, select a saved skin and choose an owned cape in its **Cape** selector, then **Apply skin**. Coffee Client cannot grant a new cape. **Keep current cape** leaves it unchanged, while **No cape** removes it when the skin is applied. Skin and cape changes can finish separately, so read any partial-success message and check the cape before retrying. See [Capes](Capes).

If the issue continues, use [Reporting a problem](Reporting-a-problem) to share the relevant error without exposing account details or sign-in codes.

---

[Wiki home](Home) · [Download Coffee Client](https://github.com/FlurryOG/CoffeeClient/releases/latest) · [Get help](Troubleshooting)
