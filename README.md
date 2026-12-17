# Guitar solo stepper

A page for learning guitar solos. Pick a group of notes and it loops them in time on a fretboard, at the tempo you choose.

## Run it

Open `index.html` in a browser. There is nothing to install or build.

It needs internet for two things: the fonts, and the Guitar Pro reader (alphaTab 1.3.1, loaded from jsDelivr the first time you open a Guitar Pro file). Text tabs work offline.

If the browser blocks something when you open the file directly, serve the folder and go to http://localhost:8811:

```
python -m http.server 8811 --bind 127.0.0.1
```

After editing the page, do a hard refresh (`Ctrl+F5`), because the browser tends to keep the old version.

## Use it

1. **Load a tab**: a Guitar Pro file (`.gp`, `.gpx`, `.gp3` to `.gp5`) or a pasted six-line text tab. Pick the guitar, then the section or bars.
2. **Choose the notes**: drag the ends of the range bar, drag across the tab, or use `−` / `+` and Previous / Next group.
3. **Play loop**, and set the tempo. Range and tempo can change while it plays.

| Key | Does |
| --- | --- |
| `Space` | play or stop |
| `←` `→` | previous or next group |
| `↑` `↓` | tempo up or down by 2 bpm |

**Flip strings** and **Flip headstock side** turn the neck to match your own view. **Fix this note** changes the string, fret, finger, technique or length of a note.

Solos are saved in the browser only. They do not follow you to another computer, so load the tab again there.

See [NOTES.md](NOTES.md) for where the work stands.
