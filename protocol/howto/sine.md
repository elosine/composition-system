# SINE — Orchestral Tools' player (Phoenix Orchestra)

> From the HCYCO piece's start, 2026-12-07 (`HCYCO_Competition_2027` RUNNING_LOG §14 … §18). The FIRST PAGE: what the
> player's help pages say and what the first sound proved. Marked **(not measured)** where nothing has been run yet.
> It is added to as that piece's containers 4 and 5 land.

## 1 · What it is in Reaper

- The plugin's name: **`VST3i: SINE Player (Orchestral Tools)`**. A VST2 (`SINE Player.dll`) is installed beside it.
- Program changes are DEAD in the VST3 (the maker's own note). Do not plan on them.
- The track: `reaper/bridge/jobs/make_tracks.lua`, a row `{ name, port, fx = SINE }`. It sets the input by port
  name and inserts the plugin (rack.md § 3).

## 2 · Loading — his hands, in SINE's own browser

- Library view → the collection → **double-click the instrument**. All its articulations load, listed on the right
  under "Loaded Articulations".
- An "instrument" in SINE is the articulations of ONE physical instrument. One SINE window can hold several.
- The instrument's own name is read off the screen after he loads. He may load a different one than asked.

## 3 · Articulations — ONE CHANNEL EACH

- The button at the top right of "Loaded Articulations" reads **`KS ▾`** (key switches, the default). Click it and
  choose the MIDI-channel scheme. It then reads **`CH ▾`** and every articulation is its own instrument on its own
  channel, 1, 2, 3 … in the order listed. *(The help page calls this button a gear. It is not a gear.)*
- Why this scheme: under key switches, a controller or program changes, ONE articulation of an instrument is
  active at a time. Under channels several sound together, and the composer app picks an articulation by channel
  alone.
- At most 16 articulations to a port. An instrument with more needs a second window on a second port.

## 4 · Loudness

- Per articulation, in its Main tab: a switch between **`Vel`** (key velocity) and a controller (CC1 by default).
  A plucked patch came up on `Vel` with `XFade` (crossfade between the recorded layers).
- Short notes: velocity — each note its own loudness. Held notes and swells: the controller, which is one value
  for the whole channel **(not measured)**.
- Also there: a Volume dial per articulation · Dyn tab: Volume Range, Niente (the lowest value is silence), Soft
  Low Layer, a cut-off filter that follows the dynamic.
- Many Phoenix patches hold ONE recorded dynamic layer. MEASURED on the sheng (HCYCO RUNNING_LOG §22): the mod wheel (CC1) does
  nothing there; **expression (CC11) and volume (CC7) set the level and can be moved back**; velocity sets a short note's level.
- An instrument is POLYPHONIC; "Sustains + LEG" is one voice; **the SAME pitch twice on one channel does not stack** (§23) — a
  unison needs a second copy of the track.

## 5 · Round robin, legato

- Round robin: in sequence by default; RR tab: random, reset on a new note, reset after a time. LEFT AS IT IS
  (the composer's word, HCYCO RUNNING_LOG §15).
- Legato ON makes an articulation monophonic. Off for a sound mass.

## 6 · Its settings

- The controller map and the key switches are saved PER WINDOW, inside the Reaper project. A preset can be saved
  from the header (the disk icon).
- So a track set up once is CLONED with its state (rack.md § 2).
- **THE STATE READS AS TEXT** (found 2026-12-07, HCYCO RUNNING_LOG §29): the plugin's blob in the track chunk is base64 over
  plain JSON. `tools/sine_state.js list` prints what every SINE window holds — each articulation's title, its MIDI channel, its
  real key range, the recorded dynamic layers, the round robins, legato, the crossfade controller. READ ONLY; writing is not tried.
- **So never ask him what he loaded, and never assume the maker's list:** read it. `tools/rack_sweep.js` plays the middle key of
  every loaded articulation and writes the address table (`bank/phoenix_address.json`).
- Orchestral Tools' C3 is MIDI 60.
- A seventeenth articulation does NOT go to "Omni" by itself; it can land on channel 1 beside the first. Read the state after a load.
- A percussion patch has empty keys; the middle of its range may be silent. Map its keys one by one.

## 7 · The first sound

- `powershell -NoProfile -File tools/note_to_port.ps1 -Port <port> -Note 62 -Channel <n>` for each channel, the
  track's meter read through the bridge (`reaper.Track_GetPeakInfo`). The meter moving is the proof.
- New loopMIDI ports took EIGHT AND A HALF MINUTES to show for 27 names. Watch Windows' list until they are
  there; only then send him to Reaper's Preferences. If Reaper was open meanwhile: `midi_reinit.lua`.
