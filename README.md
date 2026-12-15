# Pathdrone

Pathdrone is an interactive wildfire-response simulation. Fires start and
spread across a randomly generated grid map, and a fleet of drones decides in
real time which fires to fight, when to refill, and how to get there. You can
switch between decision algorithms while it runs and compare how much land
each one saves.

## Features

- **Generated terrain.** Seeded noise builds grass, water and gravel, then
  places mountains, trees and bushes in natural-looking clusters. The same seed
  always gives the same map.
- **Spreading fire.** Fires start at random and spread to neighboring tiles.
  Each tile type has its own value, burn time and chance to catch fire, and
  burned tiles turn to ash.
- **Drone fleet.** Drones launch from a fire station, path around mountains
  and each other, carry water (refilled at any water tile) and foam (picked up
  at the station's depots).
- **Three decision algorithms** you can switch between live.
- **Map editor.** Paint terrain, fires and foam depots, or move drones, to set
  up your own scenarios.
- **Settings panel.** Change the terrain, drone tank size and fire rate
  without touching the code.

## Getting started

Requires Python 3.9 or newer.

```bash
pip install -r requirements.txt
python Map.py
```

A startup screen explains the map icons. Press `SPACE` to start.

To pick the starting algorithm:

```bash
python Map.py --algorithm nearest    # nearest, priority (default) or ratio
```

## How it works

### Map generation
`random_gen.py` produces smooth, seeded noise values from 0 to 1 for every
cell. `Map.py` turns those into terrain (low values become grass, middle
values water, high values gravel). `resources.py` uses the same noise with a
different seed per feature to place mountains (4% of land), trees (10%) and
bushes (8%), and places the fire station with its foam depots and drone pads.

### Fire
Every 3 seconds a new fire may start on a random burnable tile. Every second,
each burning tile has a chance to light each of its neighbors. Trees and
bushes raise that chance. A tile burns for a set time, then becomes ash and
can't burn again. Water, ash, mountains and the fire station never burn.

### Drones
Drones move one tile at a time using breadth-first search
(`pathfinding.py`), so they always take the shortest route and never cross
mountains.

- **Water** puts out one burning tile. Drones refill by flying over water.
- **Foam** puts out a tile plus up to two burning neighbors at once. Drones
  pick it up from the depots next to the fire station, which restock from the
  station's reserve.

### Algorithms
All of them live in `algorithms.py`.

| Algorithm | Strategy |
|---|---|
| **Nearest first** | Baseline. Always flies to the closest fire and refills at the closest water. |
| **Priority planner** | Groups touching fires into clusters and scores each by the value of the land it threatens plus how long it has been burning, divided by distance. Sticks with its fire until it's out, refills at the water tile that's best on the way, and fights the edges of a fire first. |
| **Greedy ratio** | Each step, picks the option that saves the most value per step spent, including whether a detour for foam is worth it. Drones share what they're going for so they don't chase the same fire. |

## Configuration

You can adapt the simulation to different scenarios:

| What | Where | Options |
|---|---|---|
| Terrain seed, scale and detail | Settings panel | Different maps, bigger or smaller lakes and fields, smoother or rougher terrain |
| Drone tank size | Settings panel | 1 to 10 fires per refill |
| Fire rate | Settings panel | 0 to 100% chance of a new fire every 3 seconds |
| Algorithm | Side panel or `--algorithm` | Nearest first, Priority planner, Greedy ratio |
| Custom scenarios | Map brushes | Paint grass, water, gravel, ash, fire, foam depots; erase; move drones |
| Map size | `MAP_SIZE` in `Map.py` | Small (20×40), Medium (30×60), Large (40×80) |
| Fire timing | `FIRE_SPAWN_TIME`, `FIRE_SPREAD_TIME` in `Map.py` | How often fires start and spread |
| Tile values, burn times, spread chances | `map_Classes.py` | What drones prioritize and how fire behaves on each tile |
| Feature amounts, station foam | `resources.py` | How much of the map is mountains, trees and bushes; foam reserve size |

## Controls

| Input | Action |
|---|---|
| `SPACE` | Pause / resume |
| `.` | Step one drone move while paused |
| `F1` / `F2` / `F3` or side-panel buttons | Switch algorithm |
| `1`–`8` or `B` | Pick a map brush |
| Left-click / drag | Paint with the brush |
| Right-click | Erase |
| `TAB` | Open settings (arrow keys to change) |
| `N` | New random seed |
| `G` | Rebuild the map (applies terrain and tank settings) |
| `ESC` | Close a panel, or quit |

## Project structure

| File | Purpose |
|---|---|
| `Map.py` | Entry point: builds the world, runs the game loop, draws the map and UI |
| `map_Classes.py` | Tiles, terrain and resource types, fire behavior, drones |
| `algorithms.py` | The drone decision algorithms |
| `pathfinding.py` | Breadth-first search and distance maps |
| `random_gen.py` | Seeded noise used for map generation |
| `resources.py` | Fire station, foam depots, drone pads, mountains, trees and bushes |
| `textures.py` | Procedurally drawn tile textures |
| `startup_screen.py` | Intro screen and icon guide |

## Adding an algorithm

Write a class with a `name` and a `next_path(drone, burning_tiles)` method
that returns `(path, mode)`, where `path` is a list of `(row, col)` starting
at the drone and `mode` is `"fire"`, `"refill"`, `"foam"` or `"home"`. Then
add it to `ALGORITHMS` at the bottom of `algorithms.py`. It gets its own
button automatically.

## AI Use
AI tools were used in certain parts of the development process. Suggestions
were reviewed and tested manually before being incorporated.
