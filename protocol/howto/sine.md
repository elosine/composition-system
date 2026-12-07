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
- Many Phoenix patches hold ONE recorded dynamic layer. What velocity or the controller then does to the level
  **(not measured)**.

## 5 · Round robin, legato

- Round robin: in sequence by default; RR tab: random, reset on a new note, reset after a time. LEFT AS IT IS
  (the composer's word, HCYCO RUNNING_LOG §15).
- Legato ON makes an articulation monophonic. Off for a sound mass.

## 6 · Its settings

- The controller map and the key switches are saved PER WINDOW, inside the Reaper project. A preset can be saved
  from the header (the disk icon).
- So a track set up once is CLONED with its state (rack.md § 2). Whether the state reads as text **(not looked at)**.

## 7 · The first sound

- `powershell -NoProfile -File tools/note_to_port.ps1 -Port <port> -Note 62 -Channel <n>` for each channel, the
  track's meter read through the bridge (`reaper.Track_GetPeakInfo`). The meter moving is the proof.
- New loopMIDI ports took EIGHT AND A HALF MINUTES to show for 27 names. Watch Windows' list until they are
  there; only then send him to Reaper's Preferences. If Reaper was open meanwhile: `midi_reinit.lua`.
