# Lockerv1

**Lockerv1 is a Windows visual optimization tool for Path of Exile and Path of Exile 2.** It lets you configure selected client-side visual patches, camera zoom and minimap options from a single interface. Reducing visual effects may improve clarity or performance depending on the scene and hardware; FPS gains are not guaranteed.

![Lockerv1 interface](Images/screenshot.png)

> **Account risk:** Grinding Gear Games' [Terms of Use](https://www.pathofexile.com/legal/terms-of-use-and-privacy-policy) prohibit modifying the game client or its data without permission. Using this tool can result in account action. Lockerv1 is an independent project and is not affiliated with or endorsed by Grinding Gear Games.

## Features

- **Sherlock Special** selects camera, monster life bars, Delirium, corpses, environment and minimap patches. Camera zoom is adjustable with a slider and presets.
- **FPS Boost** adds shadows, particles, light and screen-filter patches to the current selection.
- **Extreme Effects** selects a more aggressive collection of effect and environment patches. Review it carefully: removing effects can make some visual cues harder to see.
- **Low Graphics** separately changes recognized existing settings in the selected game's graphics configuration, including low texture quality and dynamic resolution/culling where supported. **Undo graphics** restores values that still match those set by Lockerv1, preserving subsequent user changes.
- Additional options include map mod colors, monster icons, loading screens and game-specific visual patches.
- Original game files are backed up before patching; **Restore original** restores eligible files. Graphics settings have their own separate backup and undo action.

The graphics option only changes recognized keys and formats. It does not provide a custom LOD control. Game updates can change file formats or replace patches, so individual options may stop working until updated.

## Getting started

1. Close Path of Exile and select **PoE 1** or **PoE 2**.
2. Select `Content.ggpk` for the standalone client or `Bundles2/_.index.bin` for a Steam/Epic installation.
3. Choose a preset or enable individual patches, and adjust their settings.
4. Review the selection and click **Apply**. Use **Restore original** to undo game-file patches.

**Low Graphics** is a separate action that edits the graphics configuration after confirmation; it does not require the game file path. Keep the game closed for both applying and undoing graphics settings.
