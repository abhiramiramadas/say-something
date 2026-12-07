# speakeasy.

**Tiny games for getting better at talking.** Open it for ten minutes, pick a square, speak.

### → [Play it](https://say-something-please.vercel.app)

[![Speakeasy home screen](docs/preview.png)](https://say-something-please.vercel.app)

## The games

| Group | Games |
|---|---|
| **Warm up** | Word Drop, Word Chain, Say It Better |
| **Think fast** | Impromptu, 30-Second Brain, Hot Take, Word Connect |
| **Speak** | Story Builder, Explain It, Keep Talking, Pitch It, Filler Killer |
| **Real life** | Interview Attack, Small Talk |

There's also a daily challenge, a "Surprise me" button, and a streak counter for the rounds you play each day.

## How it works

- One `index.html` file, no build step and no backend.
- Uses the browser's mic and speech recognition (where it's supported) to listen while you talk.
- Sound effects come from the Web Audio API, and your progress is saved in `localStorage`.
- Light, dark and auto themes, and it works on phones as well as desktop.

## Run it locally

```bash
git clone https://github.com/abhiramiramadas/say-something.git
cd say-something
open index.html   # or just double-click it
```

The mic only works on `https://` or `localhost`. If the browser blocks it, run `npx serve .` instead of opening the file directly.
