# Signal Chain manual

A guitar rig for Akai MPC standalone hardware (built for the MPC Live III), by Asinine Audio: Neural Amp Modeler amp and pedal captures, cab IRs, drives, modulation, pitch, synths, delays and reverbs in a 2 x 16 grid with a parallel row, six scenes per preset, edited from a chain screen.

## Setting it up on the MPC

1. Requirements: **MPC OS 3.10.1 or later**, and on the device **Preferences → Enhancements (Beta) → Enable Enhancements** and **External Plugin Support** both on.
2. Copy `Asinine Audio - VST - Signal Chain` into a folder named `VST2 Plugins` at the top of a USB drive, SD card or the internal drive. Restart the MPC.
3. Make an **audio track** with your guitar input and **monitoring on**, then add **Signal Chain** as an insert effect.
4. Add amp captures and cab IRs: download them on the TONE3000 page, or copy `.nam` captures into `Signal Chain Library/models/` and cab IRs (`.wav`) into `Signal Chain Library/irs/` (below). New files show up within a couple of seconds.

## Your captures and IRs: the Signal Chain Library folder

The plugin creates a folder called **`Signal Chain Library`** at the top of the drive it's installed on (next to `VST2 Plugins`), with `models/` (`.nam` captures), `irs/` (`.wav` cab IRs) and `tone3000/` (sign-in data) inside. Put your own files there (up to two levels of sub-folders, e.g. `models/Amp/My Pack/x.nam`). TONE3000 downloads land there too, sorted by gear into `models/Amp`, `models/Amp+Cab`, `models/Pedal` or `models/Other`. A `presets/` folder holds your saved presets. Updating the plugin replaces its own folder, but never touches the library. Files inside the plugin's `Content/` folder still show up as well; their names don't start with "Library/".

## TONE3000 page

Browse TONE3000 captures (Trending, Newest, Most downloaded, your Favorites), filter by size (**MPC SIZE** = A2 Lite/Feather/Nano, the ones that run well on the MPC), gear type and make, pick a result and press **DOWNLOAD + LOAD**. The capture downloads into the library and loads straight into the selected Amp block (or the first Amp in the chain), so you can try it right away. Many TONE3000 tones are packs of several captures (gain steps, channels, with and without cab); every capture in the pack is downloaded into its own folder, the first one is loaded, and the amp list shows them as "Pack / Capture". The capture goes into the preset you started the download in; if you change preset while it downloads, it is not loaded (pick it from the Amp list). Tip: touch a result row before turning the big knob. With no row touched, the MPC uses the knob to change presets. Downloads are sorted into a gear folder (Amp, Amp+Cab, Pedal, Other) from the tone's gear type, or from the GEAR filter when the tone doesn't say.

Each result row shows the whole title (on two lines when it is longer than the 31 characters the MPC allows in one text), who uploaded it (a verified creator's display name, otherwise their username), and how many captures it has and how often it has been downloaded.

**Your own TONE3000 key (one-time, 1.20.3).** Signal Chain has no TONE3000 key built in: everyone uses the free key of their own TONE3000 account. Until one is added, the TONE3000 page says `Set up TONE3000: open http://<MPC IP>:8090`, and that page shows these steps too.
1. Sign in at tone3000.com (a free account is fine), open your account **settings** and copy your **Publishable Key** (it starts with `t3k_pub_`). If you list redirect URIs there, add `http://localhost:8090/callback`. Never use the **Secret Key**: it isn't needed and must not be put on a device.
2. On the drive Signal Chain is installed on, make a text file `Signal Chain Library/tone3000/config.json` containing `{"client_id": "t3k_pub_..."}` with your key in place of `t3k_pub_...` (the `tone3000` folder is there once the plugin has run). Save it as plain text, named exactly `config.json`, not `config.json.txt` (Mac TextEdit: **Format → Make Plain Text** first).
3. Open `http://<MPC IP>:8090` on a phone or computer on the same network and reload it: it now offers **Sign in with Tone3000**. No restart is needed.

The redirect URL is `http://localhost:8090/callback`, because TONE3000 only allows plain-http redirects to localhost. Your key and sign-in stay on your MPC. TONE3000's API terms apply to your key (tone3000.com/api/terms).

One-time sign-in:
1. Open the TONE3000 page. It shows `Sign in on your phone: http://<MPC IP>:8090`. Open that on a phone or computer on the same Wi-Fi and tap **Sign in with Tone3000**.
2. Tap **Open Tone3000 sign-in**. It opens in a new tab. Sign in there.
3. That tab then shows "can't connect". That's expected. Copy the whole address from its address bar (`http://localhost:8090/callback?code=...`).
4. Go back to the first tab, paste it, and tap **Finish sign-in**. The plugin page switches to "Signed in". You only do this once; the plugin keeps you signed in.


The sign-in and download code is adapted from jacob-sabella/mpc-vst-nam (MIT).

## The CHAIN page

- **Top**: the chain. Row A runs left to right. Row B splits off after a column (SPLIT) and joins back (MERGE), so blocks there run in parallel with row A. In the default rig the delay is on row A and the reverb on row B, so the delay repeats aren't smeared by the reverb. Tap a block to select it. A dimmed block is bypassed.
- **16 blocks per row** (1.16.0): each row is A1 ... A16 and B1 ... B16, shown 8 columns at a time. The big arrow at the end of the rows turns the page (**9 - 16** on the right of page 1, **1-8** on the left of page 2), and so do the **1 - 8 / 9 - 16** chips at the top right. Both rows turn together, so B12 always sits under A12. IN is on page 1 and OUT on page 2. The page follows the selected block: moving a block past A8, Insert, or selecting from the computer shows its page; the arrows turn pages without changing the selection. A row B lane that crosses the page edge runs off the right of page 1 and in from the left of page 2. Empty slots use no CPU. Projects and presets from before 1.16 open as they were, with blocks 9-16 empty.
- **Bottom**: the selected block. The model box picks the capture, IR or algorithm. The buttons are: power (bypass), move left, move right, **insert** (1.5.1), move to the other row, and remove. **Insert** opens an empty slot just right of the selected block and shifts the blocks after it one place right (up to the first empty slot), then selects the new slot so you can pick a block. With Row B In Series it shifts along the whole line, so A16 moves on to B1. Insert and Move work across the page edge (A8 to A9). If there's no empty slot to the right, nothing moves and the SETUP page message says why. Moving or inserting keeps each block's settings in every scene, and footswitch / expression targets follow their block. An empty slot shows a picker of block types.
- **Q-Links 1–8** always control the selected block's eight knobs.
- **Scenes 1–6** (the bar in the middle): each scene stores every block's on/off, model and knobs. The block layout and the amp/cab files are shared by all scenes. Edits go into the current scene. A scene you haven't used yet starts as a copy of the one you're on. The Scene control can be mapped to MIDI on the MPC.
- **Smooth scene changes**: knobs glide to the new scene's values over **Scene Morph** (SETUP page, 10 ms to 2 s, default 80 ms), blocks switching on or off fade over the same time, and a different capture, IR, Drive or Compressor model crossfades from the old block to the new one, each playing with its own scene's knobs (1.16.1: the new one never starts with the old one's Input or Drive). When the scene also turns pedals on or off, those wait until the old amp has faded out, so it never hears the new scene's pedals (1.16.6), and a pedal or amp switched back on starts clean (1.16.5) (capture/IR crossfades stop at 500 ms: two amps at once is heavy on the MPC). Short times keep switches tight; long ones morph between the sounds.
- **Trails**: delay and reverb never restart on a scene change. Switched off, they stop taking in new guitar and their echoes ring out.
- **Row B** is a full second row. The signal splits off before the first block you've placed on row B and merges back after the last one. Switching blocks on or off (by hand or by a scene) doesn't move those points: a switched-off row B block just passes its input through. With every row B block off, row B fades away so it doesn't double the dry sound.
- **Row B In Series** (1.5.0, SETUP page, Q-Link 15): row B continues after A16 instead of running in parallel, so you get **32 blocks in one line** (A1 ... A16, then B1 ... B16; 1.16.0). On page 2 the cable runs from A16 back along the rows ("ON TO B1"), page 1 shows row B coming in ("AFTER A16"), and OUT moves to the end of row B on page 2. Switching fades the sound out and back in (12 ms), so it doesn't click. It's saved with the preset (not per scene). In series the Row A / Row B Level and Pan knobs do nothing. A reverb on row B that was set to 100 % wet for parallel use makes the whole sound wet in series: turn its Mix down.
- **Copy scene**: tap **COPY** on the scene bar to copy the scene you're on (every block's on/off, model, knobs, capture and IR, and its Scene Volume) into another scene. Tap as many scenes as you like (each shows COPIED), or **All other scenes** (tap twice), then DONE. The scene you're playing doesn't change, and scene names stay as they are. Dial in one scene, copy it everywhere, then just switch blocks on and off per scene. Tap SAVE on the SETUP page to keep it in the preset.
- **Copy one block** (1.19.0): select the block, tap **COPY**, then **ONLY** and its name at the top (e.g. ONLY A10 REVERB), and tap the scenes it should go to. They get its model, knobs, capture and IRs. Its on/off stays as it is in each scene (a scene where the block is off says OFF THERE), and so does every other block. COPY always opens on WHOLE SCENE.
- **Scene names**: tap **RENAME** at the end of the scene bar to pick a name for the current scene (turn the big knob or tap a name; push the knob or DONE to finish). Any name can be typed on a phone (below). Names are saved with the preset.
- **Model list**: double-tap a block, push the big knob on it, or tap the model name. Turn the knob or tap a row to pick. On an Amp the list has **ALL / AMP / AMP+CAB** filters and each capture shows its gear tag (from its Library folder, else the gear type stored in the `.nam` file; captures with neither show only under ALL). On Amp and Cab lists **DELETE** (tap twice) removes the highlighted file from the Signal Chain Library; files that ship inside the plugin can't be deleted.
- **SETUP page**: input gain, input channel (L+R, Left, Right), volume, Scene Morph, row levels and pans (Q-Links 1-8), **Scene Volume** 1-6 (Q-Links 9-14), **Row B** Parallel / In Series (Q-Link 15), and the preset bar.
- **Scene Volume**: each scene's own output level, -24 to +12 dB (0 dB at noon), so a lead scene can be louder or a verse quieter without touching the amp. Saved with the preset; a scene change glides to the new level over the Scene Morph time. It sits at the very end of the chain, after the delays and reverbs, so trails follow it too. COPY takes the scene's volume along.

## Presets

The MPC's preset list (and the big knob on it) holds 32 slots: 1–3 are the factory rigs, 4–32 start empty. You can put them in any order (1.18.0, below).

**The MPC's floppy icon saves the preset.** Tap it and your current rig goes into the preset slot you're on, so the preset list and the big knob bring it back. Saving the MPC project does the same (the MPC asks the plugin for its state both times, and the plugin can't tell them apart). If the MPC's save dialog renames the preset, the slot takes that name. The MPC also keeps its own `.xpl` copy, which its folder icon opens. Turning the big knob to another preset doesn't save your tweaks (1.20.2): the MPC asks for the state then too, so the plugin waits 0.4 s and drops it when a preset change or load follows. A new Signal Chain never saves its built-in rig into preset 1 (1.20.1).

On the SETUP page:
- **SAVE** stores the whole rig (blocks, captures, knobs, scenes and their names) in the current slot. Picking that preset later brings back your version.
- **SAVE NEW** stores it in the first empty slot (named "User NN").
- **RENAME** picks a name from a list and saves. To type any name, use the preset manager (below).
- **RESET** (factory slots) goes back to the factory version; **CLEAR** (user slots) empties the slot. Both need two taps.

**The preset manager** (1.18.0): open `http://<MPC IP>:8090/presets` on a phone or computer on the same network. Every change is saved right away.
- **Order**: drag a preset by its handle (or focus the handle and use the up and down arrow keys, or **Move to...**). The preset numbers follow, and so do the footswitch preset banks. **Close the gaps** moves the empty places to the end.
- Tap a preset to see its blocks, captures and scene names, and to **rename**, **load**, **duplicate** or **delete** it. Renaming and moving don't touch the sound, and don't load the preset.
- **Deleted presets** can be put back: Undo right after, or later from **Recently deleted** (the last 40). An MPC project that used a deleted preset still opens with its own sound; the SETUP page then says it isn't in the preset list, and saving the project doesn't write a preset. **SAVE** puts it in a free place.
- **MPC projects follow their preset.** A project remembers which preset it was on, not only its number, so it finds it after you change the order. That works for projects saved before 1.18.0 too.
- **Scene names** of the loaded preset are at the bottom. Saving them saves the preset as it sounds on the MPC now.
- **Signal Chain on more than one track**: they share the preset list. The page follows the one you last used on the MPC, and shows the others to pick from. (Before 1.18.0 the page always talked to the one opened last.)

Anyone on your network can open this page, and it needs no key. Only presets and scene names can be changed from it.

**Changing preset**: the guitar fades out (10 ms), the delays and reverbs that are ringing move to a tails bus and ring out on their own, the new preset loads, and the guitar fades back in once its blocks are built (usually a few tens of ms; longer when a new capture has to load). So there is a short gap, with the old echoes carrying over it.

Presets are files in `Signal Chain Library/presets` (`01.scp` ... `32.scp`), so plugin updates keep them. A file keeps its number when you move the preset; `order.txt` says which file is in which place. Deleted ones are in `trash/`. Unsaved edits are lost when you pick another preset. Projects still store the rig exactly as you left it.

**Changing amp captures between scenes**: when the plugin has room for two captures at once, the old amp crossfades into the new one over the Scene Morph time. A2 **Full** captures are heavy on the MPC, and two of them at once overran the audio and crackled, so when there isn't room the old amp fades out quickly and the new one swells in over the morph time instead. Only one capture runs at any moment. The plugin measures its own load to decide. Amps on **Lite** usually crossfade.

For troubleshooting, `http://<MPC IP>:8090/log` shows the plugin's recent audio load and how many amp changes crossfaded or dipped, then lists the last things the MPC asked the plugin to do (preset picks, state saves and loads, renames).

**Level knobs**: every level and volume knob (Volume, Row A / B Level, and the block levels) sits at 12 o'clock at 0 dB. Left of noon turns it down, right of noon boosts. Presets and projects saved before version 1.2.0 play at the same levels; only the knob positions moved.

## Footswitches (MIDI)

Effect plugins get no MIDI on the MPC, so footswitches reach Signal Chain through the MPC's **MIDI Learn**:
Main Menu > MIDI Learn, select a Signal Chain parameter, tap **LEARN**, press the switch. The MPC saves the
mappings with the project. Give every switch its own CC number (the DATA column on the MIDI Learn page is
the CC number).

| Parameter | What a press does |
|---|---|
| Scene 1 ... Scene 6 | Goes to that scene |
| Scene - / Scene + | Steps through the scenes (6 wraps round to 1) |
| Preset - / Preset + | Loads the previous / next saved preset (empty slots are skipped) |
| Bank - / Bank + | Moves to the next bank that holds a saved preset. With Bank Change = Loads Preset it loads that bank's first preset; with Waits it shows the bank and waits for a Bank Preset press |
| Bank Preset 1 ... 6 | Loads preset 1-6 of the current (or waiting) bank |
| Tap Tempo | Sets the tempo for synced delays (Delay Sync not Off). The tapped tempo stays until USE MPC TEMPO on the CONTROLS page |
| Stomp 1 ... 8 | Turns the block picked on the CONTROLS page on or off |
| Expression 1 / 2 | Moves the knob picked on the CONTROLS page, from its Heel to its Toe position |

The **Scene** parameter still works too: one CC whose value picks the scene (0, 25, 51, 76, 102, 127).

**Switch Type** (CONTROLS page) must match the controller. **Momentary**: the switch sends 127 when pressed and 0 when
released, and the press is what counts. **Latching**: each press sends the other value, and every new value counts.

**The CONTROLS page** (fourth tab; Q-Links 1-16 follow it):
- STOMP 1-8: which block each Stomp switch turns on and off. Saved with the preset, so Stomp 1 can be the drive in one preset and the delay in another.
- EXP 1 / EXP 2: TARGET (Volume or a block), KNOB (which of its knobs), HEEL and TOE (the knob's position with the pedal back and forward). Saved with the preset. A scene change or preset load keeps the pedal's position.
- CAL EXP 1 / CAL EXP 2 (1.17.0): calibrate a pedal, for controllers that can't (many foot controllers send whatever the pedal gives, often not the full 0-127, and a volume pedal on an insert cable can do most of its change in the first bit of travel). Tap CAL, then tap again with the pedal at the heel, halfway and at the toe; the button's label says which comes next. The lowest and highest values seen become the pedal's 0 % and 100 % (a little jitter at each end still reaches them), and the halfway point sets a curve so halfway on the pedal is halfway on the knob. A reversed pedal works too. Global (it belongs to the pedal), kept in `footswitch.txt`; recalibrate any time. If the pedal hardly moved, nothing changes; a calibration left unfinished for a minute is cancelled.
- SWITCHES, BANK SIZE (2-6 presets), BANK CHANGE: global, kept in `Signal Chain Library/footswitch.txt`.
- The current tempo (tapped or the MPC's) and bank, and what the last switch did.

Footswitch and pedal positions are not saved in presets or projects. Presses are ignored for the first 3 seconds
after the plugin opens, while the MPC restores the project. The plugin can't send MIDI, so a controller's LEDs
have to be set up on the controller itself. `http://<MPC IP>:8090/log` lists each press.

## Remote control from a computer (1.15.0)

Signal Chain answers on the MPC's network at `http://<MPC IP>:8090/api`, so Claude (or a script) can build rigs,
scenes and presets while you play:

- `GET /api/state`: the rig as it plays now, what every scene stores, scene names and volumes, the settings.
- `GET /api/catalog`: block types with their models and knobs, your captures and IRs, the settings.
- `GET /api/presets` (1.18.0): the preset list with each preset's blocks and scene names, and the recently deleted ones.
- `POST /api/do`: command lines, one per line (`type A2 Drive`, `knob A2 Drive 60`, `scene 2`, `preset-new Crunch`...).
  Slots are A1 ... A16 and B1 ... B16 (1.16.0).
  `help` lists them; `Extras/remote_mcp.py` in the download documents each one.

With Signal Chain on several tracks, all of these mean the one last used on the MPC; `?inst=<id>` picks another
(`/api/state` lists them under `instances`; 1.18.0).

Changes need the **remote key**, sent in an `X-SC-Key` header. The key is made the first time the plugin runs and is
kept in `Signal Chain Library/remote/key.txt`. A request with a wrong or missing key makes the SETUP page show
"Remote control key: XXXX-XXXX" for a minute. Reading the state and catalog needs no key. Every page (state, catalog, presets, log, the phone pages) answers only when it's opened by the MPC's IP address or a `.local` name (1.20.4), so a web site can't read them by pointing its own domain at the MPC (DNS rebinding); it gets "Open this page by the MPC's address". The TONE3000 Sign out link carries a token, so a link on another site can't sign the MPC out. The replies carry no CORS
headers, so a web page from elsewhere can't read them (or the key).

`Extras/remote_mcp.py` (in the download; run it with `--host <MPC IP>`) is an MCP server (standard-library Python) that gives Claude five tools: `get_rig`,
`get_catalog`, `get_presets`, `run_commands` and `pair`. Commands run on the plugin's worker thread, just like a tap on the screen,
never on the audio thread. The MPC's own MIDI Learn mappings, projects and tracks can't be reached this way; only
Signal Chain's own settings can.

## Blocks

| Block | Models | Knobs |
|---|---|---|
| Gate | Smart Gate | Threshold, Hysteresis, Attack, Hold, Release |
| Amp | any `.nam` file | Input, Output, Quality (Lite/Full), Calibrate, Bass, Mid, Treble, Presence |
| Cab | any `.wav` IR (first 170 ms), plus an optional IR 2 | Low Cut, High Cut, Level, Mix, Blend, Width, Align (and the IR 2 card) |
| Delay | Digital, Tape, Ping-Pong, Dual, Analog, Dark Analog, Reverse, Ducking | Time, Feedback, Mix, Tone, Low Cut, Mod, Sync (off or 1/2 ... 1/16 of the MPC tempo), Spread (some models rename knobs: see below) |
| Reverb | Hall, Room, Plate, Bloom, Abyss, Pitch Swell, Shimmer, Sub Shimmer, Spring | Decay, Mix, Pre-delay, Size, High Cut, Low Cut, Mod, Diffusion (some models rename knobs: see below) |
| Compressor | Opto, VCA, FET | Sustain, Attack, Release, Blend, Tone, Level |
| EQ | Parametric | Low Cut, Bass, Low Mid, Mid Freq, Mid, Treble, High Cut, Level |
| Drive | Mid Boost OD, Clean Blend OD, Hard Clip Dist, Fuzz, Clean Boost, and (1.6.0) Gold Blend OD, Transparent OD, Clean Amp OD, Smooth Organic OD, Amp Crunch, Op-Amp Distortion, Op-Amp Fuzz, Treble Booster, Germanium Fuzz | Drive, Tone, Level, Mix, Bass, Treble |
| Chorus | Warm Vintage, Classic, Dimension, Tri Stereo, Vibrato | Rate, Depth, Mix, Tone, Sync, Width, Delay, Level |
| Phaser | 4-Stage, 8-Stage | Rate, Depth, Mix, Feedback, Sync, Spread, Center, Level |
| Flanger | Classic, Thru-Zero | Rate, Depth, Mix, Feedback (+/-), Sync, Spread, Manual, Level |
| Tremolo | Sine, Triangle, Square, Harmonic, Panner | Rate, Depth, Spread, Level, Sync |
| Volume | Volume / Pan | Volume, Pan, Taper (Log / Linear), Level |
| Enhancer | Modern, Classic | Width, Low Cut, Time, Level |
| Wah | Vintage, Bright, Wide Range, Auto-Wah, Envelope Filter | Position, Resonance, Mix, Level, Heel, Toe (Auto-Wah / Envelope Filter: Sens, ..., Release, Direction) |
| Pitch | Capo, Octaver | Shift (-12 ... +12 semitones), Mix, Fine (cents), Level, High Cut, Low Cut (Octaver: Sub, Dry, Up, Level, High Cut, Low Cut, Sub 2) |
| Synth | Synth Lead, Supersaw, Synth Bass, Poly Square, Filter Sweep, Swell Pad, Organ, Hyper Pad, Strings, Warm Pad, Brass Pad, Angel Choir | Filter, Resonance, Mix, Level, Env Amt, Attack, Decay, Octave (some models rename knobs: see below) |

**Picker (1.10.0)**: two rows of 7. Top: Gate, Compressor, Wah, Drive, Pedal, Amp, Cab. Bottom: Pitch / Synth,
Modulation, Delay, Reverb, Volume, EQ, Enhancer. **Pitch / Synth** makes a Pitch block; its model list, the big knob
and < > run on through the Synth models ("Synth: Supersaw"), the same way Modulation covers its four kinds.

**One Modulation tile (1.9.0)**: the block picker has one **Modulation** button instead of Chorus, Phaser, Flanger
and Tremolo (it makes a Chorus). The block's model list, the big knob on the model name and < > then run through all
four: "Chorus: Warm Vintage" ... "Phaser: 8-Stage" ... "Tremolo: Panner". Picking another kind's model turns the block
into that kind (with that model's own knob settings, as always); the block stays on or off as it was. Saved presets
with any of the four are unchanged. As with any block, its kind is shared by all six scenes (the model and knobs are
per scene).

**Pedal (1.7.0)**: a NAM capture of a real pedal, in its own block (orange stompbox tile) so it is easy to tell
from the Amp on the chain. It lists only pedal captures: TONE3000 downloads with gear "Pedal" (they land in
Library/models/Pedal), or any capture that says it is a pedal. Download one from the TONE3000 tab with the Pedal
filter and it goes straight into the selected (or first) Pedal block. Knobs: Input (how hard you hit it: a capture
is one knob setting of the pedal, so this is your "drive"), Level, Quality (Lite / Full for captures that offer
both), Mix with your clean signal, Bass and Treble after it. Each Pedal block is one more NAM capture running:
use small (Nano / Feather) pedal captures, and watch the CPU with two amps.
The capture lists show a pack on the left and each capture's own name in the middle, so the captures of one pack
(all those "JHS Morning Glory" rows) can be told apart.

**Favorites (1.7.2)**: tap the star at the right end of a capture or IR row to star it (tap again to unstar). FAVORITES
at the top of the list then shows only the starred ones, and while it is on, the model wheel and < > on the CHAIN page
step through your starred captures / IRs only. Stars are saved in the library (`Signal Chain Library/favorites.txt`),
so they stay across presets, projects and restarts.

**Drives (1.6.0; engine rebuilt in 1.6.1, all 14 models rebuilt from their circuits in 1.6.2)**. Each model follows a
real circuit's structure (component values from published circuit analyses), so it reacts like the pedal:
- **The treble gets less gain than the mids before clipping**, as in the real circuits (op-amp bandwidth, the caps across
  the gain stages). Flat treble gain turns pick and string noise into a fizzy layer on every note.
- **Clipping with memory**: where a capacitor sits in the loop with the diodes, the output can't move faster than that
  capacitor lets it, so edges come out rounded, like the scope trace of the real pedal.
- **Diode-shaped clipping**: past the knee the level keeps rising slowly, as a real diode's does, instead of hitting a
  flat ceiling. Silicon to ground is hard, diodes in a feedback loop are softer, germanium is softer still and lopsided.
- **No digital grain**: 4x oversampling (8x inside the big fuzz) with anti-aliased clippers, and all filters in double
  precision (a float low-cut filter's tiny rumble, multiplied by a fuzz's 80 dB of gain, wobbled every note).
  Folded-back products are 77-130 dB down even at full Drive.

**Input level (1.6.3)**: the circuits work in real volts, with full scale = +12 dBu (about 4.4 V peak), the same
calibration amp sims and NAM captures use. If your amp captures sound right with your MPC input gain, the drives see
the voltage a real pedal would; if they sound much too clean or too fuzzy, adjust Input Gain on the SETUP page.

The original five keep their levels; the others sit about 1 dB above bypassed at the default knobs. Desktop CPU about
0.3-1.5 % per Drive (2 % for Op-Amp Fuzz). What each one is and what Tone does:
- **Mid Boost OD**: the classic green mid-hump overdrive: 720 Hz bass cut before the gain, diodes in the feedback loop
  (your clean signal stays underneath). Tone = the tone control (dark to bright).
- **Clean Blend OD**: mid-pushed drive with soft asymmetric diodes, blended with your clean signal. Tone = top end.
- **Hard Clip Dist**: op-amp distortion with silicon diodes to ground. Tone = the filter.
- **Fuzz**: two silicon transistor stages, scooped. Tone tilts bass to treble.
- **Clean Boost**: up to +20 dB, soft limit at the very top.
- **Gold Blend OD**: the famous gold clean-blend layout: a mid-focused drive path into germanium diodes, the clean
  path mixed back as the gain comes down. Tone = treble.
- **Transparent OD**: bass cut before the gain, diodes in the loop; your clean tone stays underneath. Tone = treble cut.
- **Clean Amp OD**: the same idea, asymmetric (warmer), with a clean-amp EQ (slight mid scoop, sparkle). Tone = treble.
- **Smooth Organic OD**: soft asymmetric diodes in the loop, fuller low mids than a mid-hump OD. Tone = top end.
- **Amp Crunch**: the gold blend layout pushed further (more gain, 18 V headroom), germanium diodes, a little clean
  underneath. Tone = treble.
- **Op-Amp Distortion**: the classic op-amp box: treble-heavy gain that narrows its bandwidth as Distortion goes up,
  silicon diodes to ground. Tone = the filter (up = brighter).
- **Op-Amp Fuzz**: the big sustaining fuzz: booster, two clipping stages each rolled off from 720 Hz, then the
  low-pass/high-pass tone mix (a mid dip at noon).
- **Treble Booster**: the input capacitor sets how low the boost reaches; Tone = capacitor size (down = treble only,
  noon = about 700 Hz, up = full range). Since 1.6.2 a first-order slope like the real one: fuller, not tinny.
- **Germanium Fuzz**: the two-transistor germanium fuzz: lopsided, the bias shifts as you dig in, and it cleans up
  when you roll the guitar volume back.

**Modulation (1.4.0)**: with **Sync** on, Rate picks a note value (1/16 to 1/1) of the tempo: tap tempo when
you have tapped, otherwise the MPC's. The modulation blocks are stereo: put them after the Cab (before the amp
they are summed to mono, which flattens the stereo spread).
- Chorus: **Warm Vintage** is dark and slightly saturated (vintage bucket-brigade feel), **Classic** is the bright
  pedal sound (mono at Width 0), **Dimension** is wide and smooth with almost no pitch wobble, **Tri Stereo** is
  three voices spread left / centre / right, **Vibrato** is pitch vibrato only (Mix does nothing). Width 0 = mono.
- Phaser: Center is where the sweep sits; Spread offsets the right side's sweep for a stereo phaser.
- Flanger: **Thru-Zero** delays the dry signal by Manual (max 5 ms) so the sweep passes through it, giving the
  deep jet "zero point". That adds Manual's delay (a few ms) to everything through this block.
- Tremolo: **Harmonic** swaps lows and highs (the brown-panel amp sound), **Panner** moves the sound between left and right.
- **Volume**: a volume pedal you can place anywhere. For swells that keep the delay and reverb trails ringing, put it
  before the delays and point an expression pedal at its Volume knob (CONTROLS page: EXP target = the Volume block,
  KNOB = Volume, HEEL 0 %, TOE 100 %). Log taper feels like a real volume pedal; Pan is a balance control.
- **Enhancer**: stereo width at the end of the chain. The added width cancels when the output is summed to mono,
  so a mono PA hears the original sound. Low Cut keeps the bass in the centre; Time sets the Classic model's comb.

**Wah (1.9.0)**: a resonant peak swept from **Heel** to **Toe** (Hz) by **Position**. Put Position on an expression
pedal (CONTROLS page: EXP target = the Wah block, KNOB = Position, HEEL 0 %, TOE 100 %) and switch the block on with a
stomp or a scene; it never switches itself on. **Vintage** is the classic narrow, vocal wah; **Bright** sits higher
with more top through; **Wide Range** sweeps furthest with the sharpest peak. **Resonance** = how sharp the peak is.
**Auto-Wah** and **Envelope Filter** open as you pick harder (**Sens**) and fall back over **Release**; **Direction**
Down turns it upside down. Envelope Filter is a resonant low-pass (the funk "quack") rather than a peak. The level is
set to sit close to the bypassed sound on chords (a little louder at the heel, a little quieter at the toe, where the
ear hears more anyway).

**Pitch (1.9.0)**: the virtual capo. **Capo** shifts the whole guitar by **Shift** semitones (-12 to +12; **Fine** adds
cents) and handles chords as well as single notes: -12 for Bass VI lines, -7 for chugging chords. It is a
low-latency splicing shifter: the guitar is read from a short delay line faster or slower than it was played, and
re-spliced at the point where the sound lines up best; on every pick attack it splices straight to the newest sound,
so palm-muted chugs come through tight. 1.10.1, after "not tight, a bit of stepping, noticeable latency, mushy chugs":
the shifted sound now follows the string's level as it is right now (it never rings on louder than the string), so
decays no longer come out in steps and chugs stop when you mute them; pick attacks are found by the level jumping
6 dB over the last 5-28 ms (65 of 66 attacks of a real riff, up from about 70 %); and the read point drifts at most
about 32 ms between attacks (was 52 ms). On a real DI riff at -7, 90 % of attacks come out within 11.5 ms (was 30 ms),
most within 3 ms. Long held chords beat slightly (about 1 dB level wobble). **Mix** below 100 % adds the dry guitar (harmonies); High Cut / Low Cut shape the shifted sound.
**Octaver** is for single notes: **Sub** an octave down, **Sub 2** two down, **Up** one up, blended with **Dry**.
Put Pitch first in the chain (before drives and the amp), as with a pedal. Desktop CPU about 0.1 % (Capo) and 0.7 %
(Octaver).

**Synth (1.10.0)**: synth sounds from a normal guitar, no special pickup. Put it early in the chain (before drives
and the amp), or on row B with Mix at 100 % to layer it under the guitar. Two kinds of model:
- **Tracked** (single notes): **Synth Lead** (two saws), **Supersaw** (seven saws, **Detune** up to +/-50 cents,
  panned across **Width**), **Synth Bass** (square plus a sub octave; Octave starts at -1). The block finds the note
  you play and plays it on its own oscillators. After each pick it waits until it knows the note: about 15-20 ms from
  G3 up, about 27 ms on the low E (two periods of the note have to go by), so the low strings feel a touch late. The
  note then holds like a synth's, at the level you picked it, until the string has died 30 dB or you mute it.
  Slides and hammer-ons glide. Chords confuse it (it keeps the last clear note): use the shaped models for chords.
  The filter follows the note up the neck and is driven a little, like an analog synth.
- **Shaped** (chords too, no delay): the guitar's own sound is split into octave bands and each is squared up into a
  synth wave. **Poly Square**; **Filter Sweep** (a low resonant filter that each pick attack throws open and that
  closes over Decay: the funky "bwow"); **Swell Pad** (softer, with a sub octave (**Sub**) and two detuned copies
  (**Detune**), swelling in over Attack); **Organ** (sub octave, the note and the octave above: **Sub**, **Up**,
  **Drive**, **Tone**). These follow the string's dynamics.
- **Lush** (1.20.0, chords too, held like a synth): **Hyper Pad** (a bright wall of detuned saws), **Strings** (string
  machine and big poly strings, with a vibrato that fades in), **Warm Pad** (dark, the filter slowly opening), **Brass
  Pad** (the filter blooms on every chord), **Angel Choir** ("ah" voices, an octave up, a huge hall). Each octave of the
  guitar's sound is squared up and held at an even level while the strings ring, so a chord stays full until it has
  died about 50 dB; then two copies detuned up and down, an octave up and down, a filter with its own slow swell, a
  string-machine ensemble (slow and fast chorus at once) and a long blooming hall. Knobs: **Tone**, **Shimmer** (the
  octave up), **Mix**, **Level**, **Detune** (0-25 cents, and a wider ensemble), **Attack**, **Space** (the built-in
  hall; 0 = none), **Octave**. Desktop CPU about 1 % (two to three times Swell Pad). Feed it a clean guitar: put it
  before drives and the amp, or on row B with Mix at 100 % and the amp on row A.
- Every model: **Filter** (cutoff) and **Resonance**, **Env Amt** (how far each pick attack opens the filter; it closes
  over **Decay**), **Attack** (above a few ms the synth swells in), **Octave** (-2 ... +1), **Mix** with the dry guitar.
- Ideas from your own VirusGuitarSynth project: the held synth envelope, the supersaw, the filter following the note and
  the drive into the filter. Its polyphonic tracker (a 4096-point FFT) was left out: it needs about 85 ms of sound per
  look, too slow here; the shaped models handle chords instead.
- Desktop CPU about 0.1 % (tracked, Poly Square, Filter Sweep) to 0.45 % (Swell Pad, Organ).

**Delay and reverb machines (1.8.0)**. Some models use a knob for something of their own; the editor's label
changes with the model.
- Delay **Dual**: two delays, one left and one right. Time is the left one, **Time R** (knob 6) the right one; with
  Sync on each picks its own note value (say 1/8 dot on the left, 1/4 trip on the right). **Width** (knob 8): 100 % =
  hard left / right, less pulls them to the middle. No Mod.
- Delay **Analog** (bucket-brigade, up to 1 s) and **Dark Analog** (darker, up to 600 ms): repeats get darker the
  longer the time, saturate and round off, and high Feedback runs away warmly. Mod = chorus-like wobble.
  **Stereo** (knob 8): 0 = mono, up = the right side a touch later with the wobble opposite.
- Delay **Reverse**: plays each slice of Time (50 ms to 1 s) backwards. Feedback repeats the reversed slices.
- Delay **Ducking**: a Digital delay whose echoes duck while you play and swell up in the gaps. **Duck** (knob 6) =
  how far (up to -30 dB).
- Reverb **Bloom**: very long and lush (Decay 1-30 s); **Bloom** (knob 8) = how slowly the tail swells in.
- Reverb **Abyss**: huge and dark (Decay 2-60 s); **Gravity** (knob 8) = a longer, slower swell.
- Reverb **Pitch Swell**: the guitar shifted once, darkened, and swelled in (an automatic volume swell) into four
  diffuse delays that feed each other, so a held note becomes a soft pad at the new pitch (it holds that one pitch; it
  does not climb). **Time** (knob 4, 100-800 ms) is the delay length and sets the swell: about 2.5 x Time (the default
  350 ms swells in over about 0.9 s). Short, staccato notes barely bring it in; hold notes. **Pitch** (knob 8): -12,
  -7, -5, 0, +5, +7, +12, -12/+12 or +7/+12 semitones (two values: a two-note chord). High Cut defaults to 4.5 kHz.
- Reverb **Shimmer**: a big, slow-blooming hall with the guitar an octave up (and, quieter, two) added, for pads. The
  hall answers at once; the octave, darkened, swells in over about a second. High Cut defaults to 5 kHz.
  **Sub Shimmer**: the guitar an octave down added. Knob 8 = how much.
- How the pitch is shifted (1.8.2): a phase vocoder takes the dry guitar apart into its partials and moves each one,
  whole, to the new pitch, so a held note stays one smooth, in-tune tone. Only the dry guitar is shifted; the reverb
  sustains the shifted voice and never shifts it again. (Shifting the reverb's own tail, as 1.8.0 and 1.8.1 did,
  gurgles and drifts: a tail holds dozens of slightly detuned copies of each note, and every pass round the loop
  shifted its own errors again.) In the tests, a note shifted this way wobbles no more in the reverb than the same
  note really played at that pitch. It adds 43 ms before the voice enters the reverb, and about 0.3-0.5 % desktop CPU.
- Reverb **Spring**: an amp's spring tank. **Tension** (knob 4) = spring length, **Drip** (knob 8) = how much it boings.

A delay model change keeps the echoes (all delay models share the same lines; the echoes dip for 10 ms across the
change). A reverb change between Hall-type models, Pitch Swell and Spring lets the old tail ring out while the new
one starts.

Each model remembers its own knob settings: switch from one capture, IR, delay or reverb type to another and back, and each comes back the way you left it.

**Capture Rate (1.11.0, SETUP, Q-Link 16)**: NAM captures are made at 48 kHz, and the MPC runs at 44.1 kHz. A capture
is a filter counted in samples, so played at 44.1 kHz every frequency in it sat 8 % low (a mid hump at 800 Hz at
735 Hz). **Host Light** (the default since 1.11.5) runs captures at the MPC's rate, as before 1.11: about 8 % darker than
the file, and the sound most of your presets were made with. **48k Exact** converts the guitar up to 48 kHz around each
Amp and Pedal block, runs the capture there and converts back: in the tests the two bundled captures now match themselves at 48 kHz within 0.5-0.7 dB from
100 Hz to 10 kHz (the old way was 1.2-1.7 dB off, mostly in the upper mids and highs). It adds about 1 ms of latency
and about 13-20 % to each capture's CPU (the capture runs 9 % more samples, plus the converter). The difference is
biggest on full-rig (amp + cab) captures: their built-in cab rolls off steeply above about 5 kHz, and played at the
right rate that rolloff sits where the capture's maker heard it, about 2-3.6 dB more at 6-10 kHz and 1.5-2 dB less at
1-3 kHz than Host Light, which can sound fizzy. With an amp-only capture and a Cab block the two barely differ. Saved
with the preset; changing it rebuilds the capture blocks, which crossfade. Presets saved before 1.11.5 load as Host
Light.

**Tuner (1.13.0)**: TUNER on the SETUP or CONTROLS page, or a footswitch (MIDI-learn **Tuner Switch** on the MPC; it
follows Switch Type), opens a full-screen tuner over any page; DONE or the switch again closes it. It shows the note and
octave, how far off it is to a tenth of a cent, a needle (+/-50 cents) and a strobe band that stands still when the
string is in tune and drifts left when flat, right when sharp (green within half a cent). It works like a strobe tuner:
a pitch tracker finds the note, then the guitar is mixed with an exact reference at that note and the drift of the
result is measured over a quarter of a second (0.4 s below 110 Hz). In the tests it reads plucked, string-like notes
from a Bass VI's low E (41 Hz) to E5 within 0.06 cent, also with noise and at A = 442. **A4 REFERENCE** sets 430-450 Hz;
**OUTPUT WHILE TUNING** mutes the output (default) or lets it through. It reads the guitar as it arrives, before Input
Gain and the blocks, and only runs while open.

**IN / OUT meters (1.13.0, on the CHAIN page since 1.13.1)**: along the top of the chain panel. IN is the guitar as it
arrives, OUT what the plugin sends to the MPC (-60 to 0 dBFS; green, amber over -12, red over -3). Each CLIP light stays
lit 2 s: IN when a sample arrived at full scale (clipped before the plugin: turn the MPC's input gain down until it stays
dark; aim for your hardest picking around -12 dBFS), OUT when the output reached full scale (turn the Amp's Output or
Volume down; leave a few dB for delay and reverb build-up).

**Cab IR 2 (1.14.0)**: the Cab panel's right half has an **IR 2** card: tap it and the IR list opens for a second IR
(favorites and DELETE work as usual; the title says "Cab IRs - IR 2"). **Blend** mixes the two (0 = IR 1 only, 50 = equal,
100 = IR 2 only). **Width** spreads them: at 100 with Blend at 50, IR 1 is on the left and IR 2 on the right (at Blend 0 or
100 there is nothing to spread, the one IR stays in the middle). **Align** Auto moves IR 2 by up to 3 ms and flips it if
needed so it lines up with IR 1: two mics on one cab are usually a little apart in time, and their sum comb-filters
(hollow, phasey); Off plays IR 2 as recorded. IRs that don't correlate (e.g. two different cabs) are left as they are.
**CLEAR** under the card removes IR 2. Low Cut, High Cut, Level and Mix work on the blend. IR 2 is saved with the preset,
each scene can have its own, and it moves with the block. A Cab with no IR 2 sounds exactly as before (same output, same
CPU); an IR 2 adds about three quarters of the Cab's cost. The log page says how far IR 2 was moved.

**Calibrate (1.12.0, Amp knob 4, Pedal knob 7, On by default)**: every capture is made by playing a test signal
through the real gear at some level, and most capture files say which ("input_level_dbu": the dBu of a full-scale
signal). One made with a hot reamp (say +16.3 dBu) expects a quieter-looking signal than one made at +12 dBu; fed the
same guitar, it gets driven harder than its maker played it: more gain, more fizz. With Calibrate on, each capture is fed
(12 dBu - its level) dB more or less, so every capture is driven the way it was made (12 dBu at full scale is NAM's
usual level). A Pedal capture also scales its output by its file's output level, so the amp after it gets what the real
pedal would give. Captures whose files don't say are left as they are. The log page lists the levels of every capture
in the library: http://<MPC>:8090/log?lib=1. Your guitar's own level still matters: turn the MPC's input gain down if the
log shows samples clipped before the plugin.

**Quality**: A2 "slimmable" captures (most new TONE3000 uploads) can run a smaller Lite version. Lite is the default because the full network is about 4× the CPU. Older A1 captures always run at full size and are likely too heavy for the MPC.

## CPU

Measured on the MPC Live III: about **20% with Lite** and **40% with Full** (default rig). On a desktop with the default rig (gate, A2 amp, 170 ms IR, delay, reverb), as a percentage of one core: about **4% with Lite** and **16% with Full**. The skin, block routing and DSP outside the amp cost well under 1%.

## Known limitations

- Moving a block jumps without a crossfade.
- A delay's own model change in a scene switches in place (a new block would lose the echoes): the echoes dip for 10 ms while the read heads move.
- A preset change leaves a short gap in the guitar (not in the echoes). Up to 4 tails ring at once; each stops after 30 s at most.
- The model list is alphabetical, with gear filters on Amps and favourites, but no search yet.
- Mono through the cab, stereo after it.

## Credits and licences

- Signal Chain by Asinine Audio, MIT licence. Built on the MPC Plugin SDK framework (MIT, inMusic Brands, Inc.).
- [NeuralAmpModelerCore](https://github.com/sdatkinson/NeuralAmpModelerCore) by Steven Atkinson (MIT), with
  [Eigen](https://gitlab.com/libeigen/eigen) (MPL 2.0) and [nlohmann/json](https://github.com/nlohmann/json) (MIT), unmodified.
- The TONE3000 sign-in and download code is adapted from
  [jacob-sabella/mpc-vst-nam](https://github.com/jacob-sabella/mpc-vst-nam) (MIT).
- Full licence texts: `THIRD-PARTY-NOTICES.txt`.
- Only share captures and IRs you're allowed to share: many commercial IR packs forbid it.
