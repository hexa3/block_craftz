# block_craftz

a voxel sandbox engine for the browser, written from scratch in TypeScript: world generation, chunk streaming, greedy meshing, an ECS, voxel physics, lighting, inventory and crafting, all in one game loop

**[writeup](https://sheheryar.xyz/blockcraftz/)** · [engine code](engine/) · [game code](game/) · [all my projects](https://sheheryar.xyz/projects)

<img src="docs/screenshot.png" width="900" alt="In-game view: grassy blocks in the foreground, a tall stone cliff, the player's held tool, a crosshair, the hotbar, and a debug panel reading FPS 60, 78 chunks loaded, meshing 0.01 ms, render 0.63 ms">

*a real frame from `npm run build`, with the debug panel on. 78 chunks loaded, 60 fps, meshing 0.01 ms*

## What is it?

a blocky sandbox, like the genre u already know, but the point is the engine underneath. no game engine, no voxel library, just [three.js](https://threejs.org/) for talking to WebGL and everything else written by hand: the terrain generator, the chunk streaming, the mesher, the physics, the lighting.

its deterministic: the same seed always makes the same world, down to the checksum.

## Features

- procedural world generation with biomes, from a seed
- chunk streaming and [greedy meshing](https://0fps.net/2012/06/30/meshing-in-a-minecraft-game/), so big flat faces become one quad instead of hundreds
- an entity component system under 25+ engine modules
- voxel physics: collision, gravity, mining and placing blocks
- lighting propagation, and the groundwork for fluids
- inventory, crafting recipes, items, and basic mob AI (behaviour trees, pathfinding, a planner)
- networking foundations for multiplayer later
- a [Vitest](https://vitest.dev/) test suite and a benchmark harness

## Controls

| input | what it does |
|---|---|
| click | lock the mouse and start |
| mouse | look around |
| WASD | walk |
| Space | jump |
| left click | mine |
| right click | place |
| 1 to 9 / scroll | pick a hotbar slot |

## How it works

```mermaid
flowchart LR
  G["world generation<br/>(seeded)"] --> V["voxel storage<br/>(chunks)"]
  V --> M["greedy meshing"]
  M --> R["render graph<br/>(three.js / WebGL)"]
  V <--> P["physics"]
  V <--> L["lighting"]
  T["task scheduler"] -.-> G
  T -.-> M
  T -.-> R
```

the engine ([`engine/`](engine/)) is a layered ECS. a task scheduler drives world generation → chunk meshing → the render graph every frame, and physics and lighting run as separate systems over the same voxel storage. the game ([`game/`](game/)) defines blocks, biomes, recipes and entities as data on top of the engine. [`src/main.ts`](src/main.ts) starts the loop, and `index.html` is the only page.

| folder | whats in it |
|---|---|
| [`engine/core`](engine/core/) | the clock, deterministic random, event bus, engine loop |
| [`engine/generation`](engine/generation/) | terrain and biomes |
| [`engine/meshing`](engine/meshing/) | greedy meshing |
| [`engine/physics`](engine/physics/) | collision and gravity |
| [`engine/lighting`](engine/lighting/), [`engine/fluids`](engine/fluids/) | light propagation, fluid groundwork |
| [`engine/ai`](engine/ai/) | behaviour trees, pathfinding, planner |
| [`engine/renderer`](engine/renderer/), [`engine/rendergraph`](engine/rendergraph/) | three.js renderer, camera, texture atlas |
| [`engine/network`](engine/network/) | multiplayer foundations |
| [`game/`](game/) | blocks, biomes, items, recipes, entities |

## Running it

needs [Node.js](https://nodejs.org/).

```bash
npm install
npm run dev        # play at http://127.0.0.1:5173
npm test           # the test suite
npm run benchmark  # world gen benchmark
npm run build      # typecheck + production bundle
```

what those print right now:

```text
$ npm test
 Test Files  7 passed (7)
      Tests  7 passed (7)

$ npm run benchmark
{
  "chunks": 81,
  "elapsedMs": 102.9,
  "chunksPerSecond": 786.8,
  "checksum": 3882706142
}
```

the checksum is the deterministic part: seed 1337 always gives 3882706142.

## To be implemented

the engine core and the gameplay loop work. multiplayer and fluids are foundations, not finished.

## License

[MIT](LICENSE)

## Contact

if u have any questions [email me](mailto:hello@sheheryar.xyz) or open an issue :)

---

[home](https://sheheryar.xyz) · [all projects](https://sheheryar.xyz/projects) · [repository](https://github.com/hexa3/block_craftz)
