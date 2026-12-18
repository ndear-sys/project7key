# Project 7 Key

A seven-key rhythm game that runs in the browser, plus a chart editor.

- `index.html` is the game
- `chartstudio.html` is the chart editor
- `songs/songs.json` lists songs that appear in the game's song library (see below)

## Adding songs
1. Zip a song folder (the chart `.bms`/`.bme` file plus its audio files). The Chart Studio's Export zip button makes one for you.
2. Upload the zip into the `songs` folder.
3. Edit `songs/songs.json` and add an entry, for example:
   `[{"name": "My Song", "zip": "my-song.zip"}]`

Only add music you have the right to share.
