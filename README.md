# Q2 Games — native games for Q2 Pod

**Runs directly in Q2 Pod → Library → Games. No Rockbox boot, Rockbox UI, or Rockbox runtime required.**

This project ports open-source Rockbox game logic into a native, freestanding MIPS32 card app for DiamondBond's Shanling Q2 firmware. This is **not** an emulator or a `.rock` plugin launcher.

<!-- q2-readme-screenshots:start -->
## Screenshots

Actual app renderer output captured in the desktop host test environment.

<p align="center">
  <img src="docs/screenshots/pong.png" alt="Pong" width="240">
  <img src="docs/screenshots/snake.png" alt="Snake" width="240">
  <img src="docs/screenshots/brickmania.png" alt="Brickmania" width="240">
</p>

<p align="center">
  <img src="docs/screenshots/spacerocks.png" alt="Spacerocks" width="240">
  <img src="docs/screenshots/sliding-puzzle.png" alt="Sliding Puzzle" width="240">
  <img src="docs/screenshots/minesweeper.png" alt="Minesweeper" width="240">
</p>

<p align="center">
  <img src="docs/screenshots/reversi.png" alt="Reversi" width="240">
  <img src="docs/screenshots/flipit.png" alt="Flipit" width="240">
  <img src="docs/screenshots/2048.png" alt="2048" width="240">
</p>

<p align="center">
  <img src="docs/screenshots/maze.png" alt="Maze" width="240">
  <img src="docs/screenshots/codebuster.png" alt="Codebuster" width="240">
  <img src="docs/screenshots/dice.png" alt="Dice" width="240">
</p>

<p align="center">
  <img src="docs/screenshots/jackpot.png" alt="Jackpot" width="240">
  <img src="docs/screenshots/robotfindskitten.png" alt="Robotfindskitten" width="240">
</p>
<!-- q2-readme-screenshots:end -->

## Status

**Native game selection with fourteen built-in games: Pong, Snake, BrickMania, Spacerocks, Sliding Puzzle, Minesweeper, Reversi, Flipit, 2048, Maze, Codebuster, Dice, Jackpot and Robotfindskitten.** Pong is adapted from Rockbox `apps/plugins/pong.c` (Daniel Stenberg, GPL-2.0-or-later): original ball-paddle collision behavior, offset-dependent angle reflections, ball randomization, score reset and CPU tracking. The user controls the right paddle; the left paddle is CPU-controlled. UI and device platform bridge are new native Q2 code.

Next ports and feasibility are tracked in [the small-game shortlist and full 90-game source catalog](docs/ROCKBOX_GAME_ROADMAP.md). **Fourteen games are built into the native ZIP; these are native adaptations rather than binary-compatible Rockbox plugins.** Other games in the legacy Rockbox launcher catalog are not included. Pong and Snake have been displayed on real Q2 hardware; the newer adaptations still require individual device testing.

## Build on Ubuntu / WSL

```sh
cd /mnt/c/github/q2-games
git pull --ff-only
make check
make
```

Dependencies: `clang`, `lld`, `make`, `zip`, `python3` and a host C compiler. **No stock Shanling firmware, external Rockbox checkout, or sysroot is needed.** `make` produces:

```
dist/q2-games.zip
dist/.games/q2app
dist/.games/q2-games
```

Unzip `dist/q2-games.zip` at the microSD root. It creates `/.games/q2app` and `/.games/q2-games`; Q2 Pod should discover **Q2 Games** in **Library → Games**. This does not touch the firmware image or the Rockbox installation.

### Controls

| Q2 control | Action |
| --- | --- |
| Wheel | Select game; move paddle in Pong/BrickMania; turn in Snake/Spacerocks |
| Previous / Next side buttons | Menu navigation; game-specific controls (some side buttons may be intercepted by firmware when audio=0) |
| Center | Start/resume; fire in Spacerocks |
| Play/Pause | Pause / resume |
| Back | Pause; Back again returns to title; Back from title exits |
| Touch | Tap a menu entry, a puzzle square, or a supported gameplay control |

## Implementation

The native MIPS launcher uses a single-page framebuffer with an offscreen 375×320 software buffer. It does not support file-based Rockbox game loading.\n\n
- `src/native_platform.c`: Q2 Pod native MIPS Linux syscalls, input socket, 375×320 framebuffer rotation, opaque ARGB display, and single visible framebuffer page with a software backbuffer. Hardware page-flipping is intentionally disabled because it caused a black screen. Derived from our `q2-arcade` card runtime.
- `src/native_app.c`: Pong gameplay port, Snake logic (Rockbox Snake-inspired), native game-selection menu and Q2 input mapping.
- `src/native_render.c`: compact framebuffer renderer, no Rockbox graphics dependency.
- `src/extra_games.c`: BrickMania and Spacerocks compact native adaptations.
- `src/puzzle_games.c`: Sliding Puzzle and Minesweeper logic and rendering.
- `src/reversi.c`: Reversi rules and small CPU opponent.
- `src/native_app.h`: shared API.
- `tests/native_test.c`: portable logic/input checks.
- `docs/native.md`: porting notes.

## Limitations

No arbitrary `.rock` binary compatibility. Existing Rockbox plugins depend on Rockbox's API, memory and loader; games must be ported or an authentic compatibility layer implemented. Native games are Pong, Snake, BrickMania, Spacerocks, Sliding Puzzle, Minesweeper, Reversi, Flipit, 2048, Maze, Codebuster, Dice, Jackpot and Robotfindskitten; full Rockbox plugin compatibility is not implemented. GitHub Actions builds a MIPS executable and ZIP; device performance and control mapping still require physical verification.

## Licensing

GPL-3.0-or-later project. Pong mechanics adapted from Rockbox Pong by Daniel Stenberg (2004), GPL-2.0-or-later. Snake gameplay is a new fixed-array implementation inspired by Rockbox Snake by Itai Shaked (2002), GPL-2.0-or-later. Native Q2 bridge adapted from `q2-arcade`, GPL-3.0-or-later. Copyright/license notices are preserved.

## Missing from the Games list?

Q2 Pod's `patch/addon.c` discovery rule is **folder `.games/` containing both `q2app` and `q2-games`**. The app is listed under `Library → Games` because `q2app` contains `game=1`. This is a card app, **not** a `.rock` plugin.

If you downloaded `q2-games-native.zip` from GitHub Actions, that is an **artifact wrapper ZIP**, containing `q2-games.zip`; extract the wrapper first, then extract `q2-games.zip` onto the SD-card **root**. Copying a ZIP file onto the card without extracting it does not install the app.

Check with:

```sh
python3 tools/check_card.py /path/to/your/sdcard
```

The checker validates the manifest, Q2 MIPS executable and locations, and counts other card apps. **Q2 Pod currently has `APPS_MAX=8` total card apps**, across Games, Library and Streaming. If you have more than eight valid card apps, some may not be discovered, depending on directory iteration order; temporarily move unused apps off the SD card to test. A successful CI build does not bypass this device limit. Restart Q2 Pod after copying files if the list does not update.

## Black screen troubleshooting (hardware diagnosis)

The ARGB framebuffer writer now forces every pixel opaque (`alpha=0xff`), matching the working `q2-arcade` renderer. The previous renderer wrote `0x00RRGGBB` colors (zero alpha), which is a strong candidate for the observed black display. The project also **draws its first frame directly to the active framebuffer page** and temporarily disables double-buffer page flips to isolate display-driver issues. A diagnostic is written to the microSD card on every app launch:

```
/.games/q2-games-diagnostic.txt
```

After launching Q2 Games once, remove/mount the microSD card on your computer and read this file. A successful launch up to the first draw reads:

```
START: Q2 Games entry reached
OK: framebuffer opened
OK: input socket bound and game state initialized
OK: first frame written to visible framebuffer
```

If there is an `ERROR:` line, it identifies a startup failure (framebuffer open/ioctl/geometry/mmap or input socket bind). If the log is **absent**, verify the installed binary was replaced, the SD card is writable and the launcher actually started; a missing log alone does not prove the executable never ran. If the log ends with the successful first-frame line yet the display remains black, investigate pixel format, framebuffer page selection or whether the firmware redraws over the game. The log is overwritten on each launch. This is a temporary diagnostic and not evidence of successful hardware rendering.

## Display quality fix

The original tiny 3×5 glyph table used incorrect bit patterns and was not a readable screen font. The renderer now reuses the anti-aliased Liberation Sans Bold 12/17px font from `q2-arcade` (in `src/font.h`), with alpha compositing and fully opaque ARGB pixels. The earlier diagnostic forced single-buffer rendering, which caused a moving tear line as the LCD scanned out an in-progress frame; the native platform now attempts double-buffered `FBIOPAN_DISPLAY` again, with a direct-draw fallback if panning isn't supported. Physical hardware validation is still needed after this change.

## Native Rockbox-inspired ports, batch 1

- **BrickMania:** 10×5 destructible brick grid, angled paddle rebounds, lives and stages. Native compact adaptation of Rockbox `apps/plugins/brickmania.c` (Ben Basha et al., GPL-2.0-or-later).
- **Spacerocks:** spacecraft with wheel rotation and projectiles, drifting/splitting rocks and waves. Native compact adaptation of Rockbox `apps/plugins/spacerocks.c` (Mat Holton, GPL-2.0-or-later). Center fires.

These are **simplified native adaptations**, not feature-complete ports of the original Rockbox plugins. Additional games require individual implementation. The confirmed working single-page framebuffer mode remains unchanged; page flipping has not been re-enabled.

### Spacerocks controls

Use the wheel to steer, **Center** to fire, **Next/right** to thrust and **Previous/left** to hyperspace to a new location. The spaceship drifts between button presses, wraps at the screen edges, takes collision damage, and has three lives. This is still a compact adaptation; enemy ships and all original Rockbox special effects are not implemented.

## Moving tear-line mitigation (November 2026)

The physical Q2 displayed a moving scan line while animated games drew
directly into the LCD's active framebuffer. Hardware `FBIOPAN_DISPLAY` was
previously tested and caused a black screen, so **do not re-enable it**.

The native platform now renders into an opaque, static 375×320 software
backbuffer (approximately 469 KiB) and copies the completed frame in framebuffer
memory order to the known-visible page. This reduces the duration of visible
partial-frame updates, without modifying display ownership or the native game
protocol. This is **not true vertical synchronization**: if the tear line persists,
a device-validated display synchronization method is still needed. Check
performance and free RAM on physical hardware before adding more framebuffers.

## Native puzzle games, batch 2

- **Sliding Puzzle:** solvably shuffled 4×4 board, wheel/next to move selection, center to slide a neighboring numbered tile into the blank, move counter, win detection. Inspired by Rockbox `apps/plugins/sliding_puzzle.c` (Vicentini Martin, GPL-2.0-or-later).
- **Minesweeper:** 8×8 board with 10 mines, guaranteed safe first reveal, adjacent-mine counts, automatic empty-region reveal, flags, and win/loss detection. Inspired by Rockbox `apps/plugins/minesweeper.c` (Antoine Cellerier, GPL-2.0-or-later). Center reveals; Previous marks/unmarks a flag; Next and wheel move the selection.

These puzzle games are event-driven and do not animate at 60 FPS, to avoid unnecessary framebuffer writes and display tearing. The native program still does not load `.rock` binaries.

## Native Reversi (batch 3)

The Reversi game contains a playable 8×8 board, legal moves in all eight directions, disc flipping, and a lightweight deterministic CPU opponent that prefers captures, edges, and corners. Wheel changes selection; center makes a move; touchscreen selects a square. It is a compact native adaptation of Rockbox `apps/plugins/reversi/` (GPL-2.0-or-later), not a port of the original AI implementations.

## Small-game batch: Flipit and 2048

- **Flipit:** 5×5 flip-lights grid; selecting a cell toggles itself and its orthogonal neighbors; solvable setup generated by toggling the initially cleared board; wheel selects, Center flips; touchscreen flips a tile. Native gameplay adaptation of Rockbox `flipit.c` (Vicentini Martin, GPL-2.0-or-later).
- **2048:** 4×4 numbered tile grid with directional slide/merge, deterministic per-move merges and new tile spawning. Choose a direction with wheel/side controls, press Center to move, or tap one of four bottom direction controls. Native gameplay adaptation of Rockbox `2048.c` (Franklin Wei, GPL-2.0-or-later; 2048 originally by Gabriele Cirulli).

Both are static/event-driven games: the screen is drawn on input rather than continuously at 60 FPS. This reduces needless framebuffer copies. Full `.rock` plugin loading is not implemented.

## Shared Q2 controls (Arcade and Flappybird conventions)

Menu wheel navigation uses Q2 Arcade's negative-clockwise raw wheel convention, retains sub-threshold travel, and handles multiple steps per packet. Centre activates immediately on the physical button **press**, with key-repeat and matching release ignored (as in Q2 Flappybird); release-only input still works on older firmware. Touch actions similarly activate on touch-down when supplied, and accept touch-up as a fallback. A second matching touch-up no longer triggers a duplicate action. Return/Back retains the game → pause → menu → exit sequence. Device firmware may intercept certain side buttons depending on card audio settings.

## Small-game batch: Maze, Codebuster and Dice

- **Maze:** 15×11 perfect maze built using a fixed-memory depth-first walk. Rotate the movement heading with the wheel, press Center to move, or tap a direction below the maze. Finish by reaching the green exit at bottom right. The first cell is top left.
- **Codebuster:** four-number Mastermind-style puzzle (digits 1–6, eight guesses). Use the wheel to select one of four digits, Center to increment the selected digit, or select CHECK and Center to submit. Touch digits to increment, or touch CHECK to submit. E means exact matches; P means correct digit in the wrong position. Reveals no secret code until game end.
- **Dice:** five dice, three rolls per round, five rounds. Wheel selects one of five dice or ROLL, Center toggles held dice or rolls; touch works. Score is the square of the highest matching-face count for each round. This is a **simplified native dice mini-game**, not a faithful reproduction of every feature of Rockbox's dice application.

All three use fixed arrays and event-driven redraws rather than continuous frame updates. Rockbox source inspiration: `maze.c`, `codebuster.c`, and `dice.c`. No game data or binary plugin loader is required.

## Small-game batch: Jackpot and Robotfindskitten

- **Jackpot:** three numeric reels, 10 spins per game, pair/triple scoring. Wheel is unused; Center or tap SPIN starts each spin. This is a small *score-based imitation* of the Rockbox Jackpot plugin, not a gambling or cash-prize service and not a recreation of its original artwork or complete animations.
- **Robotfindskitten:** steer a robot around a 15×9 grid, encounter random amusing non-kitten objects, and locate the hidden kitten. Wheel chooses a direction; Center advances. Touch the direction strip or an immediately adjacent tile. Displays a kitten on the board when found.

References: Rockbox `jackpot.c` (Kévin Ferrare/Pierre Delore) and `robotfindskitten.c` (Leonard Richardson); GPL-2.0-or-later upstream. These are compact native adaptations, not direct `.rock` binaries.
