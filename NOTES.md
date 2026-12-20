# Notes to resume

Last worked on: 18 December 2026.

## Why this exists

Videos and tabs go too fast, and the neck is often shown the wrong way round. The goal is to learn the Hotel California solo a few notes at a time.

- Version 1 waited on each note with no tempo. That was not what was wanted.
- Version 2 (this one) loops a selected group of notes in time, with a tempo slider.

## Where it stands

Working, and checked in a browser:

- range selector (bar, tab, group size, note numbers), looping, tempo, pause before repeating
- changing the range while it plays
- text tab and Guitar Pro import, using small samples made for the test
- PDF import, with the Hotel California solo from GuitarMusicTheory.com (5 pages, 41 bars): every bar adds up to 4 beats, and all 413 numbered notes and chords have the pitch written on the staff above them
- Guitar Pro rhythm, including triplets, and the original tempo
- fixing notes, flipping the neck, phone width
- drums (2026-12-18): the three recorded hits load, and every hit of the four beats lands where the bar says, measured on a test solo with rests at the start of bars, triplets, and loops that start in the middle of a bar. Stop silences them
- more drum styles (2026-12-18): bossa nova, latin rock and jazz brushes. Their twelve recordings load from the web, and every hit lands where the bar says (the two-bar bossa figure and the swing taps included), measured on a GuitarSet piece at 45 and at 180 beats a minute. The stir of the brush lasts one beat at any tempo. Stop silences them. The stand-ins made without internet give a sound for every hit
- bass (2026-12-18): the nine recorded notes load and are in tune (within 4 cents), the four lines play the right notes at the right place in the bar (also with the shuffle, a loop that starts in the middle of a bar, and a key chosen by hand), and Stop silences it
- bass on the chord of each bar (2026-12-18): over the whole warm-up it plays Bm F# A E G D Em F#, one chord a bar, with the minor third and seventh in the minor bars; the pause after the loop stays on the last chord; a key chosen by hand holds for the whole loop. On the 180 GuitarSet solos the chords read from the file are the written chord of the bar for 96.7% of 2633 bars (the rest are bars with hardly a note, which keep the chord before)
- a solo with its chords (2026-12-18): the tick in the Load box (picked from the solo or from the chords, a folder connected afterwards, a twin missing from the folder, a range of bars), two fretboards, the switch in its three positions, the loop kept on the same stretch of the piece when switching, the pair kept after a reload, both recordings removed with the solo. With the app's own guitar every chord lands where the recording has it (within 2 ms, measured on Rock 1 in C# and on Jazz 2 in Bb); with the real recordings the two are laid over each other and slowed as one sound of the right length. Stop silences everything

- the keyboard as the sound (2026-12-19): with a pretend MIDI keyboard in the browser, the guitar, drums and bass notes go out on channels 5, 4 and 10 (the chords of a solo-with-chords on 6), timed to the millisecond at 60 bpm, sent 0.12 to 0.19 s ahead with their exact time; Stop sends all notes off and puts the wheels back; switching back to this computer sends nothing more; a keyboard held by another program says so

- the footswitch (2026-12-20). On the real pedal (it shows as Enya_NEXG_FS, Bluetooth LE, through a Realtek USB dongle), with a small listening program outside the browser: left alone it repeats one question a second and reports no switch; answered `20 xx 00` on `ffeb` it asks two more, then sends every press and release of its four switches (a write on `ffed` is refused for its length). In the page, with a pretend pedal in a test browser: the three answers byte for byte as the real pedal took them, a press, a long press, the actions that go on while held, a message in two pieces, two at once, a spoiled one, two switches together, the panel and its saving, nothing while the Load box is open, the pedal gone and back after failed tries, Stop looking, a refused or cancelled connection. Then from the page itself with the real pedal, connected through the browser's own Bluetooth list: tried by its owner the same day, who said it works.

Not checked yet:

- the keyboard as the sound on the real Yamaha: the voices (General MIDI numbers: guitars 29, 27, 24; bass 33; kits 0, 8, 16, 40), the drum notes (the brush stir is note 40, a guess), bends and slides with a wheel range of 12 set by RPN, vibrato by modulation, and whether the keyboard and the recording from the computer's sound card are heard together (the MIDI times follow the audio output time, `getOutputTimestamp`)

- the footswitch: which printed switch (FS1 to FS4) is which number of the panel; whether the browser connects by itself on a later visit; what the pedal's lights should show (one stayed on, blue, during the tests); whether the pedal goes to sleep; how it feels under a foot (a long press is 0.55 s, the repeat 0.26 s: `FS_HOLD`, `FS_AGAIN`).

- a real Guitar Pro file of Hotel California
- a PDF from any other source
- a `.jams` file that is not from GuitarSet
- the ringing notes and the guessed hammer-ons of the `.jams` files, by ear
- the real recordings by ear: how the slowed-down guitar sounds at 50 % and under, and through each Tone
- the real folder window of **Connect the folder of recordings**, and the folder being remembered at the next visit (tested with a stand-in folder; from a double-clicked page only that the browser offers the window and keeps the sound)
- how the new sound feels: the first one (a string made from noise) was called ugly and disturbing, so on 2026-12-17 it was replaced with recorded notes. Pitch, timing and brightness were measured; nobody has reported back after listening
- the two parts together by ear: nobody has listened to solo and chords at once, with the real recordings or with the app's own guitar (levels, and how the slowed mix sounds). Only the timing and the lengths were measured
- two fretboards on a phone: seen at a narrow width only on the test page, where the second one is below the first and the controls are a long way down
- touch dragging on a real phone
- the drums by ear: nobody has listened to the kit, the four beats or their level against the guitar yet. Only the timing was measured. The same holds for bossa nova, latin rock and jazz brushes: the patterns and every level (the stir against the taps, the congas against the kit) were set by numbers, never by ear
- the bass by ear: nobody has listened to it, to the four lines, or to its level against the guitar and the drums. Notes, pitch and timing were measured
- the key finder on the Hotel California solo
- the drums on a real tab: the place of the loop in its bar was checked on a made-up solo and the warm-up, not on the Hotel California PDF, a Guitar Pro file or a `.jams` piece
- the zoomed strip with a real hand: it was tried with mouse drags in a test browser only (2026-12-18)

## Next steps

1. Learn from the Hotel California PDF: load it and pick a part (A to E are Solo 1 to 5). The solo itself is not included here (`.gitignore` keeps PDFs out): only an original warm-up in B minor is.
2. Listen, and adjust the tones if needed (`TONES` in `index.html`: drive, low cut, treble, room).
3. Idea from the start, not built: listen through the microphone and wait for the right note. The claude.ai page cannot use the mic directly, so try it from a local copy served on localhost.

## Known limits

- Text tabs carry no rhythm. Note lengths are estimated from the spacing, rounded to a quarter of a beat.
- The footswitch is the Enya NEXG wireless footswitch only. It is neither a keyboard nor a MIDI device: it talks to its guitar, and the page plays the guitar's part (the comment above `FS_SVC` in `index.html` says what was read on the real pedal; the message format is the one of the Enya guitars, described by the project lounya/enya-panel on GitHub). The last byte of a press message is not understood (99, then 86, 85: its battery, perhaps). Web Bluetooth exists in Chrome and Edge, not in Firefox or Safari.
- PDF import needs a PDF saved from a tab program. It knows the shapes of the symbols in the one PDF it was made with; another program may draw them differently. Scans can't be read. It assumes standard tuning, one voice and treble clef, and the tempo is not read.
- In a PDF, a bend arrow is drawn across the whole note, so it doesn't say how fast to bend. The app uses its usual quick bend.
- `.jams` files (GuitarSet: 360 short recordings, solos and chords, kept in `annotations/`) say which string and pitch was played and when, not how. The timing is the player's own, in beats of the file's tempo, never snapped to a grid. A pitch that settles on another fret inside one note is read as a hammer-on or pull-off when it is quick, as a bend or a slide when it is slow: a guess. Notes less than 45 ms apart are one strum. Checked on all 360 files: 62,474 of 62,476 notes land on their string at their time.
- The real recordings (2026-12-18): the GuitarSet audio folders (`audio_hex-pickup_debleeded` = `<piece>_hex_cln.wav`, `audio_hex-pickup_original` = `<piece>_hex.wav`, 360 files each, six channels, one per string; in git since 2026-12-18, pushed in parts of under 2 GB) carry the sound of each `.jams` piece under the same name. The cleaned one is taken first. The six strings are added into one channel and kept in the browser's own storage (IndexedDB `solo-stepper`, about 2.6 MB per 30 s), so a loaded piece keeps its sound without the folder. A page opened by double-click cannot read a folder by itself: the user connects it once (`showDirectoryPicker`, the handle kept in IndexedDB; a plain folder chooser where the browser has none), or picks the `.wav` by hand.
- Playing a recording slower: the loop is stretched as one piece of sound (`stretch`: overlapping windows, each laid where it best matches the one before), started on the same clock as the click. The 55 ms around each note start are copied as they are, so picks stay sharp and land on their note; the ringing between is stretched. Measured on three pieces at half speed: every pick within a few ms of where the original has it, pitch unchanged. With **Timing: even** each note is played at its own speed in its beat. Each step keeps `t`, its time in the recording; a solo loaded from `.jams` before 2026-12-18 has none and must be loaded again to get its sound.
- Drums count four beats in a bar, whatever the tab says. The beat starts again with each repeat of the loop, at the place in the bar where the loop starts (`barBeat`). That place comes from the time of the note in a `.jams` piece; elsewhere it is worked out from the bars around the loop, which is right when they hold four beats and several start on beat 1. A text tab has no rhythm, so there it is counted from the first note of the bar. `.jams` pieces are taken to start on beat 1 at time 0. A row of a beat can be two bars long (the bossa figure); it starts again with each repeat of the loop. `swing` on a beat makes the bass play its off-beats late (shuffle, jazz brushes). A hit that goes on (`long`, the stir) is a slice of one beat cut anywhere from a nine-second recording, with a swell. When a loop starts a hair after the bar line (a played note, in a `.jams` piece), the drum hit on that bar line is not played the first time round.
- The bass plays on one chord a bar (`barChords`), never two. A GuitarSet piece carries its written chords (`ch` on each note, set by `fromJams`; a piece saved before 2026-12-18 has none until it is loaded again). Everywhere else the chord is a guess: the key the notes of that bar fit best, each note by the time it sounds in the bar, the whole loop counting a little. The guess is good when the solo plays the notes of the chords, as the warm-up does, and poor on improvised lines: with the written chords taken out, it names the right chord note for 30% of the bars of the 180 GuitarSet solos, hardly more than staying on the key note of the loop (29%). A wrong guess still fits the notes of its bar; it is just not the chord of the song. A minor chord and the major chord with the same notes are easily taken for each other. Chords written in a Guitar Pro file are not read. `guessKey` (the key of the whole loop) is only the starting chord now, for a bar with hardly a note at the start of the loop. Measured on the 180 GuitarSet solos, whole piece: the key note is the one in the file name for 123, a key with the same notes for 22, a key a fifth away for 19, and something else for 16. The Key list overrides the guess. The lines count four beats in a bar, like the drums.
- Guitar Pro import reads the first voice only, uses one tempo for the whole song, and does not play out repeats.
- Muted (x) notes are left out.
- Suggested fingers are calculated, not taken from the file.

## How the code is laid out

Everything is in `index.html`, with a comment heading above each part of the script:

| Part | Main functions |
| --- | --- |
| text tab | `parseText`, `scanLine` |
| Guitar Pro | `fromScore`, `loadAlpha` |
| recordings | `readWav` (any channel count to one), `stretch`, `slowed` and `recLoop` (the loop at the practice tempo), `recSlice` (one step), `keepRec` / `loadRec` / `dropRec` (browser storage), `scanDir` / `openLib` / `libSound` / `showLib` (the connected folder), `listPieces` / `pickPiece` (the list of pieces under their real names, with its search and filters), `showReal` / `addRec` (the tick and the button on the page) |
| JAMS | `fromJams` (strings, strums, lengths, ringing notes), `jamsNote` (cuts a note where its pitch settles on another fret), `jamsParts` and `jamsName` (the file name read as style, tune, tempo, key, solo or chords, player; `JAMS_TUNE`: the 1, 2, 3 after the style are a 12-bar blues, Autumn Leaves and Pachelbel's Canon, checked on the chords written in the files) |
| PDF | `pdfShapes` (what is drawn), `pdfGlyphs` (names each symbol by its shape, from `GLYPHS`), `pdfRows` (staff and tab), `readRow` (rhythm from the staff, frets from the tab), `fromPdf` |
| fingers | `setFingers` picks the fingering with the least hand movement |
| state | `S`, saved in localStorage under `solo-stepper-v1`; `upgrade` converts older saves |
| sound | `TONES` (warm lead, clean electric, nylon), `loadTone` fetches the recorded notes, `amp` is the drive, speaker and room, `sing` plays a note with its bend, slide or vibrato. Hammer-ons, pull-offs and slides carry on from the ringing note instead of picking again. `pluck` is the made-up string used without internet |
| drums | `KIT` (each hit: its file, its level, and 1 for a sound that goes on, the stir of the brush), `MADE` (how each hit is made without internet), `BEATS` (each beat as figures: how hard every part of the bar is hit), `loadKit`, `madeDrum` (the kit made here, without internet), `barBeat` (where the loop starts in its bar), `beat` (the hits of one step), `hit`, `drumsOff` |
| bass | `BASS` (the nine files), `LINES` (each line as letters: which note of the chord on every eighth of the bar), `fit` (the key a set of notes fits best), `loopNotes` and `guessKey` (the key of the loop), `barChords` (the chord of each bar of the loop), `chordsOf` (those, or the one key chosen by hand), `chordsLabel` (the text in the Key list), `chordCode` (a chord name of a .jams file), `loadBass`, `bassNote` (one note at a time; made here without internet), `bassLine` (the notes of one step), `bassOff` |
| the loop | `tick` queues notes about 0.12 s ahead on the audio clock |
| my keyboard | `CH` (channels), `GM_TONE` / `GM_KIT` / `GM_DRUM` (the keyboard's sounds and drum notes), `midiReady` (asks the browser, finds and opens the keyboard), `msetup` (sounds, wheel range, volumes), `mq` / `mflush` (every message waits in `MQ` and is sent 0.15 s ahead with its time, so it can still be taken back), `mnote` (one voice: a string or the bass), `midiSing` / `midiHit` / `midiBass` (called first thing by `sing`, `hit` and `bassNote` when `kbd()`), `midiStop` |
| footswitch | `FS_DO` (what a switch can do), `FS_START` (the usual four), `S.foot` (press and long press of each switch), `fsConnect` (the browser's Bluetooth list, then the connection), `fsLost` / `fsAgain` (a pedal that went away is looked for), `fsFeed` (cuts what arrives into messages and checks them), `fsGot` (answers the pedal's questions, reads the switches), `fsDown` / `fsUp` (press, long press, repeat), `fsBuild` / `fsShow` (the panel) |
| solo with chords | `twinOf` / `findTwin` / `pairOn` (the tick of the Load box), `altView` (the other part over the same stretch of the piece, found by the time of its steps: `stepT`), `altLine` (its notes inside one step of the loop: shown, and played when both are heard), `singAlt` / `hushAlt` (its own ringing strings, `live2`), `setPart` (the switch), `showParts`, `neckInto` (one fretboard; `drawNeck` draws the first, `drawAlt` the second), `recSrc` (the recording to play: one part, or the two laid over each other), `recMiss` (recordings still to fetch) |
| drawing | `drawNeck`, `drawOver` (the strip of notes, the whole-solo bar above it and the zoom line), `drawTab`, `mark` (what changes on every note) |
| the strip's view | `viewOf` (pixels per note and first note shown, kept per solo in memory, not saved), `zoomBy`, `zoomLoop`, `panTo`, `follow` (brings the loop or the playing note back in view unless the user scrolled away: `roam`) |

A solo is `{name, tuning, steps, a, b, i, bpm, tempo}`. A solo loaded with its chords also has `kind` (what `steps` are: `solo` or `comp`), `alt` = `{steps, rec, kind}` (the other part) and `part` (what is heard: `solo`, `comp` or `both`). `steps` is always the part the strip and the loop follow: choosing Chords swaps `steps` and `rec` with `alt` and moves `a`, `b`, `i` to the same seconds of the piece (`alt.was` remembers the loop left behind, to come back to the very same notes). The two files of a GuitarSet piece share one clock (same length, same beat grid, checked on five pairs), which is what makes this work; a chord struck up to a fifth of a beat before the first note of the loop counts as in the loop (`nearT`). `a` to `b` is the loop and `i` is the current note. `key` is there only when the key was chosen by hand: 0 to 11 for C to B major, 12 to 23 for C to B minor. A step of a GuitarSet piece has `ch`, the written chord at that note, numbered the same way. Each step has a length in beats `d`, its notes `n`, and `l` when a rest cuts it short. A note has `ring` (beats) when it sounds on over the next steps. A solo from a `.jams` file has `rec`, the name of its piece, and each of its steps `t`, its time in the recording in seconds. In a note, `s` is the string (1 is the thin e), `f` the fret, `fg` the finger, `in` how it starts (`h`, `p`, `s`, `t`), and `bend` the bend in semitones.

## Online copy

A private copy of the page is also kept on claude.ai. Pushing to this repo does not update it: ask Claude to update that page from `index.html`.
