# BR34KSPAM

**A two-lane sampler and sequencer for TrimUI Brick Pro · NextUI tg5040 · Cyber-Café**

[**Download v0.3.25**](https://github.com/cybrcafe/br34kspam/releases/download/v0.3.25/BR34KSPAM-0.3.25-NextUI.zip) · [Install on your card](docs/install.md) · [Play your first break](docs/first-break.md) · [Controls](docs/controls.md)

Keep a drum break running under one thumb. Hold a slice and hit a shoulder to jump across the waveform. Use the other lane to cut up a guitar riff, stretch a loop across two bars or turn a fork scraping a bowl into a backbeat.

![BR34KSPAM Live in the Oxide skin, playing Ratchet 175 at 170 BPM with slices 1 through 4 on the pads](docs/images/live.webp)

## Build a song

Stop playback, disarm recording and press **Menu → R4**. Start with **Full Set**. Choose **Blast Beat**, use **L2** to hear the section and **B** to stop it. Pick **Breakdown** and turn Density down to 2 for a sparse answer.

- **L3** switches Form and Parts. Set a break, kit, sample and 8-bit part for each section. On **Sample**, press **R2** to try a different clip with the same hits. On **Hit Style**, it changes the rhythm instead.
- In Parts, click **R3** for Song Key. Set a key and scale, then use **X** to generate four chords. On a chord, **Y** locks it. On Harmony, **Y** cycles tuning for all samples. An uncertain **AUTO ?** leaves the clip at its original pitch. You can assign the root manually.
- Use **Start** to hear the draft, **B** to stop, then **A** to review before you write the track. Save a named copy in Songs.

New to the Brick? **Menu → R3** opens **FIRST BLOOD**, a five-step practice session. Tap **Select** for your short mode list. Hold it for all 12, then press **Y** to pin or unpin a mode.

## Melody Bank

Hold **Select**, choose **10 8-BIT**, then press **R4 → R1**. Turn on **Lead** with **A** if it’s off. Press **Start** and use **← / →** to pick a field and **↑ / ↓** to change it.

- **GEN + ARP** keeps your original generator, chords and bounce settings, including Pin Rush.
- **HOOKS** gives each of nine genres a four-bar phrase. Try **Call / Answer**, **Cutback** or **High Reply**. Go back with **R4** and tap **X** for a new seed.
- **MIDI FILE** plays your melody with its original notes, velocities, rests and durations against the project tempo and swing. Transpose starts at zero. The arp and scale correction stay out of the way.

Put your own `.mid` files in `.userdata/tg5040/br34kspam-recorded/melodies/` and reopen the app. Use one monophonic track, 4/4, 2–8 bars, PPQ timing and up to 92 notes. Keep names short and distinct. The browser accepts up to 64 files, 64 KiB each. See `CONTROLS.txt` for the full limits.

## Songs on the Brick

Stop playback, disarm recording and press **Menu → Y**. Choose **Save As** to name a local copy. In **Load**, scroll with ↑ / ↓ or page with L1 / R1. A opens the selection and B backs out. Keep your WAVs in place because songs reference them.

To move a song between cards with this 304-sound edition, choose **Save As → Export Pack** in Songs. Copy `pack-NAME.bsp` between the cards’ `.userdata/tg5040/br34kspam-recorded/session-v0325-304/` folders. On the other Brick choose **Import Pack → Load**. The pack carries your active MIDI phrase and, when used, the original personal Sample WAV, including its metadata. The WAV limit is 16 seconds and 16 MiB. Only import packs you trust and share audio you have permission to distribute. Keep linked WAVs in place. Existing names are protected.

Click **L3** in Live to browse sounds. **A** previews, **X** stars a sound and **L4** loads Drums. **R4** loads Sample. In Arranged, click **R3** to filter Dry, Metallic or New Dry. In **8-Bit**, press **R4** for arpeggios and chords. Page to **Space** for delay and reverb.

Back up your Pak and user data before upgrading. First launch copies the 0.3.16/17 local songs, linked WAVs, favorites, MIDI settings and resume into a new profile. Without that profile, it can copy the 0.3.0 resume. Keep files in the shared samples and melodies folders in place. Import older 131-sound packs in 0.3.17 before the first launch of 0.3.25. See the included CONTROLS.txt and MIDI.txt for updated bindings and controller setup. The combined program is GPLv3 with MPL file notices retained. Media credits are in CREDITS.txt.

## Play in four moves

1. Start with the volume low. Open **BR34KSPAM** and press **Start** in Live.
2. Hold **R2** and tap **↑ / ↓** to browse breaks or **← / →** for tempo. Release **R2**.
3. Tap **Select** for Chop. Tap **L1**, then hold **A** for slice 1. Keep **A** down and tap **L2** to jump to slice 5.
4. Release **A**. Push the right stick right for a roll, then let it spring back to hear the beat again.

Use **Menu → Save** to keep the session. Exit to NextUI before putting the Brick to sleep.

## Make a track

The linked tutorials show v0.3.0. Use the included v0.3.25 guide for current controls.

| Guide | What you’ll do |
| --- | --- |
| [Your first break](docs/first-break.md) | Read the waveform, jump between banks and play a fill. |
| [Build a Kitchen Sink loop](docs/kitchen-loop.md) | Layer Tine Rasp over drums, pitch one cut down and write a four-hit pattern. |
| [Controller reference](docs/controls.md) | Find all 16 pads, both stick maps, recording controls and the four 8-bit voices. |
| [WAVs, saves and troubleshooting](docs/samples.md) | Add your own clips, keep projects linked and recover a quiet lane. |

The **304 sounds** include 45 recorded drum breaks, 113 Arranged breaks, 48 Breakdowns (32 hardcore and 16 trap), 12 Dubstep loops, 20 Kitchen Sink loops, 16 kitchen Foley hits, 29 Metal Guitar clips and 21 Industrial clips. Each install includes the full bank. See `Sounds/Bank.tsv` for names, slots and checksums.

## Pick one install

| Download | Where it goes |
| --- | --- |
| [BR34KSPAM-0.3.25-NextUI.zip](https://github.com/cybrcafe/br34kspam/releases/download/v0.3.25/BR34KSPAM-0.3.25-NextUI.zip) | Manual install with a **Synths** shortcut. Read `INSTALL.txt` first and keep any existing SYNTH dispatcher. |
| [BR34KSPAM.pak.zip](https://github.com/cybrcafe/br34kspam/releases/download/v0.3.25/BR34KSPAM.pak.zip) | **Tools** only. Extract the contents into `Tools/tg5040/BR34KSPAM.pak/` on a backed-up card. |

Follow the [installation guide](docs/install.md) for exact paths and updates. Both installs use the same new save folder. Earlier profiles stay on the card.

[Release notes](https://github.com/cybrcafe/br34kspam/releases/tag/v0.3.25) · [Application source and licenses](https://github.com/cybrcafe/br34kspam/releases/download/v0.3.25/BR34KSPAM-0.3.25-source.zip) · [SHA256SUMS.txt](https://github.com/cybrcafe/br34kspam/releases/download/v0.3.25/SHA256SUMS.txt)

Built on LOAF BREAKER and CHOPPAH. Drum recordings include Spencer Tweedy’s Drumprints. See `CREDITS.txt` and `Sounds/Drum-Loops.tsv` in the Pak for contributors, recording details, edits and licenses.

## A note about the guitar samples

The guitar samples in BR34KSPAM are AI-generated placeholders I made locally on my own GPU. I’m working on replacing them with real recordings. I can’t just chop up songs I love and ship them with the app without permission, so I used placeholders for now.

If you play guitar and want to contribute, send me something you recorded and can give me permission to include in BR34KSPAM. Chugs, riffs, weird noises, whatever you think would be fun to chop up. I’d love to hear it and credit you if I use it.

I’d like to get all the AI-generated samples out of the app if I can. I made BR34KSPAM for humans to do human things.

<details>
<summary>Verify the downloads</summary>

Run `sha256sum -c SHA256SUMS.txt` beside the three release archives, or check the digest for the archive you chose.

```
399e3b72d7c2b8e0821ec4100029986c4d838c53d6d09693d20fda08bb811923  BR34KSPAM-0.3.25-NextUI.zip
ec19efb8a97b19dc52e7d46e9cf0098a811f5958a701b3c89807d0149c97abd4  BR34KSPAM-0.3.25-source.zip
e24df491d9d944e97190fa60427f09b8d3e3b043583ef325ecfc4eac2ee16aa6  BR34KSPAM.pak.zip
```

</details>
