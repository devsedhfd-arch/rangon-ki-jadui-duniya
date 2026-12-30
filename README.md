# رنگوں کی جادوئی دنیا

Two Urdu learning games for children on one page.

- **رنگ اور تحفے**: pop a balloon, open a gift box, then answer a question or do a fun activity. One gift in ten is golden and worth 2 stars.
- **جانور بوجھو**: ask up to 5 questions about a hidden animal, then guess it. Fewer questions, more stars.

Up to 12 players take turns. Questions and options are read aloud in Urdu. Works on phones.

## Run

Host the folder on any static site (GitHub Pages works). If `index.html` is opened straight from disk, the game runs but the recorded voice does not load.

## Files

| File | What it holds |
| --- | --- |
| `index.html` | The whole game. Effects, music and animal noises are made in the browser |
| `voice/` | Spoken lines in small MP3 packs, one per question and one per animal. Made with Google Gemini TTS |
| `voice.json` | Which pack, and which bytes in it, hold each line |

## Edit the content

All content is near the top of the script in `index.html`: `QUIZ` (the correct answer is always first), `PLAY`, `BEASTS` and `COLOURS`. A changed or new line has no recording until it is added to the voice files; until then the device's own Urdu voice reads it, if it has one.
