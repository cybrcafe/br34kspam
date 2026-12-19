# BR34KSPAM

**A two-lane sampler and sequencer for TrimUI Brick Pro · NextUI tg5040 · Cyber-Café**

[**Download v0.3.0**](https://github.com/cybrcafe/br34kspam/releases/download/v0.3.0/BR34KSPAM-0.3.0-NextUI.zip) · [Install on your card](docs/install.md) · [Play your first break](docs/first-break.md) · [Controls](docs/controls.md)

Keep a drum break running under one thumb. Hold a slice and hit a shoulder to jump across the waveform. Use the other lane to cut up a guitar riff, stretch a loop across two bars or turn a fork scraping a bowl into a backbeat.

![BR34KSPAM Live in the Oxide skin, playing Ratchet 175 at 170 BPM with slices 1 through 4 on the pads](docs/images/live.webp)

## Play in four moves

1. Start with the volume low. Open **BR34KSPAM** and press **Start** in Live.
2. Hold **R2** and tap **↑ / ↓** to browse breaks or **← / →** for tempo. Release **R2**.
3. Tap **Select** for Chop. Tap **L1**, then hold **A** for slice 1. Keep **A** down and tap **L2** to jump to slice 5.
4. Release **A**. Push the right stick right for a roll, then let it spring back to hear the beat again.

Use **Menu → Save** to keep the session. Exit to NextUI before putting the Brick to sleep.

## Make a track

| Guide | What you’ll do |
| --- | --- |
| [Your first break](docs/first-break.md) | Read the waveform, jump between banks and play a fill. |
| [Build a Kitchen Sink loop](docs/kitchen-loop.md) | Layer Tine Rasp over drums, pitch one cut down and write a four-hit pattern. |
| [Controller reference](docs/controls.md) | Find all 16 pads, both stick maps, recording controls and the four 8-bit voices. |
| [WAVs, saves and troubleshooting](docs/samples.md) | Add your own clips, keep projects linked and recover a quiet lane. |

The **131 sounds** include 45 recorded drum breaks, 20 Kitchen Sink loops, 16 kitchen Foley hits, 29 Metal Guitar clips and 21 Industrial clips. Add 8-bit leads, chords, pads and noise, then arrange patterns into a song.

## In development

The private Brick build adds named song saves. Use **Songs** to start a new song, save a named copy, or scroll through and load your saved songs. Saves stay on the Brick and use your existing sample library. This build also adds selectable 8-bit arpeggios, chord progressions, and adjustable delay and reverb.

The public **v0.3.0** download below does not include these features.

## Pick one install

| Download | Where it goes |
| --- | --- |
| [BR34KSPAM-0.3.0-NextUI.zip](https://github.com/cybrcafe/br34kspam/releases/download/v0.3.0/BR34KSPAM-0.3.0-NextUI.zip) | Manual install with a **Synths** shortcut. Read `INSTALL.txt` first and keep any existing SYNTH dispatcher. |
| [BR34KSPAM.pak.zip](https://github.com/cybrcafe/br34kspam/releases/download/v0.3.0/BR34KSPAM.pak.zip) | **Tools** only. Extract the contents into `Tools/tg5040/BR34KSPAM.pak/` on a backed-up card. |

Follow the [installation guide](docs/install.md) for exact paths and updates. This edition uses a separate save folder. Keep older projects with their matching bank.

[Release notes](https://github.com/cybrcafe/br34kspam/releases/tag/v0.3.0) · [Application source and licenses](https://github.com/cybrcafe/br34kspam/releases/download/v0.3.0/BR34KSPAM-0.3.0-source.zip) · [SHA256SUMS.txt](https://github.com/cybrcafe/br34kspam/releases/download/v0.3.0/SHA256SUMS.txt)

Built on LOAF BREAKER and CHOPPAH. Drum recordings include Spencer Tweedy’s Drumprints. See `CREDITS.txt` and `Sounds/Drum-Loops.tsv` in the Pak for contributors, recording details, edits and licenses.

## A note about the guitar samples

The guitar samples in BR34KSPAM are AI-generated placeholders I made locally on my own GPU. I’m working on replacing them with real recordings. I can’t just chop up songs I love and ship them with the app without permission, so I used placeholders for now.

If you play guitar and want to contribute, send me something you recorded and can give me permission to include in BR34KSPAM. Chugs, riffs, weird noises, whatever you think would be fun to chop up. I’d love to hear it and credit you if I use it.

I’d like to get all the AI-generated samples out of the app if I can. I made BR34KSPAM for humans to do human things.

<details>
<summary>Verify the downloads</summary>

Run `sha256sum -c SHA256SUMS.txt` beside the three release archives, or check the digest for the archive you chose.

```
4ce786dec715617659b3aa85655b1ebb487cd5b2214dee1d52d0193fd8a52fa2  BR34KSPAM-0.3.0-NextUI.zip
eb0c0be24bddec3e7b46b863c60819c35c5dde90bb26c7256968a67e8492f652  BR34KSPAM-0.3.0-source.zip
f522dc99c3b3799bc40624ecf5b8fe58ef3e12f379e1f4fd0469a45c76de7cd0  BR34KSPAM.pak.zip
```

</details>
