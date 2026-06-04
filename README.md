# Hop Runner 🟦

A tiny, friendly one-tap endless runner. Click or tap to jump over the blocks and sweep up the gold orbs. Survive as long as you can — your best score per level is saved in your browser.

Built as a quick "filler" game for screen-recording demos: zero login, zero ads, zero setup. Any age can play.

## Play

Just open `index.html` in any browser — that's the whole game. No build step, no dependencies.

Or play the hosted version once deployed (see below).

## How to play

- **Click / tap anywhere** → jump (Spacebar / ↑ also work)
- Tap again **in the air** to multi-jump (up to your level's limit)
- Grab the **gold orbs** for points — chaining several in one leap escalates the payout
- Dodge the red blocks; the longer you survive, the faster and taller they get

## Levels & speed

Pick a difficulty on the start screen:

| Level | Jumps | Feel |
|-------|-------|------|
| **Easy** | 1 | Slower, short single hurdles, no patches |
| **Medium** | 2 | Balanced, moderate escalating patches |
| **Difficult** | 3 | Faster, taller and bigger patches |

Then choose a **speed** (1× / 1.5× / 2×) to crank the pace on any level. All difficulty knobs live in the `LEVELS` config at the top of the script in `index.html`, so they're easy to retune.

## Tech

A single self-contained `index.html`: HTML5 `<canvas>` + vanilla JavaScript. No frameworks, no build tooling, nothing to install. High-DPI aware so it stays crisp in screen recordings.

## Deploy to Netlify

1. Push this folder to a GitHub repo.
2. In Netlify: **Add new site → Import an existing project** → pick the repo.
3. Leave build command empty and publish directory as the repo root. `netlify.toml` already sets this.
4. Deploy. Done.

You can also drag-and-drop the folder onto [app.netlify.com/drop](https://app.netlify.com/drop) for an instant deploy.

## License

MIT — do whatever you like with it.
