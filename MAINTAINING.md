# Maintaining IdleRPG Web

> **Start with the hub's `MAINTAINING.md`** (repo `LeGilly.github.io`, or
> https://github.com/LeGilly/LeGilly.github.io/blob/main/MAINTAINING.md): how the owner works, versions and
> releases, the rules every site follows, and the shared navigation bar and colour themes.
> This file only covers what's specific to IdleRPG Web.

## Layout

| Path | What it is |
|---|---|
| `index.html`, `style.css` | The page: an IRC-client look (channel, nick list, tabs, Settings) |
| `js/data.js` | Static data: names, flavour text, items (`IRPG_DATA`) |
| `js/engine.js` | The game engine (`IRPG`): rules, simulated bots, saving, catching up on time away |
| `js/ui.js` | Everything on screen and the typed commands |

Published by GitHub Pages from `main` at https://legilly.com/irc-idlerpg-web/.

## Releasing

- Version: `index.html`, three kinds of places: the brand label `vX.Y.Z` (top left), the "About · version X.Y.Z"
  heading in Settings, and every `?v=` (style.css and the three scripts).
- Windows line endings (CRLF) on the owner's PC.

## Game rules and numbers (`engine.js`)

- Rules follow the original #G7 IdleRPG (idlerpg.net) as closely as a single-browser game allows.
- A new world has `BOT_COUNT` 30 simulated players; newcomers join at `JOIN_RATE` 2 per game day,
  tapering to 0 at `MAX_BOTS` 100. Time away is simulated on return (capped by `MAX_CATCHUP_STEPS`).
- Saves live in `localStorage` under `irc-idlerpg-web-save-v1`. The save object has its own
  `version: 1` field: that's the save format, unrelated to the site version. If the format changes,
  bump it and migrate old saves instead of breaking them.
- **Saves are plain data.** `importSave` only accepts JSON with a `players` array containing the player;
  never `eval` or execute anything from a save (an earlier version was fixed for this).
- No penalties: nothing the player types counts against them (README promise).

## Constraints

- **Content security policy** (meta tag): `default-src 'none'; script-src 'self' https://legilly.com;
  style-src 'self' https://legilly.com; img-src 'self' data:`. No inline scripts or styles, no third-party anything.
- The look is deliberately dark and IRC-like. Colors carry meaning: `--me` (you), `--god`, `--item`,
  `--quest`, `--good`/`--bad`; keep those distinct.

## Testing

No test suite. Serve the folder (`python -m http.server`), start a world, raise the speed in Settings
(60x) and watch events; check export/import of a save and a phone width.

## Shared bar and themes: what's specific here

- The game is always dark (`data-tp-dark-only`) and keeps its own palette, overriding `site.css` with
  `:root, :root[data-theme][data-mode]`. Each theme only tints the panels and changes `--accent`, chosen to
  stay clearly apart from the event colours (`--me --god --item --quest --good --bad`), which never change.
- The app fills the window below the bar: `height: calc(100dvh - var(--lg-bar-h))`.
