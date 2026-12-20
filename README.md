# Guitar solo stepper

A page for learning guitar solos. Pick a group of notes and it loops them in time on a fretboard, at the tempo you choose.

## Run it

Open `index.html` in a browser. There is nothing to install or build.

It needs internet for six things: the fonts, the guitar sound, the drum sound, the bass sound, the Guitar Pro reader (alphaTab 1.3.1) and the PDF reader (pdf.js 4.10.38). The guitar sound loads when the page opens, the drums when you first choose a beat, the bass when you first choose a bass line, and each reader the first time you open such a file, from jsDelivr (the drums of the bossa nova, latin rock and jazz brushes beats come from GitHub). Text tabs work offline, with a simpler made-up string sound, made-up drums and a made-up bass.

The guitar and bass notes are recordings from [tonejs-instruments](https://github.com/Makefully-Studios/tonejs-instruments) (MIT licence on the packages).

The drums are three hits of the acoustic kit that comes with [Sonic Pi](https://github.com/sonic-pi-net/sonic-pi/tree/v4.5.1/etc/samples) (`drum_heavy_kick`, `drum_snare_hard`, `drum_cymbal_closed`), which its authors placed in the public domain (CC0). The originals are on freesound.org, by Zajo and menegass.

The bossa nova, latin rock and jazz brushes beats use two more kits, both in the public domain (CC0) too: [Virtuosity Drums](https://github.com/sfzinstruments/virtuosity_drums) by Versilian Studios (the soft kick, the soft hi-hat, the stick across the snare, the cowbell and the congas) and [Swirly Drums](https://github.com/sfzinstruments/karoryfer.swirly-drums) by Karoryfer Samples (the brushes: the stir on the snare, the taps, and the hi-hat closed with the foot).

If the browser blocks something when you open the file directly, serve the folder and go to http://localhost:8811:

```
python -m http.server 8811 --bind 127.0.0.1
```

After editing the page, do a hard refresh (`Ctrl+F5`), because the browser tends to keep the old version.

## Use it

1. **Load a tab**: a Guitar Pro file (`.gp`, `.gpx`, `.gp3` to `.gp5`), a PDF that shows notes on a staff with the tab under them, a recording annotated string by string (`.jams`, as in the GuitarSet collection), or a pasted six-line text tab. For `.jams` files, **Connect the folder of recordings** once (the folder that holds `annotations` and the audio folders): the pieces are then listed under their real names instead of the file names (style and tune, then key, tempo, solo or chords, and player: "Rock: 12-bar blues", "in A, 130 bpm, solo, player 02"), with a search box and two filters; pick one and **Play loop** plays the real guitar of that recording, slowed to your tempo without changing its pitch. Untick **Real recording** to hear the app's own guitar instead. Pick the guitar, then the section or bars.
2. **Choose the notes**: drag across the strip of notes to pick them, drag the ends of the blue range to change it, drag across the tab, or use `−` / `+` and Previous / Next group.
   In a long solo the strip shows only a part: zoom with the Zoom buttons, the mouse wheel or the `+` and `-` keys, and scroll by dragging the thin bar above it (the whole solo) or with Shift and the wheel. Holding a drag at the edge of the strip scrolls it.
3. **Play loop**, and set the tempo. Range and tempo can change while it plays.
4. **Drums** adds a beat under the loop: rock, slow rock with a busy hi-hat, half-time, shuffle, bossa nova (the stick across the snare plays the bossa figure over two bars), latin rock (cowbell and congas over a rock kit) or jazz brushes (the brush stirs on the snare and taps the swing figure), with its own volume. The beat follows the bars of the tab, so the kick stays on beat 1 wherever the loop starts, and it keeps going through the pause before the repeat. It counts four beats in a bar.
5. **Bass** adds a bass line that follows the chord of each bar of the loop: long notes, steady eighths, root and fifth, or walking, with its own volume. **Key** shows the chords it will play, in order (for example "auto: Bm | F# | A | E …", or "auto: B minor" when the loop stays on one chord), and changes when you move the loop. For a GuitarSet piece the chords are the ones written in its .jams file (load the piece again if you saved it before this was added). For any other tab they are a guess from the notes of each bar. Choose a key in the list and the bass stays on it for the whole loop, for that solo, until you set it back to auto. The bass keeps to the bars like the drums, and swings when the drums play the shuffle.
6. **A solo with its chords**: every GuitarSet piece was recorded twice, once as a solo and once as the chords under it. Pick either one from the list and the tick **Load its chords with it** (or **its solo**) brings the other half along. The page then shows two fretboards, the solo and the chords, and a switch **Play: Solo / Chords / Both**. On Solo or Both, the strip and the loop follow the solo and the chords fretboard follows along; on Chords, the strip and the loop follow the chords, on the same stretch of the piece. Both plays the two together, with the real recordings (the two laid over each other, slowed as one) or with the app's own guitar. The part that is not played is still shown.

7. **Sound on: my keyboard (MIDI)** plays the guitar, the drums and the bass on a MIDI keyboard plugged in by USB (made for a Yamaha PSR-E473), with its own sounds: overdriven, clean or nylon guitar after the Tone, the keyboard's bass, and a drum kit after the beat (rock, room, brushes). Bends and slides go on its pitch wheel, vibrato on its modulation. The three volume sliders set the keyboard's volumes. The real recordings stay audio: when the keyboard is also the computer's sound card, they come out of the same speakers. It needs Chrome or Edge, the page opened from http://localhost (the line above), and the browser asks once to use MIDI devices. Only one program can use the keyboard at a time: close Key Player first.

8. **Footswitch** (under the sound settings) lets the four switches of an Enya NEXG wireless footswitch drive the page over Bluetooth, hands on the guitar. As it comes: switch 1 plays or stops (long press: start the loop again), switch 2 goes to the previous group (long press: slower), switch 3 to the next group (long press: faster), switch 4 to the next note (long press: the previous note). Every press and long press can be given another action, and the choice is saved. It needs Chrome or Edge on a computer with Bluetooth: switch the pedal on, click **Connect the footswitch** and choose it in the browser's list. The number of the switch under your foot lights up in the panel, which also shows which switch is which. The pedal was made for the Enya NEXG 2 guitar and serves one of the two at a time: to use it with the guitar again it may have to be paired again from the guitar (Settings > Footswitch Pairing).

| Key | Does |
| --- | --- |
| `Space` | play or stop |
| `←` `→` | previous or next group |
| `↑` `↓` | tempo up or down by 2 bpm |

**Flip strings** and **Flip headstock side** turn the neck to match your own view. **Fix this note** changes the string, fret, finger, technique or length of a note.

Solos are saved in the browser only. They do not follow you to another computer, so load the tab again there.

See [NOTES.md](NOTES.md) for where the work stands.

## The recordings in this repository

`annotations` (360 `.jams` files), `audio_hex-pickup_debleeded` and `audio_hex-pickup_original` (360 `.wav` files each, about 11 GB together) come from **GuitarSet**: Q. Xi, R. Bittner, J. Pauwels, X. Ye and J. P. Bello, "GuitarSet: A Dataset for Guitar Transcription", ISMIR 2018. They are shared under the [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/) licence; the original dataset is at [github.com/marl/GuitarSet](https://github.com/marl/GuitarSet). They are not changed here.

## Licence

The page itself (`index.html`, the notes and the README) is under the MIT licence: see [LICENSE](LICENSE). The GuitarSet files keep their own licence (above), and the sounds, readers and fonts loaded from the web keep theirs.
