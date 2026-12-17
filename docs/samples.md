[BR34KSPAM](../README.md) / v0.3.0

# WAVs, saves and troubleshooting

## Bring your own clip

Start with one short riff. Launch BR34KSPAM once, exit to NextUI, shut down and back up the card. Enable hidden files if you can’t see `.userdata`.

1. Open `.userdata/tg5040/br34kspam-recorded/samples/` on the card.
2. Copy in your WAVs. Use short names. Put a file called `index.txt` in this same folder.
3. In `index.txt`, list one relative path per line. Match capitalization exactly and use forward slashes. Save it as plain UTF-8 without a byte order mark.

```text
Riff.wav
Drums/Fill.wav
```

In this example, `Riff.wav` sits beside `index.txt` and `Fill.wav` is inside a `Drums` subfolder. To specify a loop’s length, append a single **Tab** character and **1**, **2** or **4** after the filename on its line.

Eject safely, boot and relaunch. Hold **Select**, choose **Samples** and press **A**. Tap **R4** until **Personal** appears. Use **L1 / R1** to change pages.

Tap a face button to select and listen. Release **R2** and tap **L4** to put the clip on the Sample lane. Press **Start** if stopped.

| File requirement | Limit |
| --- | --- |
| WAV encoding | 16-bit or 24-bit PCM, mono or stereo |
| Sample rate | 8–96 kHz |
| Per file | Up to 16 seconds and 16 MiB |
| Personal library | Up to 42 files and about 70 seconds total, whichever limit comes first |

The WAV pool has 128 slots. The bundled clips use 86 of them. The 45 recorded drum loops are counted separately.

## Keep a session linked

Use **Menu → Save → A** and wait for **SAVED**. The app opens that session next time. Both launch routes share `.userdata/tg5040/br34kspam-recorded/session-v03-131`. Back up the entire `br34kspam-recorded` folder, including your WAVs and index.

**Append new entries at the bottom of the list.** Reordering an index can make an older session call up a different clip. If you rotate collections, keep a matching copy of the index and audio with each project.

| Slot | Factory sounds | Count |
| --- | --- | ---: |
| 001–045 | Recorded drum breaks | 45 |
| 046–074 | Metal Guitar | 29 |
| 075–095 | Industrial | 21 |
| 096–115 | Kitchen Sink loops | 20 |
| 116–131 | Kitchen Foley hits | 16 |

## Quick fixes

| Symptom | What to check |
| --- | --- |
| The shortcut won’t open | Check the [card layout and Synths dispatcher](install.md). Try Tools directly. |
| My WAV is missing | Check the index path, filename case and PCM format. Try just one short clip with a new index on a backed-up card and relaunch. |
| I hear the preview but the loop is quiet | In Chop, click **L3** if needed to focus Sample. Check **L4 Mute**, **Sample Level** and **Level Match** one field left of **Play**. Previews are stereo and chops play in mono. |
| My clip won’t repeat | Select **Play** on Sample. **↑** selects Sync Loop. **↓** selects One Shot for individual triggers. Check that transport is running. |
| The last pads are empty on a short Foley hit | Short hits can end before a full drum bar. Load them on Sample with **L4** for their natural length. Use Chop for slots above 128, beyond the Split editor’s range. |
| A sound is stuck | Choose **Menu → Panic** to stop playback. Press **Start** to resume. |
| Exit warns about unsaved changes | Press **B**, save, wait for completion and then exit to NextUI before sleep. |

[Build a second-lane pattern](kitchen-loop.md) · [Controller reference](controls.md)
