# Game dev checklist

The gaps that change the result, roughly in order of how much a wrong guess costs. Defaults in brackets.

- **Engine or framework.** Look first: `project.godot` (Godot), `ProjectSettings/` and `Assets/` (Unity), `*.uproject` (Unreal), `package.json` with phaser or three (web). [Nothing found and nothing named: a browser game, plain canvas or Phaser for 2D, Three.js for 3D, because it runs anywhere with no install. If they named an engine, use it.]
- **Platform and input.** PC, browser, mobile, console; keyboard and mouse, gamepad, touch. [The engine's default desktop target; keyboard plus gamepad.]
- **Core loop.** What the player does every ten seconds, in one sentence. This is the one to get right; everything else hangs off it. A named genre's standard loop is a fine default.
- **Dimension and camera.** 2D, 3D or 2.5D; top-down, side-on, isometric, first or third person. [The genre's usual.]
- **Multiplayer.** The biggest scope multiplier in games, so never assume it. If they asked for it: local or online, co-op or versus, how many players. [Online co-op asked for in a one-liner: build the single-player core loop first and ask whether online play must be in v1.]
- **Scope.** Prototype, vertical slice or content-complete. [A prototype of the core loop in one level or arena.]
- **Art and audio.** Their assets, generated ones, or placeholders. [Placeholder shapes and colours, no audio.] A style word like "pixel art" sets resolution, filtering (nearest-neighbour) and camera snapping, not just the sprites.
- **Progression and meta.** Levels, saves, upgrades, menus, shops. [Out of v1 unless named.]
- **Version gotchas.** Check before writing code: Unity (editor version, URP or HDRP, old or new Input System), Godot 3 vs 4 (GDScript changed a lot), Unreal (Blueprints or C++).

## Game vibe words

| They say | Make it concrete as |
|---|---|
| juicy, game feel, satisfying | screen shake, hit-stop, particles, tweened UI; coyote time and jump buffering in platformers |
| like (famous game) | its mechanics (stamina and dodge roll, room-based runs, block building) with original names, characters and art |
| open world, MMO, AAA | a vertical slice: one small area, the core loop, placeholder art |
| addictive, fun | a tight reward loop: a clear goal, instant feedback, visible progress |
| procedural | which part: levels, loot, enemies? Seeded, so bugs can be reproduced. |

## Done when (pick what fits)

- Playable from start to an end state (win or lose) in the editor or browser.
- Controls respond at once; a stable 60 fps on the target platform.
- No errors in the console.
- How to run it is written down.
