# BR34KSPAM

**A two-lane sampler and sequencer for TrimUI Brick Pro · NextUI tg5040 · Cyber-Café**

[**Download v0.3.17**](https://github.com/cybrcafe/br34kspam/releases/download/v0.3.17/BR34KSPAM-0.3.17-NextUI.zip) · [Install on your card](docs/install.md) · [Play your first break](docs/first-break.md) · [Controls](docs/controls.md)

Keep a drum break running under one thumb. Hold a slice and hit a shoulder to jump across the waveform. Use the other lane to cut up a guitar riff, stretch a loop across two bars or turn a fork scraping a bowl into a backbeat.

![BR34KSPAM Live in the Oxide skin, playing Ratchet 175 at 170 BPM with slices 1 through 4 on the pads](docs/images/live.webp)

## Melody Bank

Hold **Select**, choose **10 8-BIT**, then press **R4 → R1**. Turn on **Lead** with **A** if it’s off. Press **Start** and use **← / →** to pick a field and **↑ / ↓** to change it.

- **GEN + ARP** keeps your original generator, chords and bounce settings, including Pin Rush.
- **HOOKS** gives each of nine genres a four-bar phrase. Try **Call / Answer**, **Cutback** or **High Reply**. Go back with **R4** and tap **X** for a new seed.
- **MIDI FILE** plays your melody with its original notes, velocities, rests and durations against the project tempo and swing. Transpose starts at zero. The arp and scale correction stay out of the way.

Put your own `.mid` files in `.userdata/tg5040/br34kspam-recorded/melodies/` and reopen the app. Use one monophonic track, 4/4, 2–8 bars, PPQ timing and up to 92 notes. Keep names short and distinct. The browser accepts up to 64 files, 64 KiB each. See `CONTROLS.txt` for the full limits.

## Songs on the Brick

Stop playback, disarm recording and press **Menu → Y**. Choose **Save As** to name a local copy. In **Load**, scroll with ↑ / ↓ or page with L1 / R1. A opens the selection and B backs out. Keep your WAVs in place because songs reference them.

To move a song between cards with this 131-sound edition, choose **Save As → Export Pack** in Songs. Copy `pack-NAME.bsp` between the cards’ `.userdata/tg5040/br34kspam-recorded/session-v0316-131/` folders. On the other Brick choose **Import Pack → Load**. The pack carries your active MIDI phrase and, when used, the original personal Sample WAV, including its metadata. The WAV limit is 16 seconds and 16 MiB. Only import packs you trust and share audio you have permission to distribute. Keep linked WAVs in place. Existing names are protected.

Click **L3** in Live to browse sounds. **A** previews, **X** stars a sound and **L4** loads Drums. Hold **R2** and tap **L4** for Sample. In **8-Bit**, press **R4** for arpeggios and chords. Page to **Space** for delay and reverb.

Back up your Pak and user data before upgrading. Version 0.3.17 keeps the v0.3.16 profile and factory slots. First launch can still copy the v0.3.0 resume files into a separate profile. Restore your backup if you return to an older version. See the included CONTROLS.txt and MIDI.txt for updated bindings and controller setup. The combined program is GPLv3 with MPL file notices retained. Media credits are in CREDITS.txt.

## Play in four moves

1. Start with the volume low. Open **BR34KSPAM** and press **Start** in Live.
2. Hold **R2** and tap **↑ / ↓** to browse breaks or **← / →** for tempo. Release **R2**.
3. Tap **Select** for Chop. Tap **L1**, then hold **A** for slice 1. Keep **A** down and tap **L2** to jump to slice 5.
4. Release **A**. Push the right stick right for a roll, then let it spring back to hear the beat again.

Use **Menu → Save** to keep the session. Exit to NextUI before putting the Brick to sleep.

## Make a track

The linked tutorials show v0.3.0. Use the included v0.3.17 guide for current controls.

| Guide | What you’ll do |
| --- | --- |
| [Your first break](docs/first-break.md) | Read the waveform, jump between banks and play a fill. |
| [Build a Kitchen Sink loop](docs/kitchen-loop.md) | Layer Tine Rasp over drums, pitch one cut down and write a four-hit pattern. |
| [Controller reference](docs/controls.md) | Find all 16 pads, both stick maps, recording controls and the four 8-bit voices. |
| [WAVs, saves and troubleshooting](docs/samples.md) | Add your own clips, keep projects linked and recover a quiet lane. |

The **131 sounds** include 45 recorded drum breaks, 20 Kitchen Sink loops, 16 kitchen Foley hits, 29 Metal Guitar clips and 21 Industrial clips. Add 8-bit leads, chords, pads and noise, then arrange patterns into a song.

## Pick one install

| Download | Where it goes |
| --- | --- |
| [BR34KSPAM-0.3.17-NextUI.zip](https://github.com/cybrcafe/br34kspam/releases/download/v0.3.17/BR34KSPAM-0.3.17-NextUI.zip) | Manual install with a **Synths** shortcut. Read `INSTALL.txt` first and keep any existing SYNTH dispatcher. |
| [BR34KSPAM.pak.zip](https://github.com/cybrcafe/br34kspam/releases/download/v0.3.17/BR34KSPAM.pak.zip) | **Tools** only. Extract the contents into `Tools/tg5040/BR34KSPAM.pak/` on a backed-up card. |

Follow the [installation guide](docs/install.md) for exact paths and updates. This edition shares the v0.3.16 save folder. Keep older projects with their matching bank.

[Release notes](https://github.com/cybrcafe/br34kspam/releases/tag/v0.3.17) · [Application source and licenses](https://github.com/cybrcafe/br34kspam/releases/download/v0.3.17/BR34KSPAM-0.3.17-source.zip) · [SHA256SUMS.txt](https://github.com/cybrcafe/br34kspam/releases/download/v0.3.17/SHA256SUMS.txt)

Built on LOAF BREAKER and CHOPPAH. Drum recordings include Spencer Tweedy’s Drumprints. See `CREDITS.txt` and `Sounds/Drum-Loops.tsv` in the Pak for contributors, recording details, edits and licenses.

## A note about the guitar samples

The guitar samples in BR34KSPAM are AI-generated placeholders I made locally on my own GPU. I’m working on replacing them with real recordings. I can’t just chop up songs I love and ship them with the app without permission, so I used placeholders for now.

If you play guitar and want to contribute, send me something you recorded and can give me permission to include in BR34KSPAM. Chugs, riffs, weird noises, whatever you think would be fun to chop up. I’d love to hear it and credit you if I use it.

I’d like to get all the AI-generated samples out of the app if I can. I made BR34KSPAM for humans to do human things.

<details>
<summary>Verify the downloads</summary>

Run `sha256sum -c SHA256SUMS.txt` beside the three release archives, or check the digest for the archive you chose.

```
b5d09a0d06f49c7a79d3dfea544a18ab51c9bef5e3ba4e22a76002ae1c481451  BR34KSPAM-0.3.17-NextUI.zip
1e062b4d20886ed010bbf2e13f46ee73ed701e380026a7331baa4aa15483f7e2  BR34KSPAM-0.3.17-source.zip
2e2f9282163b45926c9f69fcdced2dcadc2ced055762ac7a36a7bb7285c34451  BR34KSPAM.pak.zip
```

</details>
