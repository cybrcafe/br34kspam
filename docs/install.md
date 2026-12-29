[BR34KSPAM](../README.md) / v0.3.32

# Install on NextUI

For **TrimUI Brick Pro** running **NextUI tg5040**. Pick one route. Both open the same app and use the same session.

| I want to launch from | Download |
| --- | --- |
| **Synths** or **Tools** | [Manual ZIP with Synths shortcut](https://github.com/cybrcafe/br34kspam/releases/download/v0.3.32/BR34KSPAM-0.3.32-NextUI.zip) |
| **Tools** only | [Tools Pak ZIP](https://github.com/cybrcafe/br34kspam/releases/download/v0.3.32/BR34KSPAM.pak.zip) |

Check the archive against [SHA256SUMS.txt](https://github.com/cybrcafe/br34kspam/releases/download/v0.3.32/SHA256SUMS.txt). Shut the Brick down and back up the card. All paths below start at the root of the SD card.

**Updating?** Back up the old `Tools/tg5040/BR34KSPAM.pak/` and `.userdata/tg5040/br34kspam-recorded/` together. Move the old Pak off the card before copying the new one. Leave user data in place, including samples, libraries and sessions. All 304 slots and the `session-v0325-304` profile carry over from 0.3.25. Use 0.3.32 or later to reopen newly saved songs and packs. Select **12 Settings → Groove → 8-Bit Mix → Original** for previous levels.

**Coming from the 131-sound edition?** Import older portable packs in 0.3.17 before first launching the 304-sound edition. If the new profile is absent, compatible local songs, resume files, linked WAVs, MIDI settings and favorites are copied from `session-v0316-131` into `session-v0325-304`. If the 0.3.16/17 profile is absent, the launcher checks for a 0.3.0 resume. Keep the shared `samples/` and `melodies/` folders in place. The old profiles stay separate. To roll back, use your backup of the old Pak and its matching profile.

## Manual ZIP with Synths shortcut

1. Extract the manual ZIP on your computer. Open `INSTALL.txt` in the extracted folder.
2. Copy **the two folders inside `App`** to the card root. Merge the Tools and Roms folders, keeping all other apps.
3. Check for the following files on the card.

```text
Tools/tg5040/BR34KSPAM.pak/launch.sh
Roms/Synths (SYNTH)/BR34KSPAM.synth
```

Check `Emus/tg5040/SYNTH.pak/`. If it is absent, copy the `Emus` folder from `Fresh menu only` to the card root. **If it exists, keep your current dispatcher.** This is the launcher shared by your Synths entries.

Safely eject the card, boot NextUI, lower the volume and open **Synths → BR34KSPAM**.

If the shortcut fails, try **Tools → BR34KSPAM**. If Tools works, back up the existing `Emus/tg5040/SYNTH.pak/launch.sh` and follow **Existing menu** in the manual ZIP’s `INSTALL.txt` to add support for the marker. Keep the rest of the launcher intact.

## Tools Pak ZIP

1. Create `Tools/tg5040/BR34KSPAM.pak/` on the card.
2. Extract the **contents** of `BR34KSPAM.pak.zip` directly there. Check that `launch.sh` sits immediately inside `BR34KSPAM.pak/`. An extra folder level will hide the launcher.
3. Eject safely, boot NextUI, lower the volume and open **Tools → BR34KSPAM**.

## First launch

The intro plays sound. Press a button to skip it during loading. The terminal appears only while the app has work left to do. On a fresh session you’ll land in Live with **Ratchet 175** ready. Press **Start** to hear the break, or **Menu → R3** while stopped to try FIRST BLOOD.

Finish with **Menu → Save → A**, wait for the save, then **Menu → Exit → Right → A**. Return to NextUI before sleep.

[Play your first break](first-break.md) · [WAVs and saves](samples.md) · [Controller reference](controls.md)
