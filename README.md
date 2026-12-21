# KNET IDES 3.0 · 

Music Data Manager and Wave Editor for the **Casio CTK-900 / WK-3200 / WK-3700** keyboards,
with a sample-to-CKF converter (KiberTools), a Parameter Editor and a mixer.

KNET-IDES3.0 is a Windows desktop app written in C# (.NET Framework 4.0). It talks to the
keyboard directly over a USB-MIDI interface using the documented Casio SysEx protocol
(`44 11 02`, HDR / HDS / HDA bulk transfers) - no hidden Casio engines are involved.

---

## What it does

### Music Data Manager
- Reads the keyboard inventory over MIDI: user tones, user tones with wave, user drum
  kits, rhythms and songs, including their exact byte sizes and free memory.
- Sends `.CKF` files to the keyboard and reads them back, with a per-slot list,
  overwrite confirmation and a verified write (the slot name is read back after
  every transfer).
- Clears a slot on the instrument (verified delete, not just a UI refresh).
- Shows a live console log of every MIDI exchange.

### Wave Editor
- Maps up to **32 sample zones** across the keyboard, 4 zones per page.
- Loads WAV splits (16-bit PCM, mono/stereo, 8 kHz - 48 kHz), previews them and
  plays them through the piano keybed.
- Per zone: low/high key, original note, loop type, amp envelope, filter envelope,
  playback mode, region trim.
- Converts the zones into a genuine Casio `.CKF` + `.Z06` (USER TONE WITH WAVE or
  USER DRUM WITH WAVE) with the Casio conversion engine.
  The tone voice has 16 wave slots, so a USER TONE WITH WAVE supports up to 16 zones.

### KiberTools (sample / instrument editor)
- Browse the instruments built into the app and the ones you import.
- Per-key pitch, pan, choke group, amp/filter presets, waveform trim.
- Builds drum kits natively and writes `.CKF`.

### Parameter Editor / Mixer
- Patch, DSP, system-effect, setup and MIDI-CC pages with READ / APPLY / STORE.
- Per-part pitch (octave, coarse, fine, bend), MIDI device selection, live mixer.

---

## Requirements

- Windows 7 or newer (Windows 10/11 recommended)
- .NET Framework 4.0 (already on Windows 10/11; on Windows 7 install the small offline .NET 4.0 installer - no SHA-2 update needed, unlike 4.8)
- A USB-MIDI interface (any class-compliant one; the app lets you pick the exact
  input/output in **SETTINGS → MIDI DEVICES**)
- A Casio CTK-900 / WK-3200 / WK-3700 (other Casio models may answer partially)

## Install

1. Download `KNET-IDES3.0-Setup.exe` from Releases.
2. Run it and choose the install folder.
3. Start **KNET-IDES3.0**, connect the keyboard and press **SEARCH FOR HARDWARE**.

## Updates

The app checks for updates in **SETTINGS → SZUKAJ AKTUALIZACJI**. It reads a small
`version.json` file, compares versions, downloads the new setup, verifies its
SHA-256 and only then runs it.

The `update/` folder of this repository holds the current `version.json`; older
setups stay available in Releases, so you can always go back to a version that
worked for you.

```json
{
  "version": "1.0.0",
  "url": "https://github.com/SZaKi-SIS/KNET-IDES/releases/download/v1.0.0/KNET-IDES3.0-Setup.exe",
  "sha256": "71939d3241520b34d2dd4203d9cb7b2e927de5bbd5a54801d9a4ca9bcfd76bb7",
  "notes": "First public release."
}
```

---

## Disclaimer 

- **Unofficial project.** It is not made by, endorsed by or affiliated with CASIO.
  "Casio", "CTK", "WK" and the model names belong to their owner.
- **Transfers write to the instrument's user memory.** A wrong slot or an
  interrupted USB transfer can corrupt a tone or a kit. Always keep a backup of
  your CKF files and verify the slot after a transfer.
- **Use at your own risk.** The software is provided "as is", without warranty of
  any kind. The author is not responsible for lost data or damage to your keyboard.
- Do not unplug the USB cable during a transfer. After an interruption, restart
  the app, run SEARCH FOR HARDWARE and re-send the file (the app refuses writes
  until the device is re-detected for this reason).
- Sound settings (DSP, EQ, volume) are stored on the keyboard; the Parameter
  Editor writes them only after an explicit APPLY.

---

## Credits

- Made by **KNET-Sis**.
- Casio conversion engine: the original Casio wave converter shipped with the
  WK-3700 software (used locally, unchanged).
- Thanks to the Casio MIDI Implementation documentation for the SysEx format.

## License

KNET-IDES 3.0 - © KNET-Sis.
