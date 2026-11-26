# Bathroom Plan

A 3D planner for a bathroom renovation, built for the owner's in-laws to explore layouts on a phone or computer. The whole app is one file, `index.html`. There is no build step.

## What it is

- `index.html`: markup, styles and one inline script (about 2,400 lines).
- three.js r147 is loaded from jsDelivr as classic scripts (`three.min.js`, `OrbitControls`, `RoomEnvironment`, `RoundedBoxGeometry`, `Reflector`). Fonts come from Google Fonts. Everything else is drawn in code, including every texture (canvas textures made at start-up).
- The room comes from two hand-drawn sketches: 14 ft × 9′1″, 8′9″ ceiling, 4 ft double doors 6′3″ from the right wall, a floor-to-ceiling wall by the toilet, a 3 ft × 8″ block and an 18″ corner overhang (6′9″ clear) in the back left, two floor drains.

## Conventions

- Units are feet. `IN = 1/12`. Sizes the person edits are stored in whole inches.
- Plan coordinates: x runs along the back wall (0 to `W`), z from the back wall (0) to the door wall (`D`). Everything is built inside the `world` group, which is shifted so the room is centred on the origin.
- An item kind lives in `TYPES`: `size`, `limits`, `opt` (style choices), `build(it)`, optional `mats()` and `style(it)`. `build` returns a group whose origin is the middle of the footprint on the floor; local −z is the back (wall side).
- Structural choices call `setOpt` (rebuilds the item). Finishes call `setFinish` (repaints its materials only, so a colour picker can stay open).
- Call `touch()` before any change to the plan. It records an undo step and schedules the save.
- The page draws only when something changed. Anything that changes the picture outside a DOM event must call `invalidate()`.

## Where things are in the script

In order: constants and renderer, helpers, textures, option banks (floors, walls, cabinet finishes, countertops, tile, hardware), shared materials, room shell, plan-geometry helpers, mirrors, cabinet parts (`pull`, `front`, `doorRow`, `drawerRows`, `cabinetFronts`), builders (one per item kind), `TYPES` and `ORIGINAL` (the starting plan), item management (`createItem`, `rebuild`, `place`, `clashes`, `resize`), labels, pointer handling, views, colour picker, option panel (`itemPanel`, `roomPanel`, `bankPanel`, `savesPanel`), undo and saving, saved versions and plan codes, library thumbnails, frame loop.

## Saving

- Working plan: `localStorage['bathroom-renovation-3d']`, format `{ v: 4, items, floor, wall }`.
- Named versions: `localStorage['bathroom-renovation-3d-versions']`, up to 24, each with a small JPEG picture.
- Plan codes start with `BATH1.` and hold only what differs from a default item (`slimPlan` / `fatPlan`, `toCode` / `fromCode`). `#plan=<code>` in the address opens a plan; the "Copy a link" button shows only when the page is a top-level `http(s)` page.
- Plans from codes and links are untrusted input: `createItem` checks types, clamps sizes and cleans colours. Keep it that way.

## Things learned the hard way

- Never let two surfaces share a plane (it flickers from a distance). Thin layers that lie on a surface use the `ONTOP` polygon offset.
- Each piece of cabinet wood is a `wbox` with its own grain direction and offset: stiles vertical, rails horizontal, door panels vertical, drawer fronts horizontal.
- A solid-background scrolling box over the canvas made headless Chrome blank a strip of the 3D view; `.codebox` is kept slightly transparent for that reason.
- Dragging moves only the selected item; any other drag turns the view. This is deliberate, for phones.
- The mobile layout matters most. Check at about 390 × 800 as well as desktop.

## Testing

Open `index.html` in a browser. `window.__bath` exposes `items`, `select`, `resize`, `setView`, `camera`, `controls`, `clashes`, `toCode`, `fromCode` and `versions()` for checks from the console. Earlier checks ran in headless Chrome through Playwright, with the jsDelivr scripts served from a local copy of `three@0.147.0`.

## Hosting

- GitHub Pages: repository `torryscott/remodel` (public), branch `main`, root folder, at https://torryscott.github.io/remodel/. The address is case-sensitive, so the repository name is kept lowercase. `.nojekyll` is there so the files are served as they are. Pushing to `main` republishes the page within a minute or two.
- The same page is also published as a Claude artifact titled "Bathroom Renovation in 3D". That copy differs only in its `<title>`.

## Open items

- The Claude artifact still serves the version from before "Save / load" was added.
