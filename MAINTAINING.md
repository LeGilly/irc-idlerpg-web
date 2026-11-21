# Maintaining IdleRPG Web

Notes for whoever works on this repo (including AI assistants). The README describes the game; this file
covers how it's built and released.

## How the owner works

- Changes are committed and pushed by the owner with GitHub Desktop, from `Documents\GitHub\irc-idlerpg-web`.
  An assistant writes files into that folder and suggests a one-line commit summary; it doesn't commit.
- Files on the owner's PC use Windows line endings (CRLF); keep them when editing (`.gitattributes`
  normalizes them to LF in the repo).
- Hub: https://legilly.com (repo `LeGilly.github.io`). Sibling projects: `anime-dashboard`, `ba-halo-game`.

## Layout

| Path | What it is |
|---|---|
| `index.html`, `style.css` | The page: an IRC-client look (channel, nick list, tabs, Settings) |
| `js/data.js` | Static data: names, flavour text, items (`IRPG_DATA`) |
| `js/engine.js` | The game engine (`IRPG`): rules, simulated bots, saving, catching up on time away |
| `js/ui.js` | Everything on screen and the typed commands |

Published by GitHub Pages from `main` at https://legilly.com/irc-idlerpg-web/.

## Releasing

1. Version is major.minor.patch: patch = fixes and small visual changes, minor = a new feature,
   major = a big change in what the game is or does.
2. Set it in `index.html` in three kinds of places: the brand label `vX.Y.Z` (top left), the
   "About · version X.Y.Z" heading in Settings, and every `?v=` (style.css and the three scripts).
3. Add an entry at the top of `CHANGELOG.md` (`## X.Y.Z · YYYY-MM-DD`, one short line per change).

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

- **Content security policy** (meta tag): `default-src 'none'; script-src 'self'; style-src 'self';
  img-src 'self' data:`. No inline scripts or styles, no third-party anything.
- The look is deliberately dark and IRC-like. Colors carry meaning: `--me` (you), `--god`, `--item`,
  `--quest`, `--good`/`--bad`; keep those distinct.

## Testing

No test suite. Serve the folder (`python -m http.server`), start a world, raise the speed in Settings
(60x) and watch events; check export/import of a save and a phone width.

## Colour themes (shared by all legilly.com sites)

- `theme.css` and `theme.js` are shared by the hub, Anime Dashboard, Who's that Halo? and IdleRPG Web and must
  stay **identical in every repo**: change them in one, copy them to the other three, and release each site.
- `theme.js` is loaded in `<head>` before the stylesheets. It reads the `legilly_theme` cookie (`theme.mode`,
  e.g. `purple.dark`; `Domain=legilly.com` so every subdomain shares it; falls back to localStorage elsewhere,
  e.g. localhost), sets `data-theme` (blue, purple, teal, amber, rose) and `data-mode` (light or dark, with
  System resolved) on `<html>`, and adds the theme button in the page's top-right corner, or inside an
  element marked `data-tp-slot`. `<html data-tp-dark-only>` keeps a site dark.
- `theme.css` defines `--bg --card --ink --muted --accent --accent-ink --line --tag --track --shadow` for each
  theme in light and dark, plus the button and panel styles. Site stylesheets don't redefine these.
- Text on an accent background uses `var(--accent-ink)`: white in light mode; dark text on the lighter
  dark-mode accents (all but blue).
- Dark-only rules are written as `:root[data-mode="dark"] …`, plus `@media (prefers-color-scheme: dark)
  { :root:not([data-mode]) … }` as a fallback without the script.
- How the palettes were made: the blue neutrals with only the hue rotated (same lightness, so the same
  contrast); accents chosen by calculation, with at least the blue's contrast and at least as far from the
  dashboard's status colours as the blue is from "Plan to watch". Check any new theme the same way.
- Here: the game is always dark (`data-tp-dark-only`) and keeps its own palette, overriding `theme.css` with
  `:root, :root[data-theme][data-mode]`. Each theme only tints the panels and changes `--accent`, chosen to
  stay clearly apart from the event colours (`--me --god --item --quest --good --bad`), which never change.
  The theme button sits in the top bar (`data-tp-slot`).
