# BR34KSPAM

**A two-lane sampler and sequencer for TrimUI Brick Pro · NextUI tg5040 · Cyber-Café**

[**Download v0.3.32**](https://github.com/cybrcafe/br34kspam/releases/download/v0.3.32/BR34KSPAM-0.3.32-NextUI.zip) · [Install on your card](docs/install.md) · [Play your first break](docs/first-break.md) · [Controls](docs/controls.md)

Keep a drum break running under one thumb. Hold a slice and hit a shoulder to jump across the waveform. Use the other lane to cut up a guitar riff, stretch a loop across two bars or turn a fork scraping a bowl into a backbeat.

![BR34KSPAM Live in the Oxide skin, playing Ratchet 175 at 170 BPM with slices 1 through 4 on the pads](docs/images/live.webp)

## Make a pattern variation

Stop playback and disarm recording. In **Live** or **Pattern**, choose **Menu → Patterns**. Press **A** to copy, move **Right** to an empty slot, then press **A** to paste. Empty slots start silent. **Cut** and **Delete** keep the slot numbering intact. Back up songs before updating. Use 0.3.32 or later to reopen newly saved songs and packs.

On the copy, turn up **Chaos** or change **Split**. Switch back to hear the original. Generator, Chaos, Shred, Split and Break Seq now follow each pattern. In **Menu → Patterns**, press **X** for **Parts**, then **A** to toggle Break, Sample, Drum Kit or 8-Bit without erasing notes.

## Build a song by genre

Stop playback and disarm recording. Hold **Select**, choose **04 Song**, press **A**, then click **R3** for Builder. **L1 / R1** chooses the genre. Press **X** for a new draft, **Start** to listen and **B** to stop.

Try **Jungle** for rolling chops, then **Splittercore** for a 282–300 BPM rush. Each genre has its own section order, rhythms, tempo range and 8-bit part. A shared melody and chord progression tie the sections together.

![Song Builder in BR34KSPAM with a 300 BPM Splittercore draft, a blast beat, a sparse breakdown and a final drop](docs/images/builder-028.png)

- **On Genre**, **Y** locks the 8-bit sound and **R2** locks the tempo. **L2** brings in your current sound and tempo and locks both. Release either lock before pressing **X** to change just that part.
- **Press Down** to enter the sections. **L2** auditions one row, **R2** rerolls it and **Y** protects it. Lower the breakdown’s Density to give it space after a blast beat.
- **L3** switches Form and Parts. In Parts, select Sample and press **R2** to try another clip with the same hits. **R3** opens Song Key. Generate four chords with **X** and use **Y** on Harmony to tune samples. **AUTO ?** leaves an uncertain pitch alone.
- Press **A** to review the destination and **A** again to write. Use **Menu → Y → Save As** to keep a named copy.

## Play the 8-bit sounds on their own

In **10 8-Bit → Mood**, use **Up / Down** to move through nine classic moods and ten Builder genres. Each new mood has three sounds. Try **L1 / R1** to change sound, **X** to reseed the phrase and **Y** to lock it. The tempo stays put. If a MIDI file or Hook is playing, choose **GEN + ARP** on the Melody page first.

**12 Settings → Groove → 8-Bit Mix** applies to all songs on this device. **Balanced** brings the lead and chords forward and restores the upper range of their faders. Choose **Forward** for a little more or **Original** for the previous mix.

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

Back up your Pak and user data before upgrading. Updating from 0.3.25 reuses the same profile, including your local songs and settings. If you’re moving from a 131-sound release, see [the upgrade instructions](docs/install.md) before launching. See the included CONTROLS.txt and MIDI.txt for updated bindings and controller setup. The combined program is GPLv3 with MPL file notices retained. Media credits are in CREDITS.txt.

## Play in four moves

1. Start with the volume low. Open **BR34KSPAM** and press **Start** in Live.
2. Hold **R2** and tap **↑ / ↓** to browse breaks or **← / →** for tempo. Release **R2**.
3. Tap **Select** for Chop. Tap **L1**, then hold **A** for slice 1. Keep **A** down and tap **L2** to jump to slice 5.
4. Release **A**. Push the right stick right for a roll, then let it spring back to hear the beat again.

Use **Menu → Save** to keep the session. Exit to NextUI before putting the Brick to sleep.

## Make a track

The linked tutorials show v0.3.0. Use the included v0.3.32 guide for current controls.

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
| [BR34KSPAM-0.3.32-NextUI.zip](https://github.com/cybrcafe/br34kspam/releases/download/v0.3.32/BR34KSPAM-0.3.32-NextUI.zip) | Manual install with a **Synths** shortcut. Read `INSTALL.txt` first and keep any existing SYNTH dispatcher. |
| [BR34KSPAM.pak.zip](https://github.com/cybrcafe/br34kspam/releases/download/v0.3.32/BR34KSPAM.pak.zip) | **Tools** only. Extract the contents into `Tools/tg5040/BR34KSPAM.pak/` on a backed-up card. |

Follow the [installation guide](docs/install.md) for exact paths and updates. Both installs share the same save folder. Earlier profiles stay on the card.

[Release notes](https://github.com/cybrcafe/br34kspam/releases/tag/v0.3.32) · [Application source and licenses](https://github.com/cybrcafe/br34kspam/releases/download/v0.3.32/BR34KSPAM-0.3.32-source.zip) · [SHA256SUMS.txt](https://github.com/cybrcafe/br34kspam/releases/download/v0.3.32/SHA256SUMS.txt)

Built on LOAF BREAKER and CHOPPAH. Drum recordings include Spencer Tweedy’s Drumprints. See `CREDITS.txt` and `Sounds/Drum-Loops.tsv` in the Pak for contributors, recording details, edits and licenses.

## A note about the guitar samples

The guitar samples in BR34KSPAM are AI-generated placeholders I made locally on my own GPU. I’m working on replacing them with real recordings. I can’t just chop up songs I love and ship them with the app without permission, so I used placeholders for now.

If you play guitar and want to contribute, send me something you recorded and can give me permission to include in BR34KSPAM. Chugs, riffs, weird noises, whatever you think would be fun to chop up. I’d love to hear it and credit you if I use it.

I’d like to get all the AI-generated samples out of the app if I can. I made BR34KSPAM for humans to do human things.

<details>
<summary>Verify the downloads</summary>

Run `sha256sum -c SHA256SUMS.txt` beside the three release archives, or check the digest for the archive you chose.

```
04aef8e902d17fc21439e3f72c79f84a9d7b2293d005deda88adc02b12cdddb0  BR34KSPAM-0.3.32-NextUI.zip
7a846f7537f4d4e66fd5603e32343e73ac2579638a883aa0777156b8540e52b2  BR34KSPAM-0.3.32-source.zip
a01551bde0c0914c83aab0eaf578db6277b69007cd711e1a1bb721fafa96348f  BR34KSPAM.pak.zip
```

</details>
