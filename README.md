# Signal Chain

A guitar amp and effects rig that runs inside Akai MPC standalone hardware, by Asinine Audio.

Plug your guitar into the MPC, add Signal Chain to an audio track, and build a chain of up to 32 blocks: Neural Amp
Modeler amp and pedal captures, cab IRs, drives, compressors, EQ, wah, modulation, pitch, guitar synths, delays and
reverbs. Six scenes per preset, 32 presets, footswitch and expression pedal control through the MPC's MIDI Learn, and
a built-in TONE3000 browser to download captures straight onto the MPC.

**[Download the latest version](../../releases/latest)** (the `.zip` under *Assets*).

## What you need

- An Akai MPC running **MPC OS 3.10.1 or later**. Built and tested on the **MPC Live III**. The download includes
  builds for the other standalone MPCs too, but those are untested, and amp captures use a lot of CPU: on older or
  smaller models stick to small captures (A2 Lite, Feather or Nano; the TONE3000 page's **MPC SIZE** filter).
- On the MPC: **Preferences → Enhancements (Beta)** → turn on **Enable Enhancements** and **External Plugin Support**.
- A Windows or Mac computer to unzip the download and copy it to a USB drive or SD card. Nothing runs on the computer;
  the download is the same for both.

## Install

1. Unzip the download (Windows: right-click → **Extract All**; Mac: double-click it).
2. On a USB drive or SD card, make a folder at the top level called exactly **`VST2 Plugins`**.
3. Copy the folder **`Asinine Audio - VST - Signal Chain`** into `VST2 Plugins`. Don't rename it.
4. Eject the drive properly, plug it into the MPC, and restart the MPC.
5. Make an **audio track** with your guitar as the input and **monitoring on**, then add **Signal Chain** as an
   insert effect.

Mac users: macOS leaves hidden files starting with `._` on USB drives. To clear them, run
`dot_clean "/Volumes/<drive name>"` in Terminal before ejecting.

**Updating**: replace the `Asinine Audio - VST - Signal Chain` folder with the new one. Your captures, IRs, presets
and settings live in the `Signal Chain Library` folder next to `VST2 Plugins`, and updates never touch it.

## Amp captures and cab IRs

Signal Chain doesn't come with amp captures or cab IRs. Get them either way:

- **TONE3000 page** in the plugin: browse, then press **DOWNLOAD + LOAD**. Signal Chain has no TONE3000 key built
  in, so a one-time setup is needed: copy the free **Publishable Key** from your own TONE3000 account settings into
  `Signal Chain Library/tone3000/config.json` as `{"client_id": "t3k_pub_..."}`, then sign in from your phone.
  The phone page at `http://<MPC IP>:8090` walks you through it; full steps are in the [manual](MANUAL.md#tone3000-page).
- **Copy files**: put `.nam` captures in `Signal Chain Library/models/` and cab IRs (`.wav`) in
  `Signal Chain Library/irs/` on the drive. The plugin creates that folder the first time it runs.

## Manual

Everything else (the chain screen, scenes, presets, footswitches, every block and knob) is in **[MANUAL.md](MANUAL.md)**.

## Network note

Signal Chain runs a small web page on the MPC's network (port 8090) for the TONE3000 sign-in, the preset manager
and remote control. Open it by the MPC's IP address (`http://<MPC IP>:8090`). Anyone on the same network can view the
rig and the preset list; changing the rig remotely needs the remote key shown on the plugin's SETUP page. Other web
sites can't read or change it. Use it on networks you trust, and don't forward port 8090 on your router.

## Licence

Signal Chain is free and released under the [MIT licence](LICENSE), with no warranty. It includes third-party code
under its own licences; see [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

"MPC" and "Akai Professional" are trademarks of inMusic Brands, Inc. "VST" is a trademark of Steinberg Media
Technologies GmbH. TONE3000 is a separate service with its own terms. Signal Chain isn't affiliated with any of them.
