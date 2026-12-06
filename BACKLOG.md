# BACKLOG — the standing "later" list

> Real, but not now. Each item is dated and names the piece it came from.
> **Refreshed at each harvest** (the protocol's step 1 and 9.6): the new harvest's LATER items are added below, under their own date.
> **An item taken up leaves by a dated line** — it is not deleted: `— 2026-MM-DD: taken up in <piece>, <plan ID>`.
> A reference like `NITS §264`, `LG-88` or `PLAN 1k` is the source piece's.
>
> Kinds: **fix** a tool or code fix · **rule** an engraving / layout rule · **arch** an architecture item · **feature** a wish.

## From piece #6, `septet_LGMF_2026` — its harvest of 2026-10-03 (12)

- **H-36** THE MORPH TOOL'S REVISION — `MORPH_NOTES.md` §4 is its spec (the cycles stated as a duration and a count · a take as a
  first-class source for every model · `min` as a hard floor · the ceiling read at the loudest level · the transition into a morph on
  the panel · `fadeWeight.to` for the release · a destination as a PARTIAL number · per-pair dials · the red "N hard" seams · `heard()`
  empty on a model that names its voices · `1k` the peaks against the sequence · *"something is off there"*) — his: *"after the last
  piece or this one"* — arch · MORPH_NOTES §4 · PLAN 1k · 1s · 1t
- **H-37** A GLOBAL volume normalization of the whole composer by the texture's split (B2) — *"if I ever want to tackle"* — arch ·
  NITS §264 · LG-88
- **H-38** The strikes drawer's INSERTED plain strikes may strike louder than Hear (read in the code, never captured; one field
  `velAbs`) — a capture first — fix · NITS §204
- **H-39** A curve channel freed 0.05 s after a note's end does not cover a release tail (one constant) — flag if a tail is heard to
  duck — fix · NITS §91
- **H-40** The partial checkboxes in the HARMONIC SERIES banner (1c.7, his MAYBE) — feature · NITS · LG-32
- **H-41** Texture's LIVE section hidden, not ported (the tubas' lanes and presets) — feature · NITS §199
- **H-42** `multitempo.js` LO / HI still the tuba bank's range — per-lane ranges when MT is first used — fix · NITS
- **H-43** The rest of phase 1 never reached: the rest of `1m` (the percussion row · re-attack) · the Rhythm sequence panel and `1l.8` ·
  multitempo as a rhythm source (LG-61) · the pattern tool LG-7 · the morph to a held beating LG-8 · conductions LG-3 — feature ·
  journal §2 table N0 … N3
- **H-44** `1u`'s offers: the strip's buttons blurred · a status that leads with WHY · `neighbours` in a morph from the others' "to"
  notes — feature · §396 · §400
- **H-45** The orange pitch line's corners eased like the green line (held at §513 D) · the percussion's rest (the ball's higher arc · a
  let-ring mark · `sub.` · the beam-vs-standard-stem at 378.5) — rule · journal §2 table — *if the devices return*
- **H-46** The generated scores share one object-id space (`wc-1 …` across scores) — a per-score prefix when convenient — arch · NITS §75
- **H-47** In Hear, CC7 127 pre-arms a channel 16 ms before its fader value — *"do not raise again unless heard"* — fix · NITS §158 · §162

## From piece 6 *Approaching*, `decibel_TENOR_2026` — its harvest of 2026-10-20 (8; `docs/HARVEST.md` there, his read "all as proposed")

*(The pieces' numbers below are HIS of 2026-10-11 — 6 = *Approaching*; the headings above keep the old numbering of their day.)*

- **H6-46** THE GAIN STRUCTURE of a piece as a pass of its own after the notation (its DEC-52) · the sound-check MIXER (per class of object and the whole, live on the running engine) · the engine's long start measured · the sines' level in general · the tracker in a hall — the live-electronics discussion's list, the three electronics pieces' — method · its NITS "THE LIVE ELECTRONICS DISCUSSION"
- **H6-47** A NEW ROLL EVERY PERFORMANCE (its DEC-46 · DEC-120: the returns' timings and processing, the strikes' answers) — the engine draws from a seed of the day; and THE PERFORMANCE ARCHITECTURE (one clock on the laptop broadcast to the iPads; the Node server the bridge) — parked until the Tempus septet's performance scores — arch · DEC-46
- **H6-48** The staff rule's range by a MARKER, not absolute seconds (`rules.json` `staffLines.ensemble.ranges`) — rule · its NITS §302
- **H6-49** The bank's housekeeping: no re-crop tool over a kept raw · no tool removes an orphan variant or a stale render · `M` makes ONE opening over a selection · a duplicated opening keeps its name — fix · its NITS §64 · §103 · §116
- **H6-50** THE CONCERT SAFETY NET'S ANALYSIS MUST BE FOOLPROOF (his word): a per-player floor measured in the hall · a minimum length · a spectral sanity check · the verdict per opening on the engine's screen — feature · its NITS §71
- **H6-51** The planning repo is written by other sessions: fetch before a push there — method
- **H6-52** A session's page tools belong to the repo it was opened in; another repo's running pages are a session opened there — method
- **H6-53** The staging and battery runner as ONE command for a start (`tools/port/stage32.sh` + `run_batteries.sh` + `classify.js` → a table) — the protocol's 3.2 in one script — feature

## From the Xenakis piece *Zitterbewegung*, `xenakis-competition-2027` — its closing harvest of 2026-12-06 (`docs/HARVEST_CLOSE.md` there, his read "yes as proposed")

*(A fixed-media piece, 8 channels. Every path below is that repo's; its audio is on H:, never in git. Kinds as in its harvest: also **tool** = a thing made there, ready to use · **method** · **lesson** · **doc**.)*

### FOR THE NEXT PIECE WITH ELECTRONICS — what was made there, ready to use (18)

**→ 3 the engine copied forward**
- **HX-20** THE ENGINE'S FOLDER `electronics/` holds changes not yet in its public repo (the drawer's, 2026-11-28; the engine's log
  §81 … §85). TO PUSH AFTER THE COMPETITION, at his word; until then never. — arch · XK-94 · journal § AFTER THE COMPETITION
- **HX-21** Offline SuperCollider: a rendered file starts 832 samples late (a block boundary); one engine at a time on this machine;
  while composing the engine sounds in its `remote` mode, stereo. — lesson · journal RULES LEARNED · D6

**→ 4 the instruments (here: the materials)**
- **HX-22** THE SESSIONS LIBRARY on H: — 414 pieces of his playing rebuilt into stems and analyzed without Logic
  (`_stems` · `_granular`); the plan and its test in `docs/SESSIONS_PLAN.md`. A fund for any piece. Known gaps: 33 melodica parts named
  `unknown`, 18 pieces without a mix. — tool · §9 · journal §5 · KNOWN, NOT FIXED
- **HX-23** THE BANK: 90 banked sounds, each with its recipe and grain list (`bank/granular/kept.json` · `docs/BANKED_FILES.md` ·
  `tools/cm_bank.js` · `tools/drawer_from_bank.py`). The audio is on H:, never in git. — tool
- **HX-24** `docs/MATERIALS_PROVENANCE.md` as a form: where every material comes from and how more is made. — method · HX-11

**→ 7 the composing tools — THE WORKSHOPS**
- **HX-25** THE SOUND VOCABULARY (`docs/SOUND_VOCABULARY.md`, 745 lines): the map from his words (glass rods, grit, undertow, rain
  stick, sandstorm …) to the settings that make them, and what to do on "more like …". With its method: HE HEARS FINISHED FILES,
  never dials (D9). Carried WHOLE to any piece with made sound. — doc · method · XK-25
- **HX-26** THE FIVE TECHNIQUES, ready to use (`docs/TECHNIQUES.md`): the granular crescendo dial · the curtain · the echo curtain ·
  the flow of a performance cut from itself · a flow on another body (the carrier and the modulator). The principle under them:
  THE FLOW COMES FROM HIS OWN PLAYING. — tool · XK-21 · D10
- **HX-27** THE GRANULAR WORKSHOP: `corpus/granular_stem.py`, the four families, the body, the layers, the dials
  (`docs/GRANULAR_WORKSHOP.md`). — tool
- **HX-28** THE CARRIER AND MODULATOR PAGE: `corpus/cm_page.html` · `corpus/cm_make.js` (the making) · his recipes R1 … R16 as
  buttons (`docs/CM_RECIPES.md`) · the setting lanes and bricks · the layer bench. — tool · XK-116 … XK-149
- **HX-29** THE WAVEFORM TOOLKIT `corpus/wavekit.js` (`docs/WAVEKIT.md`): one set of DAW-style gestures for every page with a
  waveform (the strip, the slide rule, the arrangement of blocks, the setting lanes, the lines). It is SYSTEM, not piece: a module
  for the manifest (9.3), with a piece-neutral home to be named. — arch · tool
- **HX-30** THE CURTAIN'S CHAIN OF PAGES: the wave page → the four parts (`corpus/curtain_four.html`, forms in
  `bank/curtain_forms.json`) → the effects (`corpus/curtain_fx.html`, 13 effects, windows, named states) → the held swell
  (`corpus/curtain_rise_end.html`). The pages hand on to each other. — tool · XK-193 … XK-217
- **HX-31** THE BOOMERANG: the workshop of thrown accents (`corpus/boomerang.html`: taps to 50, the ways a throw travels) and THE
  ARRANGEMENT PAGE (`corpus/boomerang_arr.html`: blocks of stem and accent, a part made at once after a change, a volume for any
  block, the whole on a button). — tool · XK-196 · XK-211 · XK-242
- **HX-32** THE COMPOSER SCORE FOR ELECTRONICS: ten lanes, the materials drawer and its filter, the waveform, the marquee and the
  split (`docs/COMPOSER_SCORE_ELECTRONICS.md`). About 17,000 lines of dead instrument code still sit in `score/public/composer.html`. — tool · fix
- **HX-33** THE BEATING AND TUPLET TOOLS (`docs/BEATING_TOOL.md` · `PHASE_TOOL.md` · `TUPLET_WORKSHOP.md`). Their four pitch readings
  were never checked against another method. — tool · KNOWN, NOT FIXED
- **HX-34** REAPER BESIDE THE SCORE: sessions and clips written by script (`tools/reaper_session.py` · `reaper_clips.py`); a render
  asked of the open Reaper from the command line (`tools/space8_render.ps1` with its lua, which now lifts other solos and puts them back). — tool · §253

**→ 8 the deliverables pipeline — SPACE**
- **HX-35** THE RING OF 8, whole: the layout as data (`bank/space.json`) · his rule (a place 0 … 1 becomes 0 … 360; a move from
  side to side goes in front AND behind; "round" runs the circle: XK-246 · XK-247) · a tool for each material
  (`tools/cm_bank.js --ring` · `corpus/curtain_four.html &ring=1` · `tools/curtain_ring_hold.js` · `tools/curtain_ring_fx.js` ·
  `renderRing` · `tools/boomerang_ring.js`) · the mix (`tools/curtain_opening.js --ring`) · the headphone copy through Reaper. — tool · §263 · §264
- **HX-36** THE LESSON OF THE STAND-INS: a stereo file copied onto the left and right speakers is not an 8-channel piece. Say at
  once when a material is a stand-in; make space as each material is made, not at the end. — lesson · §263
- **HX-37** What is still an approximation in the ring: the curtain's dense layers placed a layer at a time, not a grain at a
  time; the effects run a speaker pair at a time; nobody has heard it on eight speakers. — fix · §264

### LATER (9)

- **HX-40** THE HYBRID MODULATOR (clips of several stems end to end as one modulator, each with a home; a canon): planned, never
  built; his question on overlapping clips unanswered. — feature · XK-139
- **HX-41** THE SPEED CURVE of the read head: a plan, parked. — feature · XK-38 · `docs/GRANULAR_WORKSHOP.md`
- **HX-42** The curtain made a GRAIN at a time round the ring (`granular_stem.py`, the place of a grain), and effects that cross from
  front to back. — feature · HX-37
- **HX-43** The page's live player rounds its highest peaks; a clip with phrasings plays 12 dB softer live. — fix · KNOWN, NOT FIXED
- **HX-44** The arrangement page's part differs from the whole in its first 90 ms where a stem is cut at the part's first sample;
  the cause not found. — fix · this chat
- **HX-45** Three corpus tools and `tools/master.py` still default to 48000. — fix · KNOWN, NOT FIXED
- **HX-46** Names and descriptions for the recipes R1 … R16 (the buttons' names are the AI's); "type a time" on the score's time box. — feature · journal OPEN AT SESSION END
- **HX-47** `renderRing` takes about ten minutes for 82 throws in a hidden browser pane. — fix · §264
- **HX-48** A PIANO SOLO WITH ELECTRONICS THAT IS LIKE A DUET: his idea for another piece, kept in the composition journal (CJ-6). — a pointer only
