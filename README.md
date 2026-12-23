# VOID.OS — Audio System

> This is a soundtrack album you can also read.

## What is VOID.OS?

Somewhere inside an ordinary office, the universe is coming to an end.
Unfortunately, everyone still has to come to work.

**VOID.OS** is the audio arm of *Void Saga*: fourteen audio modules
(`AUDIO_00`–`AUDIO_13`) — thirteen recordings, since `AUDIO_00` and `AUDIO_01`
share one — that also work as a reading machine. Music, timing and story share
one screen: two interconnected novels (68 narrative entries), synchronized
lyrics, reactive visuals, and a collection of documents concerning events that
may or may not have occurred.

There are machines learning how to pray. Ancient entities operating through
modern infrastructure. Contracts nobody remembers signing. People trying to
survive another working day.

Live: **https://voidstory.rimbamakna.com/**

This repository is the **offline mirror** — the whole VOID.OS experience in a
folder you can carry, open with Chrome, and run with no internet and no server.

## Download

**[Releases](../../releases)**

| Edition | Date | Archive |
|---|---|---|
| Offline Edition 04 | 23 Dec 2026 | `VOID.OS-Offline-v4.zip` (103 MB) |

Releases here are **editions, not finals**: audio and visual detail can be
revised in a later edition. Each edition stays available as it was. Notes and
checksums for every edition: [RELEASES.md](RELEASES.md).

SHA-256 for Edition 04:

```
6f7f49f0fe054017a94b381892659519d5ce339778ccb50d26a5eaa6d3ce9ee2  VOID.OS-Offline-v4.zip
```

The archive lives in Releases, not in git history — this repository only holds
the reading material around it.

## Run it

1. Extract the whole folder.
2. Double-click `BOOT.html` (Chrome).
3. Keep `audio/` and `system/` next to `BOOT.html`.

`SYSTEM BOOT` starts from the beginning. `BROWSE AUDIO` lists the modules —
`AUDIO_00` and `AUDIO_01` share one recording. While the music plays, `STORY`,
`BAB` and `TIMER` open the reader on the same screen; `EXIT` is always there.

## What is inside

- `BOOT.html` — shell, reader, and the story text (the story is in Indonesian)
- `audio/` — 13 files, 320 kbps MP3
- `system/` — player, stylesheet, assets
- `README.txt` — the short version of this page, inside the folder, with the track list
- `LICENSE.txt` — the full CC BY-NC-SA 4.0 text, inside the folder
- `LICENSE-CODE.txt` — MIT license for the player code, inside the folder

Not inside: stems, project files, the AI fork, the server gallery, working
notes, credentials.

## Known issues

- Some events may appear to repeat themselves.
- Familiar people may return under different circumstances.
- The system may request an upgrade.
- Certain decisions cannot be reversed.
- Doing nothing may produce consequences.
- Some songs may become unnecessarily catchy.
- The ending contains an additional ending.

These behaviours are intentional.

## License

Audio and story text: **[CC BY-NC-SA 4.0](LICENSE)** —
download, listen, read, share, remix, translate, build on it: non-commercial,
share-alike, with credit.

Attribution: **Alianakana**.

The player code (`BOOT.html` scripting, `system/player.js`, `system/style.css`)
is licensed under the **[MIT License](LICENSE-CODE)** — take it apart, fork
it, build your own player.

## Links

- Album: https://voidstory.rimbamakna.com/
- Novel: https://voidsaga.mataide.com/
- The Black Ledger: https://rimbamakna.com/the-black-ledger/
- Sigil OS: https://rimbamakna.com/sigil-os-menatap-akhir-semesta-dari-balik-kacamata-hitam/
- X: https://x.com/alianakana
- Instagram: https://www.instagram.com/alianakana/

```
Participation is voluntary.
Consequences persist.
Exit is always available.
```

Stories may travel. Trauma must not.
