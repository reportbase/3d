# 3d: notes for Claude

A 3D shape studio in one page, served by GitHub Pages at
https://reportbase.github.io/3d/. The owner works through Claude Code: changes go
on a branch, as a PR, and the owner merges. Merging to `main` publishes.

This file holds the rules: what each file is, what a change must not break, how to test.
The dated notes of what was built and why (the names to search for in `3d.html`, the numbers
measured) are in `docs/`, by part; **read the one for the part you are about to change**:

| Working on | Read |
| --- | --- |
| a part: the height kernel, sections and corners, the way up, placing, part kinds, extruded parts, the radius, the mesh, the file formats | `docs/parts.md` |
| describe it, look & fix, pictures, the prompt, the gateway | `docs/describe.md` |
| scenes: terrain, water, areas, types, placement rules, levels of detail, surface detail, prefabs and the library, walk and fly, the wander view | `docs/scenes.md` |

When a change adds something a later session would need to know, put the rule here in a
line and the account of it in the `docs/` file, dated, in the voice those have.

## Files
- `3d.html`: **the studio, the file to edit.** One self-contained page with no
  build step; keep it that way. Its scripts, in order:
  1. **tvf-core**, copied unchanged from draw (the top of draw's `tvf-core.js`, which
     `draw.html` loads; it used to be inlined in `draw.html`)
  2. **the SVG importer**, copied unchanged from draw's `svg-import.js` (which `draw.html`
     loads; it was in `draw.html` until 12 Nov 2026), and **the `.tvf` reader**, copied
     unchanged from draw's `tvf-reader.js` (moved out of `draw.html` the same day)
  3. **the rung engine** (cascade, kernels, presets, brushes, `.tvf3d` forward
     transform), from classic.html, nearly unchanged
  4. **the studio app**: parts, editors, tools, files, examples
- `classic.html`: the previous editor, kept whole and still linked from the
  studio's advanced panel. Change it only to fix it.
- `situations.html`: five ways to observe (0 to 4), from wander's papers (SPN §2.1, as the
  owner regrouped it on 6 Oct): 0 nothing; 1 and 2 the mathematical views, an equation and an
  array, not pictures; 3 the apple in the hand; 4 a molecule in an endless apple, the others
  arriving one at a time. A slideshow: each frame has one expression and nothing else; keep it
  that way. Linked from the advanced panel.
- `index.html`: forwards `/3d/` to `3d.html`.
- `assets/`: **the library** (17 Nov 2026, Tom: "i want to use 3d repos assets in the games repos", "wander uses 3d
  assets to", "could we browse the 3d objects in global footer in the 3d editor?"): the objects the studio, games and
  wander share, each a `.tvf3d`, with `index.json` (name, file, kind, from, parts, thumb) and `thumbs/`, both
  **generated**: after adding, changing or removing a file there run `npm run library` (`tools/library.mjs`, which
  opens each in the studio; `LIBS_DIR` as the tests take it), or `npm test` fails. The studio's Library button
  (`#bLib`, THE LIBRARY, IN THE FOOT) lists them as tiles, under the bar since 22 Dec 2026, and a tile adds the object (`importTvf3d`).
  A library tile is its picture, whole, with the name as its tip (`.ptile.pic`; "fill the icon with the object"); the
  pictures are 216px squares of the object alone, close.
  The first twenty-six are copies of games' `res/` props and wander's `res/` bodies; those pages still read their
  own folders. They are served from the same site, so they can read this one (`../3d/assets/`).

## Rules
- **The draw blocks are copies.** Each sits between
  `// >>> copied from draw.html, unchanged: NAME` and `// <<< end of NAME`.
  Don't edit inside them: fix the code in draw first, then copy it across.
  `tests/draw-sync.mjs` (the "Draw sync" check, also run weekly) fails when the
  copies no longer match draw's `main`.
- **The engine reads the global `state`.** `usePart(p)` points `state` at one
  part's cascade before any engine call (`evalFull`, `sculptOnce`,
  `drawStrokeTo` and so on). Engine code needing per-part data goes through that,
  not new globals.
- **Leaves in h** are placed and read through `leafH` and `hX`, never `(i + 0.5)/Nh`: the
  height kernel (`eng.hkernel`) differs by part, and old files keep whatever they saved.
- **A part's mesh** is indexed through `meshThetas` and `meshHeights`, not `j/NT`: sharp
  corners and sharp outline points get a column or a ring twice.
- **`EXS` is draw's outline rules written again**, not a copied block: keep it agreeing with
  draw's `edgeCtrl`, `cornerArc`, `smoothTangent`.
- **One way up:** the section panel is the part seen from above. A drawing's y is turned to -z
  coming in and back going out to draw.
- **Part kinds:** `kindOf(p)` reads a part's kind (`lathe` or `extruded`) from its data, and
  everything that differs by kind goes through `PART_KINDS[kind]`. Don't test `p.extrude`
  outside the extruded kind's own code; add to the interface instead. The smoke test checks
  every kind answers the whole interface.
- **Extruded parts** have no cascade: sculpting, brush paint, hollow and patterns skip them.
  Every triangle is wound outward (the smoke test checks the mesh's volume).
- **A part's radius** is `core · outline · section(θ + twist·h) · taper·bulge + sculpt`
  (`baseRadius`, `radiusAt`). An untouched outline reproduces the core exactly. Keep that
  property.
- **File formats change compatibly.** `.3da` (old `3d-assembly` version 1 files still open)
  and `.tvf3d`, which games reads for chess pieces. `TVF3D-PARTS` (`buildPieceTVF3D`) is read
  by games in `parseTVF3D` / `buildPartsGeometry`: change the two together.
- **describe it** talks to the `login.tangent.workers.dev` gateway (the page holds no API
  key). If you add a part property, add it to the prompt (`SYS`), `opts` and `describeScene`.
  Every field of a reply is clamped before `partFrom` sees it. `MAX_OUT` and the gateway's
  `MAX_TOKENS_CAP` must move together.
- **Scenes:** scene data is replaced, never changed in place, so the undo history keeps
  references. A new rule goes in `place()`, `SCENE_SYS` (the prompt) and `ruleText`.
  `place()` is seeded, so a scene always comes out the same. A new scene material needs
  `onBeforeCompile = wanderFrag` to be banded. Anything flat and large must be an area.
  Nothing may cut a vertical cliff. `rungGrid` must agree with `radiusAt`/`colorAt`.
- **The interface is draw's** (15 Nov 2026, Tom: "Could we use the draw UI to replace the 3d UI?", then, of the first
  two steps, "this is all wrong. you must use the fish eye wrap around in the footer and toolbars. the draw program's
  UI must be copied. settings should be on the bottom footer bar"; DRAW'S CHROME and DRAW'S RING in `3d.html`):
  - The picture has the whole window. The top bar (`#bar`) is draw's ring of icon buttons (`makeRing`, with draw's
    `boma` maths and its numbers: a centred row when the buttons fit, the fisheye ring that wraps when they do not),
    each saying its name under it when pointed at; the menu's button (`#menuBtn`, pinned at the right) holds what is
    not a tool of the picture: object or scene, file, examples, describe, advanced (`#menuPop`). A new button on the
    bar needs a glyph in THE BAR'S GLYPHS.
  - The rings turn on the Cauchy (7 Dec 2026, Tom: "Switch to use cauchy in the toolbars in all applications, create an array
    of buttons.      The array of buttons is the physics."; THE CAUCHY IS THE STAGE at `RING_CAUCHY` in `3d.html`): where a
    ring turns, item k stands at the turn (k − f)·π/n, laid by its slope x = P·s at full size, the slopes by tangent addition
    from one tan(π/n) a layout and a drag read back by one arctangent; an item past the strip's ends is off (`ring-off`) until
    turned to. The 27 Nov line chart (DRAW'S RING, AS IT IS NOW) and its shrinking items describe 27 Nov to 7 Dec; the row when
    the items fit stands. A ring holds its items as an array (`buttons`): the play on the Cauchy's stage.
  - The foot is draw's strip, a ring of tiles, and it holds the values of the bar's button that is lit (`setFoot`,
    `footShow`, `FOOT_BTN`; `drawToolStrip` draws them): the parts (`#pstrip`, with add, duplicate, delete), a tool's
    values, the outline's, the section's kinds, the placement's, the history's pictures (`#hist`), and in a scene its
    shuffle, frame and prefabs. The lit button pressed again gives the foot back to the parts (the scene's tiles in a
    scene). A tile presses the panel's own button or sets its slider (`setS`, `mirror`), so the panels are still the
    code that acts; what was a slider is a few tiles, each a whole setting. A new control is a tile there.
  - A panel is no column: each `.sec` is a sheet that stands above the strip only when the strip's first tile asks
    (`more(id, name)`, `toggleSheet`; Escape or another button of the bar closes it). The sheets hold what tiles
    cannot: the outline and section to drag, the scene's types and rules.
  - A slider is a tile and a colour is a tile (16 Nov 2026, Tom: "Proceed with your recommendations", the sixth, finishing
    the move into the footer; THE PANELS' REST, IN THE FOOT in `drawToolStrip`): `dial(id, name)` makes a tile that says
    the panel slider's value and, pressed, stands that one slider above the strip (`#fdial`, `syncDial`, `dialId`),
    writing the panel's own; `pick(id, name)` is a tile that is the panel's colour picker. Sculpt's symmetry, mirror and
    clear, the bends, the brush's size and strength, the hollow's wall and floor, the section's numbers, and the placement
    (name, x, height, z, turn, tip, size, tall) are tiles, so the tool's panel and the placement's are not asked for as
    sheets. A new slider of a panel is a `dial` there.
  - The buttons are draw's chips (the same day: "the buttons on the toolbar and footer of 3d look bad and are not the same
    as the buttons in draw"; DRAW'S BUTTONS, `--chip-*`): 32px on the bar with a 17px glyph (52px on touch and a narrow
    window), 72px tiles with a 20px corner on the strip, draw's fill, hairline and shadows, the lit one gold on the bar
    and ringed gold on the strip. One button of the bar is lit, the one whose values the foot holds (`litTools`).
  - The checks run in the chrome itself (16 Nov 2026, "3": "Port the tests to the new layout"): `tests/editor.mjs`
    brings a control before it presses it (`reach`: the ring turned to it, its sheet stood up, the menu opened, and put
    away after), so a check still names the panel's own button. The columns and the old header (`body.classic`) left
    the page the same day ("1" of "1 2 3 4 5 7"); there is one interface. `window.__ui` (`rings`, `foot`, `setFoot`,
    `show(el)`: turn a ring to an item) is for the checks: a tile round the back of a ring has to be turned to before
    it is pressed. A check waits on what it wants, not on a count of seconds: the picture has the whole window and a
    frame takes longer.
  - The scene's types are tiles (the same day, "3"; THE SCENE'S TYPES ARE TILES in `drawToolStrip`): `type-N`, saying
    `× count`, pressing the list's own edit button (a prefab's type is a disabled tile); the sheet (`about`) keeps the
    name and the numbers. The walking hint and the prefab's stand above the strip and fold to the window (`.navhint`).
  - A dial's tile is its own picture (the same day, "2"; `DIAL_G`): what the slider changes, over a small track whose
    knob stands at the value, the value above in gold and the name alone beneath. A new dial needs a picture there.
    A sheet and a dial do not stand together, and the crumb goes while a sheet is up (the phone pass, "1").
  - The foot is draw's as it is now (1 Dec 2026, Tom: "do the same for 3d. also the footer background should be transparent";
    THE FOOT, AS DRAW'S IS NOW in the styles, THE TILES SAY THEIR NAMES and THE FOOT IS SHOWN AND HIDDEN in the script): the foot
    has no shade behind it; a tile has no word on its face (`.nm` and a dial's `.dval` stay in the tile, not shown) and says its
    name, and a dial's value, in one popup over it (`#tileName`, `window.__tileName()`); (a `#footBtn` in the upper left put the foot away from 1 to 6 Dec 2026, when Tom said "remove the upper left button to toggle the footer.": gone; since the same day a click on the empty picture, off every part, puts the foot away and the next brings it back, as does a press on a button of the bar: "clicking the main view off any object, should toggle the shapes footer bar"; `footAway`, `body.foot-off`, `window.__foot`, not remembered, not in a scene); and a ring uses the whole
    strip (THE RING USES THE WHOLE STRIP in `makeRing`: the horizon moved out until the item farthest round stands at the
    strip's end, items drawn down to `RING_GONE`, 0.06). A new tile needs no caption, only a name for its popup. A press beside the buttons is the picture's (the same day, A PRESS BESIDE THE BUTTONS IS THE PICTURE'S: a ring takes no pointer events, its `.ri` items do, at any depth (8 Dec 2026: the bar's tools stand in `nav#tools` inside the ring, and a rule for direct children left them unpressable); a drag begun on an item still turns it). A drag beside the buttons turns the bar (6 Dec 2026: "paning the header and footer should work when a button is not hit. currently, the pan event is going to main view."; A DRAG BESIDE THE BUTTONS TURNS THE BAR): a ring that turns (`.turns`) takes the press on its own ground, a drag there turns it, a press that never travels is handed to the picture (`passTapBelow`). The name follows the focus (6 Dec 2026: "do the same for 3d", of games' "the tooltip should follow the current icen, like draw.html does"; THE NAME FOLLOWS THE FOCUS in `makeRing`): a turning ring sends `ring-focus` (the item at its focus) and `ring-rest`, and the bar's names and `#tileName` say that item, gone 0.9 s after it rests. A tile's `title` is moved to `data-tip` when it is first pointed at (6 Dec 2026: "do the same for 3d", of draw's "use the standard tool tips for shape name"), so only the popup says its name, not the browser's tip as well. A disabled tile keeps its chip and only what is drawn on it is dimmed (7 Dec 2026: "do the same for 3d", of draw's "disabled buttons in the footer are not visible."; A DISABLED TILE IS STILL SEEN in the styles).
  - A tool's values are the top's second row (22 Dec 2026, Tom: "do the same for 3d", of draw's "bottom toolbar in the main view should be on top on the second toolbar row.   however, keep the default symbols bottom toolbar on the bottom"; A TOOL'S VALUES ARE THE TOP'S SECOND ROW in the styles): the tiles of a tool, the outline, the section, the placement and the history stand right under the bar (`body.strip-top`, set in `setFoot` by `stripIsTop(m)`; `--bar-h`), their dial, sheet and names below them. The library stands there too (the same day, Tom, of draw's: "the shapes toolbar should go on top", then "yes" to the same here). The parts (a scene's tiles) keep the foot, and are shown there with a tool or the library open. A click on the empty picture puts both rows away and the next brings both back, as does any button of the bar, and a click, not a drag, on a part (Tom: "clicking a shape in the main viewer should show the bottom and top tool bars"; A CLICK ON A PART BRINGS THEM BACK) (the same day, Tom: "clicking the background should also toggle the 2nd toolbar on top, with the bottom toolbar"). A new mode of `setFoot` is a tool's unless `stripIsTop` says otherwise. What the items above say of "the foot" for a tool describes 15 Nov to 22 Dec.
  - The other rows go while the bar turns, and a turning bar marks the button it is at (23 Dec 2026, Tom: "yes" to the same here, of draw's "when pannimh top toolbar  hide 2nd and bottom toolbars.   when panning any toolbar, show the current butten with tooltiop with a new background color."; THE OTHER ROWS GO WHILE THE BAR TURNS in the styles, A TURNING BAR MARKS THE BUTTON IT IS AT in the script): the bar's `ring-focus` sets `body.pan-top`, which hides the foot, a tool's row and a sheet (`visibility`, so nothing is laid out again); they come back 0.9 s after `ring-rest`, with the name, or at once on a press on a button of the bar. Any ring that turns marks the item at its focus and its name in one blue (`.at-focus`, `--focus-bg`; gold is a button that is on, which keeps its gold edge); a library tile and a history picture, all picture, get a blue ring, and the history's pictures say their names now. A row that fits turns nothing. A new ring must send `ring-rest` whenever it stops, or the rows stay away. While a ring turns (`ringTurning`) what slides under a mouse at rest is not pointed at, so the mark and the name stay the focus's. The mark and the name hold still, as draw's (the same day, Tom, of draw: "the high light and tooltip in the bottom tool bar is not stable, ît flickers between buttons"): the one at the focus holds until another is plainly nearer (`nearest` in `makeRing`, 0.6 of an item), a press on a row that turns says its item's name only after 0.12 s held or at the lift (0.3 s while the last turn's mark is up, which stays up through the press) (`sayPressed`), and no colour fades on a row that turns. Two faults found on the way (THE BAR'S NAMES ARE THE POPUP'S): a bar button's name was its own `.nm` child, fixed to the window but placed from the moved button and cut off by the ring, so no name of the bar was ever seen; the bar says its names in the one popup now (`#tileName`, `sayName`, `hushName`), and `.nm` is the word kept for a reader of the page. And a drag begun on a colour's tile, which its picker (`.tpick`) covers, turned nothing; it turns the row now.
  - No words stand over the picture (17 Nov 2026: "remove text readouts such as 'drag to look' around"; NO WORDS OVER THE
    PICTURE): `.hint`, `.navhint` (walking, placing) and `.crumb` are written but not shown. A new hint is a button's
    name or a tile, not a line of text on the picture.
- Comments explain *why*, in plain sentences; match the file's existing voice.

## Testing
- `npm test` runs `tests/classic.mjs`, `tests/editor.mjs` and `tests/situations.mjs` (headless Chromium).
  Run it before every PR. When adding a feature, add steps to
  `tests/editor.mjs` that check it has an effect, not just that nothing throws.
- `node tests/draw-sync.mjs` checks the draw copies (add
  `DRAW_HTML=../draw/draw.html` to compare with a local draw).
- In a cloud sandbox the CDNs may be blocked. Install `three@0.128.0` somewhere
  and run `LIBS_DIR=that/node_modules npm test`; both tests then serve three.js
  and its controls from it.

## Related repos
- **draw:** the source of the copied blocks.
- **games:** reads `.tvf3d` chess pieces.
- **flare:** storage. Not used by 3d.
