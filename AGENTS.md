# AGENTS.md

Notes for agents working in this repo. Humans are welcome to read it too.

## What this is

A collection of browser games, one per subdirectory, each a remake of or homage to an older
game. Every game is also published as an artifact on claude.ai, but nothing in the repo links to it.
Each game was written from a single prompt, quoted in the README's Prompt column.

## Layout

```
<game>/index.html     the game page
<game>/models/        Poly Pizza models as base64 JS modules (xcom keeps them under public/; zelda has none)
<game>/CHANGELOG.md   generated from git history (xcom and zelda: public/CHANGELOG.md)
<game>/CREDITS.md     generated list of the game's models and their authors (xcom and zelda: public/)
screenshots/          <game>-1.jpg, -2.jpg, -3.jpg — used by the README table
README.md             one table row per game: name, description, prompt, screenshots
index.html            launcher page for GitHub Pages; builds its tiles from the README table at runtime,
                      and index.html#<folder> opens a single game's page instead of the grid
tools/changelog.mjs   regenerates every per-game CHANGELOG.md from git log
tools/credits.mjs     regenerates every CREDITS.md from the model files and tools/model-credits.json
tools/build-site.mjs  assembles _site/ (launcher + every game, Vite games built) for Pages
infra/leaderboard/    Terraform + Lambda handler for the shared online leaderboard
CHANGELOG.md          repo-wide changelog of notable changes by date, maintained by hand
.github/workflows/    pages.yml builds and deploys _site/ on push to main
```

Every 3D game also loads `models/*.js`: Poly Pizza GLBs wrapped as base64 modules
(`export default '<base64>'`), because artifacts do not serve `.glb`. Each model falls back to the
old hand-built geometry if it fails to load. Beyond that, five games have more files:

| Game | Shape |
| --- | --- |
| `xcom/`, `zelda/` | Vite projects: `src/`, `npm install && npm run dev`, `npm run build` writes `dist/` |
| `radio-rally-3d/` | ES modules under `src/`, no bundler; `tools/` has a build script and headless sims |
| `tide-breaker/` | ES modules under `src/` plus `style.css`, served straight from the folder |
| `polygon-wing/` | `index.html` plus plain `core.js` and `game.js`, no modules |

`node_modules/` and `dist/` are gitignored, so a checkout of `xcom/` or `zelda/` needs
`npm install` before it runs.

## Writing a new game

Single self-contained `index.html` is the default. It keeps the repo copy and the published
artifact identical, which matters because the artifact is what people actually play.

Start every new game file with:

```html
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>Game Name</title>
```

and put `[hidden]{display:none!important}` in the CSS. claude.ai's publish wrapper supplies a
charset, a viewport meta and that `[hidden]` rule, so a file missing them still works when
published but breaks when opened locally — text lays out 980px wide on a phone, and `el.hidden`
stops hiding overlays. Both bugs have happened here.

Other constraints that come from artifact publishing:

- **Scripts** load only from `cdnjs.cloudflare.com`, `cdn.jsdelivr.net/npm/`, `unpkg.com`,
  `cdn.tailwindcss.com` and `code.jquery.com`. **Stylesheets** only from `fonts.googleapis.com`.
  Everything else is blocked silently, so inline all other CSS and JS and embed assets as data URIs.
- Most 3D games here use three.js via an import map:
  `{"imports":{"three":"https://cdn.jsdelivr.net/npm/three@0.170.0/build/three.module.js"}}`.
  Polygon Wing predates that and uses the r128 UMD build from cdnjs.
- `localStorage` works but can throw; wrap reads and writes in try/catch, as the high-score code does.

## Touch controls are not optional

Every game must be playable on a phone. Two patterns are in use:

- **Own controls in the page** — a thumbstick plus action buttons, shown when
  `matchMedia('(pointer: coarse)').matches`. Most 3D games do this.
- **Synthesised key events** — on-screen buttons that dispatch the `keydown`/`keyup` the game
  already listens for. Tidebreaker, X-COM and Zelda do this; it suits a game whose input layer
  you do not want to touch.

Check a change on a phone-sized viewport before calling it done, including that the controls
are visible and that nothing scrolls sideways.

## Changelogs

The root `CHANGELOG.md` is maintained by hand. For a notable change, add a bullet under today's
date (`## YYYY-MM-DD`, newest first; add the heading if it's missing): a plain past-tense sentence
naming the game, with no commit hash and no trailing period.

Each game shows its `CHANGELOG.md` from the devkit menu (the `⋯` button, next to Fullscreen, FPS
counter and Debug log), or from `DBG.changelog(true)` in the console. The file is fetched relative to the
page, so it must ship alongside it. Run `node tools/changelog.mjs` after committing a change and
commit the regenerated files separately, so every entry points at a real commit hash. An entry's
detail comes from the commit body line that starts with the game's name (`- Rotgate: …`),
or from the body's first paragraph when the commit touched only that game. Name each game
that way in a commit that touches several of them.

## Model credits

Each game shows its `CREDITS.md` from the devkit menu next to Changelog, or from `DBG.credits(true)`.
`node tools/credits.mjs` writes it from the game's model files: each `models/<name>.js` must open
with a comment naming its Poly Pizza ID (`// <name>.glb (Poly Pizza <id>, see the README's Model
credits), …`), and `tools/model-credits.json` maps that ID to the title, author and licence shown on
the model's Poly Pizza page. When adding a model, add its row there, run the script (it fails on a
model it cannot credit), and add CC-BY models to the README's Model credits table too.

## Running and testing

```sh
cd <game> && python3 -m http.server 8080      # then open http://localhost:8080
```

There is no test suite. Games are checked by driving them in headless Chrome with
`playwright-core` (installed in a scratch directory, pointed at the installed Google Chrome),
tapping through to gameplay and taking screenshots. Emulate a phone with
`{ viewport: { width: 390, height: 844 }, isMobile: true, hasTouch: true }`.
Scripted checks (Node 22.12+; run `npm ci` in the folder first):

```sh
node tools/build-site.mjs                 # full Pages build; must finish "Built N games"
cd zelda && npm run validate              # map reachability
cd radio-rally-3d && npm run validate     # track geometry (tools/sim-race.mjs simulates a race)
cd xcom && npm run sim                    # headless battle simulations
node tools/changelog.mjs && node tools/credits.mjs   # regenerate; then check git diff
```

Watch for: JavaScript errors on load, a start button that leads to gameplay, the HUD updating,
and the player surviving a crash or wipeout without getting stuck.

## Artifacts

Each game is published at its own claude.ai URL. Keep those URLs out of the README and the launcher;
find a game's URL with the Artifact tool's `list` action (artifacts are titled after the game).

- Republish to the **same** URL after changing a game, so the published copy stays current.
- A game with extra files (its `models/` folder, `CHANGELOG.md`, `CREDITS.md`, Polygon Wing's scripts) publishes them alongside the page.
- Poly Pizza models are CC0 or CC-BY. Credit every CC-BY model in the README's Model credits table.
- Artifacts published from an earlier session must be read before they can be republished.
  A published page is wrapped in claude.ai's own `<html><head>…<body>`; strip that wrapper
  before republishing a patched copy, or the page ends up nested inside itself.
- Sharing and the version pin live in the artifact's Share menu and can only be changed by the
  owner. A pinned older version means viewers do not see new publishes.

## Adding a game to the README

The launcher parses these rows, so keep the cell layout exactly as below: the name in `**…**`
followed by `<br>` and the folder in backticks, and the screenshots as `<img src="…">` tags.
A new top-level folder with an `index.html` is picked up by `tools/build-site.mjs` automatically.

Add one row, in alphabetical order by display name, with all four columns filled in:
name and folder, description, the prompt quoted in `<i>"…"</i>` with only the description of the game kept: drop setup boilerplate
such as "create a new subdirectory", "webgl game", "update the readme" or "publish and push", but keep
the user's own words otherwise (typos included,
follow-ups after `<br><br>Follow-ups:`), and three screenshots at
`width="200"`. Save screenshots as `screenshots/<game>-1.jpg` through `-3.jpg`, around
1280×720, JPEG quality 85.

## Commits

Subject line in the imperative, a body explaining what changed and why, and this trailer:

```
Co-Authored-By: Claude Opus 5 <noreply@anthropic.com>
```

Commit and push only when asked.

## Safety

- Never commit secrets. AWS credentials stay in the environment; `terraform.tfvars`,
  `*.tfstate` and `.terraform/` are gitignored and must stay that way.
- `LB_URL` in the games is a public endpoint, not a secret, but don't point it at a deployment
  you don't own.
- Don't edit generated files by hand: the per-game `CHANGELOG.md` and `CREDITS.md` files.
