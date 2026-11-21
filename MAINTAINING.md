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

- **Content security policy** (meta tag): `default-src 'none'; script-src 'self' https://legilly.com;
  style-src 'self' https://legilly.com; img-src 'self' data:`. No inline scripts or styles, no third-party anything.
- The look is deliberately dark and IRC-like. Colors carry meaning: `--me` (you), `--god`, `--item`,
  `--quest`, `--good`/`--bad`; keep those distinct.

## Testing

No test suite. Serve the folder (`python -m http.server`), start a world, raise the speed in Settings
(60x) and watch events; check export/import of a save and a phone width.

## Shared code: navigation bar and colour themes

- One script and one stylesheet are shared by every legilly.com site. They live **only in the hub repo**
  (`LeGilly.github.io/shared/site.js` and `site.css`) and every site loads them from
  `https://legilly.com/shared/`, in `<head>` before its own stylesheet. A change there reaches every site
  within about 10 minutes of pushing the hub (GitHub Pages cache), with no commit in the other repos.
  So test a change on all four sites before pushing the hub: a mistake breaks every site at once.
- Each page says which project it belongs to: `<html data-lg-project="home|anime|halo|idlerpg">`
  (highlights it in the bar). `<html data-tp-dark-only>` keeps a site dark (IdleRPG).
- **The bar** (top of every page, 46 px, `--lg-bar-h`): home icon → hub; **Games** and **Tools** menus
  listing every project (current one highlighted); theme button on the right. The project list is
  `GROUPS` at the top of `site.js`. The bar replaced every "← All projects" link: don't add back links.
  Pages get `padding-top` for it from the start (`html.lg-bar-on`), so nothing jumps when it's drawn.
- **Themes:** the script reads the `legilly_theme` cookie (`theme.mode`, e.g. `purple.dark`;
  `Domain=legilly.com` so every subdomain shares it; localStorage elsewhere, e.g. localhost) and sets
  `data-theme` (blue, purple, teal, amber, rose) and `data-mode` (light or dark, System resolved) on `<html>`
  before the page draws. `site.css` defines `--bg --card --ink --muted --accent --accent-ink --line --tag
  --track --shadow` per theme and mode; site stylesheets don't redefine these.
- Text on an accent background uses `var(--accent-ink)`: white in light mode and for Blue in dark mode;
  dark text on the lighter dark-mode accents of the other themes.
- Dark-only rules are written as `:root[data-mode="dark"] …`, plus `@media (prefers-color-scheme: dark)
  { :root:not([data-mode]) … }` as a fallback without the script.
- How the palettes were made: the blue neutrals with only the hue rotated (same lightness, so the same
  contrast); accents chosen by calculation, with at least the old blue's contrast and at least as far from the
  dashboard's status colours as the blue is from "Plan to watch". Check any new theme the same way.
- Security rules: sites on legilly.com allow `script-src`/`style-src` `'self' https://legilly.com`; Anime
  Dashboard (anime.legilly.com) needs `https://legilly.com` listed for both.
- Here: the game is always dark (`data-tp-dark-only`) and keeps its own palette, overriding `site.css` with
  `:root, :root[data-theme][data-mode]`. Each theme only tints the panels and changes `--accent`, chosen to
  stay clearly apart from the event colours (`--me --god --item --quest --good --bad`), which never change.
  The app fills the window below the bar: `height: calc(100dvh - var(--lg-bar-h))`.
