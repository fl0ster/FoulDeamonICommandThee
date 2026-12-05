<p align="center">
  <img src="_photos/logo.png" alt="Foul Deamon I Command Thee" width="480">
</p>

<p align="center">
  <b>A tiny Game Boy game about a demon who gets summoned… to do the chores.</b><br>
  Made with <a href="https://www.gbstudio.dev">GB Studio</a> in one week for the <i>Spelkollektivet Halloween Game Jam 2026</i>.<br>
  Runs on a real Game Boy, Game Boy Color, Analogue Pocket, emulators and in the browser.
</p>

<p align="center">
  <a href="https://aare.itch.io/foul-deamon-i-command-thee"><b>▶ Play it on itch.io</b></a>
  &nbsp;·&nbsp;
  <a href="#the-talk">🎤 The talk</a>
  &nbsp;·&nbsp;
  <a href="https://youtu.be/4dqileSm-UQ">📺 Watch the talk</a>
  &nbsp;·&nbsp;
  <a href="#under-the-hood">🔧 Under the hood</a>
</p>

---

This repository has two parts:

1. **The game**: the complete GB Studio project for *Foul Deamon I Command Thee* (working title: *Gig Deamon*).
2. **The talk**: *"How to make a Game Boy game in GB Studio"*. It is a ~30-minute talk that uses this game as its running example. The slides are a self-contained 3D web page.

---

## The game

You are **AAA**, a freshly summoned demon from beyond the stars. You were promised souls, curses and the end of the world.

Instead, the mortals who drew your summoning circle want you to **clean their room**.

<p align="center">
  <img src="_photos/screen_1.png" alt="The wizard summons the demon: FOUL DAEMON I COMMAND THEE!" width="400">
</p>

Every summoning starts the same way: *"FOUL DAEMON AAA, I COMMAND THEE!"*, followed by an increasingly silly order. You get a few seconds to do it. Then you drift back to sleep between the stars and gather power until the next call. The summoners keep getting more powerful, the deadlines keep getting shorter, and the demon keeps getting bigger.

### The game loop

<table>
  <tr>
    <th>1. Summon</th>
    <th>2. Chore</th>
    <th>3. Slumber</th>
    <th>4. Evolve</th>
  </tr>
  <tr>
    <td><img src="_photos/screen_1.png" alt="Summon scene" width="200"></td>
    <td><img src="_photos/screen_2.png" alt="Sock pairing chore" width="200"></td>
    <td><img src="_docs/readme/loop_slumber.png" alt="Demon slumbering, power bar filling" width="200"></td>
    <td><img src="_docs/readme/loop_evolve.png" alt="Evolved demon with tentacles" width="200"></td>
  </tr>
  <tr>
    <td>A summoner calls you out of the void and barks an order.</td>
    <td>You appear in a small arena with a <b>TIME</b> countdown and a <b>GOAL</b> counter. Finish before the clock hits zero.</td>
    <td>Job done: you sink back to sleep and your <b>POWER</b> bar fills up.</td>
    <td>When the bar is full, you evolve: new horns, then tentacles, then a scarier summoner.</td>
  </tr>
</table>

If time runs out, the summoner simply calls you again and you redo the same chore. Nobody is ever really defeated, the chores just never stop.

### Controls

| Button | Action |
|---|---|
| **D-pad** | Move the demon (free 8-way movement) |
| **A** | Advance dialogue / pick an option |
| **Start** / **Select** | On the credits screen: play again |

### The chores

Each chore takes place in one of three arenas: the **house**, the **garden** and the **ritual chamber**.

<p align="center">
  <img src="_docs/readme/arenas.png" alt="The three arenas: house, garden, ritual chamber" width="720">
</p>

| | Command | How it works |
|---|---|---|
| <img src="_docs/readme/sprite_book.png" width="40"> <img src="_docs/readme/sprite_fork.png" width="40"> <img src="_docs/readme/sprite_apple.png" width="40"> | **"CLEAN OUR ROOM!"** | Walk into every bit of clutter to tidy it away. Later rounds leave more mess (up to 8 items, including a stray crow and a sock). |
| <img src="_docs/readme/sprite_fork.png" width="40"> <img src="_docs/readme/sprite_brocolli.png" width="40"> | **"EAT OUR VEGGIES!"** | Grab the **fork** first. Without it you can't eat the broccoli. |
| <img src="_docs/readme/sprite_sock_1.png" width="40"> <img src="_docs/readme/sprite_sock_2.png" width="40"> <img src="_docs/readme/sprite_sock_3.png" width="40"> | **"PAIR OUR SOCKS!"** | Pick up a sock, then touch its twin. Touch the wrong one and the sock you're holding drops back on the floor. |
| <img src="_docs/readme/sprite_crow.png" width="40"> <img src="_docs/readme/sprite_brocolli.png" width="40"> | **"SCARE THE CROWS!"** | Charge at the crows to chase them off the crops. |
| <img src="_docs/readme/sprite_apple.png" width="40"> <img src="_docs/readme/sprite_apple_rotten.png" width="40"> | **"PICK TASTY APPLES!"** | One apple is rotten, and it only shows itself for a split second when the level starts. Pick it and you're thrown back to the start with a screen shake. |
| <img src="_docs/readme/sprite_candle_unlit.png" width="40"> <img src="_docs/readme/sprite_candle_lit.png" width="40"> | **"LIGHT THE CANDLES!"** | Touch every candle around the pentagram to light it. The last round has nine candles and ten seconds. |

<p align="center">
  <img src="_photos/screen_2.png" alt="Pairing socks in the house" width="320">
  &nbsp;
  <img src="_photos/screen_3.png" alt="Scaring a crow in the garden" width="320">
</p>

### Three summoners, eighteen chores

The demon is summoned by three increasingly sinister masters. Each one gives more orders with less time to finish them.

<p align="center">
  <img src="_docs/readme/summoners.png" alt="The three summoners: the wizard, the cultist, the horned one" width="100%">
</p>

| Tier | Summoner | Time per chore | Orders (goal in brackets) |
|---|---|---|---|
| **I** | The Wizard, in a moonlit castle | 30 s | Clean room (3) → Eat veggies (1) → Pair socks (2) |
| **II** | The Cultist, in a gothic chapel | 20 s | Scare crows (1) → Clean room (5) → Pick apples (1) → Eat veggies (4) → Scare crows (2) → Pair socks (2) → Pick apples (1) |
| **III** | The Horned One, in a dark forest | 10 s | Light candles (2) → Clean room (8) → Scare crows (5) → Light candles (5) → Eat veggies (6) → Pick apples (3) → Pair socks (3) → Light candles (9) |

Between summons the demon slumbers among the constellations while its power grows:

<p align="center">
  <img src="_docs/readme/power.png" alt="The power bar filling up as the demon evolves" width="100%">
</p>

<details>
<summary><b>How does it end? (spoilers)</b></summary>

<br>

After the last candle, the orders start coming faster than you can carry them out: *"PAIR OUR SOCKS!" "SCARE THE CROWS!" "LIGHT THE CANDLES!"*, then just *"SOCKS!" "CROWS!" "CANDLES!"*.

In the old tradition, whoever knows a demon's true name can command it. So the demon finds the one way out: **it changes its name.**

> \*\* CHANGE NAME? \*\*
> ALL POWER WILL BE LOST. ARE YOU SURE?
> \*NEW NAME SELECTED\* \*WELCOME DAEMON XYZ\*

The power bar empties, and the demon drifts back into a long, quiet, chore-free *slumber……?*

<p align="center"><img src="_docs/readme/credits.png" alt="Credits: Spelkollektivet Halloween Game Jam 2026" width="320"></p>

</details>

### Running on real hardware

The game is a real `.gb` ROM with both a 4-shade DMG palette and a Game Boy Color palette, so the same cartridge works on every model:

<p align="center">
  <img src="_docs/readme/hardware.jpg" alt="The game running on an original Game Boy, a Game Boy Color and an Analogue Pocket" width="100%">
</p>
<p align="center"><sub>Original Game Boy (DMG) · Game Boy Color · Analogue Pocket</sub></p>

---

## Under the hood

### Building the game

1. Install [GB Studio](https://www.gbstudio.dev) (4.x).
2. Open `GigDeamon.gbsproj`.
3. Press **Play** to run it in the built-in emulator, or **Export** to build a `.gb` ROM, a web build (which also works on phones with touch controls) or an Analogue Pocket build.

### How the project is organised

The game has **57 scenes**. Apart from the logo/credits screen, all of them use GB Studio's *Adventure* scene type. The scene names describe the whole structure:

| Scene name | What it is | Count |
|---|---|---|
| `summon_<tier>_<n>` | A summoner barks an order (screen shake, dialogue box) | 24 |
| `lvl_<arena>_<chore>_<tier>` | The chore itself, e.g. `lvl_1_3_2` = house · socks · tier II | 18 |
| `slumber_<tier>_<n>` | The demon sleeps and the power bar fills | 7 |
| `evolve_<tier>_<n>` | The demon evolves / the ending | 7 |
| `scene_57` | Logo / credits screen | 1 |

Every chore scene follows the same template:

- **On Init** sets the **GOAL** variable (things left to do) and a local **TIME** variable, then draws both on the background as a HUD.
- A **timer** runs once per second. It decrements TIME and, when TIME reaches zero, calls `On Level Failed` and goes back to the summon scene.
- Each collectable **actor's On Hit** script deactivates the actor and decrements GOAL. When GOAL reaches zero, it calls `On Level Completed` and moves on.

Shared logic lives in **custom scripts** (`project/scripts/`):

| Script | Purpose |
|---|---|
| `Advance to Level Goal` | Decrement GOAL and redraw the HUD |
| `CollectEffect` | Pickup sound |
| `On Level Completed` / `On Level Failed` | Stop the timer, play a jingle, freeze, fade out |
| `Summon Effect` | Crash sound and screen shake when a summoner appears |
| `Penalise Rotten Apple` | Teleport the player back to start, shake the camera, play the fail sound |
| `SockCollisionLogic`, `Collect Sock`, `RestoreSock` | The sock pairing state machine (see below) |

**The sock problem.** Pairing socks needs state: *which sock am I holding, and does this one match it?* GB Studio custom scripts can't return values and actors have to be passed in explicitly. So every sock calls `SockCollisionLogic` with its own id, its twin's id and references to **all six** sock actors. The script keeps the held sock in a global variable and hides it. On the matching sock it completes the pair. On a wrong sock it calls `RestoreSock` to drop the held sock back on the floor. This is the worked example in the talk's *Call Script* slide.

### Art and colour

- All graphics use the four Game Boy shades `#071821` `#306850` `#86C06C` `#E0F8CF`, are drawn on an 8×8 tile grid and use dithering for extra shading.
- On Game Boy Color (`colorMode: mixed`) the custom **Deamon** palette replaces the greens with purples: `#311031` `#4A1063` `#732973` `#A563BD`. The images in this README are recoloured to match.
- Sprites were drawn in [Piskel](https://www.piskelapp.com). The `.piskel` sources and early sketches are in `_docs/gig_deamon/`.

The whole game was planned on a single storyboard before any GB Studio work started:

<p align="center">
  <img src="_docs/gig_deamon/storyboard.png" alt="Original storyboard of the game" width="100%">
</p>

---

## The talk

> **How to make a Game Boy game in GB Studio**
> A ~30 min talk (in English) for computer science students at a Jagiellonian University (UJ) conference.

📺 **[Watch the recording on YouTube](https://youtu.be/4dqileSm-UQ)**

The main message: **a real game for a 35-year-old console now fits in a single weekend**, and the Game Boy's limitations are what make it such a good game jam platform.

| Part | Format | Slides |
|---|---|---|
| **I. Game Boy** | slides | Intro · History & rivals · Hardware limits · The cartridge is hardware · How the PPU builds a frame · Graphics · Sound · How to write GB games (RGBDS / GBDK-2020 / GB Studio) · GB Studio 4.3.0 · Scene types |
| **II. GB Studio live** | alt-tab into this project | Game World · Sprites · Palettes · Dialogue · Scripting · Call Script (the sock problem) · Debugger |
| **III. Wrap-up** | slides | Ejecting the engine · How to play it & why game jams · Thanks / Q&A |

### The slides

`_talk/slides/` is a self-contained web presentation built with **three.js**. It works fully offline. It features:

- procedural 3D models of the Game Boy DMG, Pocket, Light and Color, plus an exploded cartridge,
- an animated breakdown of the PPU layers (background, window, sprites),
- a live 8×8 tile counter running on this game's backgrounds,
- oscilloscopes for the four APU sound channels that you can play,
- a 160×144 "Game Boy screen" that renders this game's real assets, with palette switching.

To run it, serve the folder over HTTP (ES modules don't load from `file://`):

```bash
cd _talk/slides
python3 -m http.server 8080
# open http://localhost:8080 and press F for fullscreen
```

Keys: **← / →** to navigate · **F** fullscreen · **P** presenter view (notes and timer) · **O** slide overview · **B** blank screen. More in [`_talk/slides/README.md`](_talk/slides/README.md) (in Polish).

The speaker script with timings is in [`_talk/Draft.md`](_talk/Draft.md). The first brainstorm is in [`_talk/RoughDraft.md`](_talk/RoughDraft.md).

---

## Repository layout

```
.
├── GigDeamon.gbsproj    GB Studio project file: open this
├── assets/              Game assets: backgrounds, sprites, fonts, UI frame, emotes
├── project/             GB Studio data: scenes, actors, custom scripts, palettes, variables
├── plugins/             (empty) place for GB Studio plugins
├── _docs/
│   ├── gig_deamon/      Piskel sources, sketches, storyboard (.png / .xcf)
│   ├── stickers/        Sticker artwork
│   └── readme/          Images used in this README
├── _photos/             Logo, screenshots and photos on real hardware
└── _talk/
    ├── Draft.md         Talk script (Polish)
    ├── RoughDraft.md    First notes for the talk
    └── slides/          The three.js slide deck
```

## Credits

- **Game, art and talk:** Filip Loster ([filiploster.com](https://www.filiploster.com))
- Made for the **Spelkollektivet Halloween Game Jam 2026**
- Built with [GB Studio](https://www.gbstudio.dev)
- The slides use three.js (MIT), qrcode-generator (MIT), the fonts Silkscreen, Instrument Serif and JetBrains Mono (SIL OFL 1.1), and public-domain console photos by Evan-Amos (Wikimedia Commons). See the [slides README](_talk/slides/README.md#licencje-zależności) for details.
