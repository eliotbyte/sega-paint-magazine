# Sega Paint Magazine

Stories about Mega Drive games and their music, with the music in them: https://eliotbyte.github.io/sega-paint-magazine/

English and Russian. The songs play on an emulated YM2612 and SN76489 in the browser.

The code here is only the magazine. The sound and the drawing come from [sega-paint-engine](https://github.com/eliotbyte/sega-paint-engine),
the articles and the songs from [sega-paint-songs](https://github.com/eliotbyte/sega-paint-songs); they are
submodules here, in `engine/` and `songs/`, and `config.js` says where they are.
The songs can be opened and changed in the [editor](https://eliotbyte.github.io/sega-paint/).

## Run it

```
git clone --recurse-submodules --shallow-submodules https://github.com/eliotbyte/sega-paint-magazine
cd sega-paint-magazine
python -m http.server 8000
```

Then open http://localhost:8000/. There is no build.

## Take a newer engine or newer songs

```
git submodule update --remote engine songs
git commit -am "Newer songs"
git push
```

Every push to `main` puts the site together and publishes it (`.github/workflows/pages.yml`).
