# Notes to resume

Last worked on: 17 December 2026.

## Why this exists

Videos and tabs go too fast, and the neck is often shown the wrong way round. The goal is to learn the Hotel California solo a few notes at a time.

- Version 1 waited on each note with no tempo. That was not what was wanted.
- Version 2 (this one) loops a selected group of notes in time, with a tempo slider.

## Where it stands

Working, and checked in a browser:

- range selector (bar, tab, group size, note numbers), looping, tempo, pause before repeating
- changing the range while it plays
- text tab and Guitar Pro import, using small samples made for the test
- Guitar Pro rhythm, including triplets, and the original tempo
- fixing notes, flipping the neck, phone width

Not checked yet:

- a real Hotel California file
- how it sounds: nobody has listened to the guitar sound, bends, slides or click and reported back
- touch dragging on a real phone

## Next steps

1. Get a Guitar Pro file of Hotel California, load it, and pick the solo guitar and bars. The solo itself is not included here: only an original warm-up in B minor is.
2. Listen, and adjust the sound if needed.
3. Idea from the start, not built: listen through the microphone and wait for the right note. The claude.ai page cannot use the mic directly, so try it from a local copy served on localhost.

## Known limits

- Text tabs carry no rhythm. Note lengths are estimated from the spacing, rounded to a quarter of a beat.
- Guitar Pro import reads the first voice only, uses one tempo for the whole song, and does not play out repeats.
- Muted (x) notes are left out.
- Suggested fingers are calculated, not taken from the file.

## How the code is laid out

Everything is in `index.html`, with a comment heading above each part of the script:

| Part | Main functions |
| --- | --- |
| text tab | `parseText`, `scanLine` |
| Guitar Pro | `fromScore`, `loadAlpha` |
| fingers | `setFingers` picks the fingering with the least hand movement |
| state | `S`, saved in localStorage under `solo-stepper-v1`; `upgrade` converts older saves |
| sound | `pluck` makes the string, `sing` plays a note with its bend, slide or vibrato |
| the loop | `tick` queues notes about 0.12 s ahead on the audio clock |
| drawing | `drawNeck`, `drawOver` (range bar), `drawTab`, `mark` (what changes on every note) |

A solo is `{name, tuning, steps, a, b, i, bpm, tempo}`. `a` to `b` is the loop and `i` is the current note. Each step has a length in beats `d` and its notes `n`. In a note, `s` is the string (1 is the thin e), `f` the fret, `fg` the finger, `in` how it starts (`h`, `p`, `s`, `t`), and `bend` the bend in semitones.

## Online copy

The same page is on claude.ai, private to the owner: https://claude.ai/artifact/RWcjEGKLNgM6TVkvhs66hq

Pushing to this repo does not update it. Ask Claude to update that page from `index.html`.
