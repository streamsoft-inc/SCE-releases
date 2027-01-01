# SCE — Release Notes

Every release, newest first. Each links to its full notes below.

<a name="versions"></a>
## Versions

- **[3.0.1](#v3-0-1)** — 2027-01-01
  - SCC-Essentials replaces SCE 2.x, with a new interface and lower CPU use. AU and VST3 only. There is no AAX version of 3.0.1: for Pro Tools, keep using SCE 2.1.1. This is a pre-release and has not yet been confirmed on an Intel Mac.
- **[2.1.1](#v2-1-1)** — 2026-11-15
  - Fixes a channel that could come out silent, and makes the plug-in report its delay and reset correctly in every host.

---

<a name="v3-0-1"></a>
## 3.0.1 — 2027-01-01

SCC-Essentials replaces SCE 2.x, with a new interface and lower CPU use. **AU and VST3 only.** There is no AAX version of 3.0.1: for Pro Tools, keep using SCE 2.1.1. This is a pre-release and has not yet been confirmed on an Intel Mac.

### New in 3.0.1

- **New look on the Mac.** The window now carries the Spectral Coherence
  Control – Essentials and Planet Venus Audio logos.
- **Cleaning knob range.** The knob now covers the same range as in SCE 2.x, so
  its whole travel has an effect. In 3.0.0 the lower half did almost nothing,
  and the green gain line could stand still. Existing sessions and automation
  are not changed.

---

### New since SCE 2.x (3.0.0)

A new version of Spectral Coherence Control – Essentials, with a new
interface. It replaces SCE 2.x: sessions, automation and presets made with
SCE 2.x open unchanged.

---

### What's new

- **New interface.** Three controls — **Cleaning**, **Clarity** and **Gain** —
  and an **Original / Repaired / Removed** switch to compare the untouched
  audio, the result, and what is being taken out.
- **Live graph.** 48 bars from 20 Hz up to half the sample rate, for the mode
  you are listening to: red for the level of the incoming audio (Original and
  Repaired), yellow for the level of what is being taken out (Removed). In
  Repaired, green in front of the red shows the gain being applied, with no
  change at half height and 6 dB up or down to the edges; tick **Line** to see
  it as a detailed line instead of bars. The graph clears when playback stops.
- **Clearer names.** "Reference" is now **Cleaning** (shown 0–100 %, more to
  the right) and "Coherence" is now **Clarity**, with "Less / More" under each
  knob. Existing automation still follows them.
- **Presets built in.** The 48 factory presets are in the plug-in and appear in
  the host's program/preset list. Your own .scc presets load as before.
- **Resizable.** The window scales smoothly to any size.
- **Audio Unit and VST3.** One installer installs both.
- **Much lower CPU use.** The audio processing takes about 70 % less CPU at
  high sample rates (measured at 192 kHz, stereo, on an Apple M3 Pro), so
  small buffer sizes are far less likely to drop out. The graph uses CPU only
  while the window is open.

### Fixes

- **No clicks when you change a setting.** Moving **Gain**, switching between
  Original, Repaired and Removed, or bypassing in the host now fades smoothly
  instead of jumping.
- **Removed is exact.** It now plays precisely the difference between the
  original and the repaired audio.
- **Host bypass stays in time.** Bypassing the plug-in in the host no longer
  shifts the track against the others.
- **Invalid audio or settings.** Invalid values in the incoming audio or in a
  damaged session no longer spread into the output.

### Fixes also in SCE 2.1.1

- **First (left) channel silent.** In an offline export, or when playing
  straight after opening a session, the first channel could come out silent.
- **Delay compensation at every sample rate.** The plug-in reports its real
  delay at 88.2/96 kHz and 176.4/192 kHz, not only at 44.1/48 kHz.
- **Reset.** When the host resets the plug-in it starts clean, so a passage
  processed again comes out the same as the first time.

### Changes

- Per-band "Gain Makeup" is no longer offered.

---

### Installation

- Audio Unit and VST3, universal (Apple silicon and Intel), macOS 11 or later.
- Installs SCC-Essentials.component to /Library/Audio/Plug-Ins/Components and
  SCC-Essentials.vst3 to /Library/Audio/Plug-Ins/VST3, for all users.
- It uses the same plug-in IDs as SCE, so the installer removes an older
  SCE.component and SCE.vst3, from both the system and your own plug-in
  folders. SCE's AAX version is left in place.
- Protected with PACE: the first time it opens, it may ask you to authorize
  it with your iLok account.
- If it does not appear, rescan plug-ins in your host. In Logic: **Settings ›
  Plug-In Manager › Reset & Rescan Selection**.
- To remove it, open **Uninstall SCC-Essentials** on the disk image.

[Back to the list of versions](#versions)

---

<a name="v2-1-1"></a>
## 2.1.1 — 2026-11-15

Fixes a channel that could come out silent, and makes the plug-in report its delay and reset correctly in every host.

### Fixes

- **First (left) channel silent.** In an offline export, or sometimes when the
  plug-in was opened in a DAW and played straight away, the first channel
  could come out silent while the others played. Every channel now has its
  settings before the host processes any audio.
- **Delay compensation at every sample rate.** The plug-in now reports its
  real delay for the session's sample rate, so the host lines it up with the
  other tracks at 88.2, 96 kHz and above, not only at 44.1/48 kHz.
- **Reset.** When the host resets the plug-in, it now starts clean, so a
  passage processed again (played back, or exported) comes out the same as
  the first time.

Everything else is as in 2.1.0.

[Back to the list of versions](#versions)

---
