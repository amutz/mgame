# Matthewverse — Game Specification

## Overview
Matthewverse is a side-scrolling 2.5D beat-em-up in the spirit of the 1990s
Teenage Mutant Ninja Turtles arcade game, themed around Greek mythology.
The protagonist fights through waves of low-tier monsters on a beach,
defeats Dionysus, descends into a cave, and faces the Minotaur. Implemented
with vanilla HTML5 Canvas + JavaScript, no build step.

## Project Layout
- `matthewverse/index.html` — the entire game: HTML, CSS, and JS inlined into
  one self-contained file. Inlining avoids the sandboxed-browser issue where
  only the opened file is granted to the page (e.g. Flatpak document portals).
- `matthewverse/gamespec.md` — this document.

## Running the Game
Open `matthewverse/index.html` in any modern browser. No server, no build
step, no dependencies.

## Controls
- **Move:** WASD or Arrow keys (8-directional, including depth/into-the-screen)
- **Punch:** J
- **Kick:** K
- **Jump:** Space

## Coordinate System
The world uses 2.5D coordinates:

- `x` — horizontal world position; the camera scrolls along this axis.
- `z` — depth on the floor. Smaller z = farther back (toward the horizon),
  larger z = closer to the camera.
- `jumpY` — height above the ground (only the player jumps in v1).

Constants:
- `FLOOR_Z_FAR = 0`, `FLOOR_Z_NEAR = 120` — the playable depth band.
- `FLOOR_SCREEN_TOP = 300`, `FLOOR_SCREEN_BOTTOM = 500` — the screen-y band
  the floor occupies.
- `screenY` = linear interpolation from z onto the floor band.
- Canvas is `960 × 540`.
- World width is per-level (3000 for the beach, 2400 for the cave).

## Core Mechanics

### Movement
- Direction inputs are normalized so diagonals don't move faster than cardinals.
- Movement along `z` is scaled by `0.7×` to compensate for screen compression.
- Enemy AI uses the same movement primitive (`moveWithCollision`).

### Combat
- Each fighter (`Fighter` class) carries: position (x, z, jumpY), velocity
  (knockbackVx/Vz, vy), facing, HP/maxHP, attack state, hit-flash, alive flag,
  visual `style`, and per-instance `width`/`height`.
- Two attack kinds: **punch** (16-frame swing, base reach 28, +12 damage
  from player / +6 from regular enemies) and **kick** (22-frame swing, base
  reach 38, +18 / +10).
- Reach, swing-box height, and depth tolerance scale with the fighter's
  `width / 28` (a "size multiplier"), so larger fighters get proportionally
  larger attack hitboxes.
- **Bosses deal 1.7× normal enemy damage** (rounded), so a Minotaur kick can
  hit for 17 and a Dionysus punch for 10.
- A swing only lands hits during the middle ~50% of its animation
  (`attackTimer` between 25% and 75% of phase).
- Hit detection requires the target's z to be within ±10·size of the
  attacker's z, plus a screen-space rectangle overlap. You have to line up
  depth to land blows — this is how 2.5D beat-em-ups have always worked.
- A hit applies damage, an 8-frame white hit-flash, and horizontal knockback
  in the attacker's facing direction.
- Score: +100 per regular kill, +1000 for a boss kill.

### Jumping
- Space jumps if grounded. Initial vy = 8.5; gravity = 0.55/frame.
- Peak height ≈ 65px, airtime ≈ 30 frames (~0.5s at 60fps).
- Full air control for x and z movement.
- Shadow stays at ground position and shrinks/fades with height.
- Body hitbox follows the airborne body, so enemy ground swings whiff
  underneath you.
- A kick from mid-air still reaches ground-level enemies (jump-kick).
- **Jumping bypasses obstacle collision** — fly over rocks and logs.

### Collision
- An `obstacles` array holds AABB hitboxes: `{ x, z, halfX, halfZ }`.
- Solid decor: **rocks** (small AABB scaled by rock size) and **logs**
  (length-sized AABB).
- Visual-only decor (no collision): trees (coconut palm, fan palm, Norfolk
  pine, driftwood), crystals, pools, shells, sand specks, parallax props.
- Movement is **axis-separated** (try x, then z) so fighters slide along
  edges instead of sticking.
- An already-overlapping fighter can move freely (escape clause); fresh
  overlap is blocked.
- Knockback runs through the same collision check, so punches can't shove
  enemies through rocks.
- Airborne fighters skip collision entirely.

## World Structure

### Level 1: The Beach
- World width: 3000px.
- Theme: tropical beach in a Greek mythology world — sun, ocean, palms,
  ancient ruins half-buried in the sand.
- Background layers (back-to-front, drawn before fighters):
  - Sky gradient (light blue → peach near horizon).
  - Sun with soft halo, very slow parallax.
  - Two rows of clouds, slow parallax.
  - **Distant Greek temple ruins** on far promontories (very slow
    parallax) — fluted columns, pediment, stepped base.
  - **Small sailing ships** out on the water (slow parallax).
  - **Seagulls** drifting across the sky with flapping animation
    (parallax + `tick`-driven flap).
  - Ocean band with shimmering ripples (driven by `tick`) and animated
    wave crests at the shoreline.
  - Two parallax layers of distant coconut palms on the far shore.
  - Sandy floor with scrolling specks and scattered shell flecks.
  - Cave entrance (rocky cliff + dark arch + "CAVE" sign) anchored at the
    right end of the world.
- Foreground decor (z-sorted with fighters):
  - **Solid:** rock clusters, driftwood logs, beached Greek skiffs (small
    wooden boats with broken masts), broken marble column ruins (Doric
    style, fluted shaft, often with jagged broken tops), upright amphorae
    (clay pots with handles and black painted bands).
  - **Visual-only:** coconut palms, fan palms, Norfolk pines, dead /
    driftwood palms (biased to low z so they don't crowd play), beach
    grass tufts, and starfish in red/orange/pink scattered on the sand.
- Three **satyr** waves spawn at world-x 600, 1300, 2000. Each satyr has 40
  HP and a small color/trim palette for visual variation.
- After all waves are cleared, **Dionysus** (boss) spawns at
  `min(worldWidth − 200, player.x + 350)`.
- Once Dionysus is dead, `levelEndOpen` becomes true. The HUD shows
  **"→ ENTER THE CAVE"**.
- Walking past `worldWidth − 50` (= 2950) triggers the level transition.

### Level 2: The Cave
- World width: 2400px.
- Theme: dark stone labyrinth with torches, archways, glowing fungi and
  crystals, and the bones of past would-be heroes.
- Background layers:
  - Dark backdrop fading into ceiling stone.
  - Two parallax layers of stalactites of varying lengths.
  - **Dark archways and side passages** cut into the back wall (parallax)
    — sells the labyrinth feel.
  - Back wall with mounted torches; flame flickers via `tick`.
  - **Bats** fluttering near the ceiling with flapping animation
    (parallax + `tick`).
  - Dark rocky floor with pebble dots and warm-toned highlight specks.
  - A radial vignette darkens the screen edges for an enclosed feel.
- Foreground decor:
  - **Solid:** boulders, stalagmites, full-height **cave columns** (where
    a stalactite has fused with a stalagmite into a single dramatic
    pillar), bronze **braziers** with cold green flames (animated).
  - **Visual-only:** glowing crystal clusters (cyan/pink/green/yellow with
    soft halos), dark pools of water under floor level, **bone/skull
    piles** (the Minotaur's victims), **glowing fungi clumps** in
    cyan/pink/green with halos and bright tips, **lava cracks** in the
    floor with pulsing orange glow (animated).
- Three **skeleton** waves at world-x 500, 1100, 1700.
- After all waves are cleared, the **Minotaur** (boss) spawns at
  `min(worldWidth − 200, player.x + 350)`.
- Once the Minotaur is dead, `levelEndOpen` becomes true and a **VICTORY!**
  overlay is shown ("The Minotaur is slain.").
- The current build ends here; planned levels 3–5 take the journey
  through Poseidon's storm, Olympus, and finally the Underworld.

### Planned Future Levels

Three additional levels are designed but not yet implemented. The arc takes
the hero through ever-greater divine domains, climbing to the heavens and
finally descending to the realm of the dead. **Each level is harder than
the last; the Underworld is the climactic final level.**

#### Level 3: The Stormy Sea — boss **Poseidon**
- **Connection from level 2:** the Minotaur's labyrinth eventually opens
  onto a smuggler's cove on the coast. The hero boards a ship just as
  Poseidon summons a storm to deny passage.
- **Theme:** violent ocean storm at night on a tossing ship deck, towering
  wave silhouettes, intermittent lightning that briefly tints the sky
  near-white. Dark blue/black palette with foam highlights.
- **Floor:** wet wooden ship deck — planks visible, slight rocking effect.
- **Mobs:** **harpies / sirens** (winged bird-women that hover at low
  jumpY), **merrow** (mer-warriors with tridents). Optional **kraken
  tentacles** as deck-edge hazards.
- **Solid decor:** masts, mooring posts, crates, broken barrels.
- **Decorative:** spray particles, animated lightning forks, distant
  giant-wave silhouettes.
- **Boss — Poseidon:** massive bearded sea-king, deep blue/teal robes,
  golden trident, coral crown. ~110 HP, 1.8× damage. Optional move: spawn
  a water-spout hazard during the fight.

#### Level 4: Mount Olympus — boss **Zeus**
- **Connection from level 3:** Poseidon defeated, the hero washes ashore
  at the foot of the divine mountain and ascends. Olympus opens through
  the clouds.
- **Theme:** marble palace at sunset on cloud-tops; golden Doric columns;
  eternal-evening sky; distant lightning over an endless cloudscape. Warm
  gold/cream palette with deep purple cloud shadows.
- **Floor:** polished marble with veins; clouds drift past underfoot.
- **Mobs:** **bronze automatons** (slow, tough Hephaestus-forged guards),
  **storm spirits** (translucent crackling figures), **olympian hoplites**
  (helmeted spear-warriors).
- **Solid decor:** intact and broken marble columns, ornamental urns,
  golden braziers.
- **Decorative:** parallax cloud layers, falling laurel leaves, soaring
  eagles in the far sky.
- **Boss — Zeus:** king of the gods. White-and-gold robes, gold laurel
  crown, full white beard. ~140 HP, 2.0× damage. Signature mechanic:
  throws **lightning bolts** as a ranged projectile attack (new to the
  game; requires a projectile system).

#### Level 5: The Underworld — boss **Hades** (final, hardest)
- **Connection from level 4:** with Zeus broken at the apex, the hero
  must still descend to the realm where mortals do not return. A black
  shaft opens from Olympus down past the world-axis to the Styx.
- **Theme:** eternal dusk; the River Styx threading the level; gnarled
  cypress trees on the banks; the Asphodel Meadows behind with drifting
  souls overhead; the bronze gates of Hades looming at the right end of
  the level. Pale grey-green palette with cold blue river highlights and
  occasional pulses of green from braziers.
- **Floor:** ashen stone scattered with white asphodel blooms.
- **Mobs:** **shades** (translucent humanoids that hover an inch above the
  floor — slightly tougher than skeletons), **furies** (winged crones with
  claws — fast and aggressive). Possibly a third variant: **hoplite
  shade** reusing the skeleton style with a darkened palette.
- **Solid decor:** broken Doric columns, mossy tombstones, low bronze
  braziers with cold green flames, sarcophagi.
- **Decorative:** drifting will-o'-wisps, fog wisps that scroll, asphodel
  blooms, faint Cerberus silhouette in the far background, the bronze
  gates of the dead.
- **Boss — Hades:** dark king of the dead. Black-and-grey robes with cold
  blue trim, Corinthian helm of invisibility, **bident** (two-pronged
  spear). ~200 HP, 2.2× damage — the hardest fight in the game. Late-fight
  mechanic: a tame **Cerberus** companion joins him, OR Hades can summon
  a wave of shades during the fight.

#### Difficulty scaling
| Level | Boss      | Boss HP | Damage mul |
|-------|-----------|---------|------------|
| 1     | Dionysus  | 80      | 1.7×       |
| 2     | Minotaur  | 80      | 1.7×       |
| 3     | Poseidon  | 110     | 1.8×       |
| 4     | Zeus      | 140     | 2.0×       |
| 5     | Hades     | 200     | 2.2×       |

#### Suggested implementation order
1. **Poseidon / Sea** — establishes a ship-deck floor and a lightning
   flash effect. Sets up flying-enemy patterns (harpies hovering at low
   `jumpY`).
2. **Zeus / Olympus** — adds the projectile system needed for lightning
   bolts, plus three distinct mob variants.
3. **Hades / Underworld** — the climax. Reuses lots of patterns from
   earlier levels (skeleton variant, broken columns, braziers, fog
   particles), so most engineering effort can go into the boss-specific
   mechanic (Cerberus or shade summoning).

Each level keeps the 3-wave-then-boss structure unless we decide to vary
pacing later.

### Level Transitions
- Triggered when player crosses the threshold while `levelEndOpen` is true
  and no transition is in progress.
- Phase 1: 0.5s fade to black (`transition.t` 0 → 1, alpha increasing).
- At t = 1: `loadLevel(target)` runs, swapping world width, decor,
  obstacles, pending waves, mob style, and resetting player
  position/velocity/attack state. **HP fully heals at level start** (so
  level 2 begins with the player at full HP regardless of how badly the
  Dionysus fight went).
- Phase 2: 0.5s fade in (alpha decreasing) with a yellow banner — e.g.
  "LEVEL 2 — THE CAVE".

## Enemy Types

Each fighter has a `style` field that selects a body-drawing function. All
styles share the same Fighter class (movement, combat, jumping, collision)
but differ purely in visuals.

### Regular Mobs
- **Satyr** (level 1) — goat-furred legs ending in cloven black hooves,
  bare tan torso with a colored sash, pointed ears, twin curving horns,
  dark beard, glowing yellow eyes. Punches with a wooden club; kicks with a
  hoofed foot. 40 HP. Color palette varies (dark brown / tan / mahogany).
- **Skeleton** (level 2) — bone-white thin body with a visible ribcage and
  sternum, skull head with hollow eye sockets, nose triangle, and bared
  teeth. Punches swing a rusty short blade. 40 HP. Bone tone varies
  slightly.

Both mob types use the same combat tuning (40 HP, 1.4–1.8 speed, base
damage). Their visual differences make wave variety read at a glance.

### Bosses
Spawned automatically once all regular waves of the level are cleared.
Bosses have:
- **80 HP** (≈ 2× a regular mob).
- **Larger size** (width 50–52, height 112–116, vs. 28×70 for regular
  fighters), which scales their hitboxes and attack reach.
- **1.7× damage multiplier** in `resolveAttack`.
- **+1000 score** awarded on defeat.
- **Their name and HP shown in a banner bar** at the top of the canvas
  during the fight (boss-color fill on a dark background).

Specific bosses:
- **Dionysus** (end of level 1) — large robed figure in wine-purple robes
  with golden trim and folds, bare chest, thick beard, crown of grape
  leaves with purple grape clusters, holding a thyrsus (pinecone-tipped
  staff) on the back-facing side. Punches with a wine goblet in hand. Slow
  speed (1.0).
- **Minotaur** (end of level 2) — muscular dark-fur body with a red
  loincloth and gold belt, bull-like fur legs and hooves, oversized bull's
  head with a lighter snout, glowing red eyes, and large outward-curving
  ivory horns. Swings a labrys (double-headed axe). Faster than Dionysus
  (1.3).

## Rendering

### Frame Order
1. `ctx.clearRect` the canvas.
2. `drawBackground()` dispatches to `drawBackgroundBeach()` or
   `drawBackgroundCave()` based on `level`.
3. Fighters and decor are merged into one array and sorted ascending by z;
   each is drawn in turn so closer items occlude farther ones.
4. **Boss HP bar** if any enemy in `enemies` has `kind === "boss"` and is
   alive; bar is centered at the top with the boss's name above it.
5. Transition fade overlay (if a transition is in progress) plus level
   banner during fade-in.
6. "→ ENTER THE CAVE" prompt if level 1 is cleared and no transition.
7. "VICTORY!" overlay if level 2 is cleared.
8. "GAME OVER" overlay if `player.alive === false`.

### Fighter Drawing
- Drop shadow at ground (`screenY`), shrinks/fades as `jumpY` rises. The
  shadow is universal — drawn before any style-specific body.
- `Fighter.draw()` then dispatches to a style-specific body function:
  `drawPlayerBody`, `drawSatyrBody`, `drawSkeletonBody`, `drawDionysusBody`,
  or `drawMinotaurBody`. Each function fully owns its style's rendering
  (torso, legs, head, ornaments, eyes, attack swing).
- All styles respect:
  - **Hit-flash** — body color flashes white for 8 frames after taking damage.
  - **Two-leg rule** — when kicking, only the back leg is drawn standing
    upright; the front leg is replaced by the extending kick rectangle, so
    no fighter ever has more than two legs.
  - **Size scaling** — sizes derive from `f.width` and `f.height`, so the
    same draw function renders correctly at boss size.
- Active attack swings extend from the body edge in the facing direction;
  the extension follows a `sin(t·π)` half-wave so the swing eases in and out.
- Style-specific weapons are drawn at the swing tip (satyr club, skeleton
  blade, Dionysus wine goblet, Minotaur labrys axe), but the hitbox is the
  same per attack kind.

### Parallax Layers
Different background props scroll at different fractions of the camera to
create a sense of depth: stars/sun ~0.05×, distant clouds/skyline ~0.15×,
mid-distance palms/torches ~0.4–0.6×, foreground decor 1.0× (world-anchored).

## HUD
- **Title:** "MATTHEWVERSE", yellow with brown text-shadow.
- **HP bar:** gradient red → orange → yellow; width tracks `player.hp /
  player.maxHp`.
- **Score:** blue text, "SCORE N" — +100 per regular kill, +1000 per boss.
- **Boss HP bar:** appears at the top of the canvas during a boss fight,
  filled with the boss's signature color and labeled with the boss's name
  ("DIONYSUS" or "MINOTAUR").
- **Controls hint:** below the canvas.

## Game States
- **Playing** — normal update + render each frame.
- **Transitioning** — update is skipped; transition timer animates the fade.
- **Game Over** — when `player.alive === false`, the update loop is
  skipped; "GAME OVER" overlay is drawn. Refresh to restart.

## Architecture Notes
- Everything lives inside one IIFE in `index.html`.
- Function declarations (`function name() {}`) are used so they hoist within
  the IIFE, allowing decor closures and `Fighter.draw()` to reference draw
  helpers defined later in the file.
- World state is held in module-scope `let`/`const` variables: `worldWidth`,
  `level`, `pendingWaves`, `levelEndOpen`, `bossSpawned`, `transition`,
  plus the `enemies`, `decor`, `obstacles` arrays which are mutated in
  place (`length = 0`) on level reload.
- **Visual style dispatcher**: `Fighter.draw()` runs a `switch (this.style)`
  to call the appropriate body function. Adding a new enemy type means
  writing one new `drawXxxBody(f, sx, sy)` function and adding a `case` to
  the dispatcher. No subclassing.
- **Wave/boss progression** in `update()`: when `enemies.length === 0`, if
  `pendingWaves` has positions left, spawn the next wave; else if
  `!bossSpawned`, call `spawnBoss()` and set the flag; else open the level
  end.
- Two callbacks per decor item: a `z` for sorting and a `draw(camX)`
  closure that captures world position and rendering parameters.

## Known Limitations / Future Work
- Defeating the Minotaur shows VICTORY but there is no level 3.
- The player still wears a red headband from the original prototype — has
  not been retconned to a Greek hero look (Hercules/Theseus style) despite
  the Greek-myth theme.
- No sound or music.
- No grabs, throws, dashes, special moves, or pickups (e.g. ambrosia
  heals, power-ups, weapons).
- Only two regular mob types (satyr, skeleton). Could add harpies, sirens,
  cyclops minions, hoplite shades, etc. for variety within levels.
- Bosses use the same attack mechanics as regular fighters (punch/kick
  swings). Could add boss-specific moves: charge attacks, ranged thyrsus
  vines, axe slams with shockwaves.
- Tree decor and other props are visual-only — could be made solid.
- Enemy AI is minimal: walk toward player, swing if adjacent. No dodging,
  flanking, ranged attacks, or coordinated group behavior.
- No restart-without-refresh, no pause, no mobile/touch controls.
