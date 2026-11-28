[English](README.md) | [Русский](README.ru.md)

# Yablochko (Apple)

***This project is no longer maintained. Bugs are possible.***

- **Type:** team project
- **My role:** snake programming (AI, movement, growth, interaction with obstacles)
- **Tech stack:** Unity 2022.3.9f1, C#, Git
- **Platform:** Windows
- **License:** MIT

## Description

The game was developed during a three-day game jam themed "Flipping Concepts". It is based on classic Snake, but here the player controls an apple and runs away from the snake. Bonuses appear on the map to help you survive longer.

Two modes are available:

- **classic:** use stones to defeat the snake;
- **endless:** survive as long as possible.

## Demo

<a href="https://www.youtube.com/watch?v=wQA2z5tW974">
  <img src="img/watch-demo.svg" width="220" alt="Watch demo">
</a>

## Screenshots

| ![Main menu](img/main-menu.png) | ![Skin selection](img/skin-select.png) |
|---|---|
| Main menu | Skin selection |
| ![Mode selection](img/mode-select.png) | ![Gameplay](img/gameplay.png) |
| Mode selection | Gameplay: classic mode |
| ![Game over screen](img/gameover.png) | ![Win screen](img/win.png) |
| Game over screen | Win screen |

## What I worked on

The snake moves across a tile grid and builds a path to the player on every step. The implementation is split into several small scripts:

- **Grid:** a generic 2D grid with configurable cell size and origin point.
- **Path nodes:** a grid cell with coordinates, path costs, a walkability flag and a link to the previous node for path reconstruction.
- **Pathfinding:** a custom A* implementation with no third-party libraries, running on a four-connected grid with a Manhattan heuristic. It returns only the next step toward the target, so the path is recalculated on every cell and the snake reacts to the player's movement.
- **Snake:** chases the player by building a path to the cell the player occupies. Each body segment follows the previous one along a chain of nodes, and cells occupied by the body are marked as blocked so that A* works correctly. There is also a fallback behavior: if no path is found, the snake doesn't stop and moves to any free neighboring cell instead. The snake gradually grows over time, which makes the game harder. When hit by a stone, it is stunned, and in classic mode it also loses a heart. The snake also destroys bonuses it collides with.

## Retrospective

1. The path is recalculated from scratch on every step, so larger maps would require optimization.
2. Some code is duplicated.
3. Components are tightly coupled and found via static calls, tags and object searches instead of events and explicit references.
4. Step completion is detected by rounding the current position, which is less reliable than comparing against a tolerance.

## Assets and credits

This is a non-commercial project. Rights to third-party materials belong to their authors.

- [Pixel fruits](https://www.magnific.com/ru/free-vector/collection-mixed-pixelated-fruits_2632369.htm) – rawpixel.com
- [Pixel food](https://www.magnific.com/free-vector/flat-design-pixel-art-food-illustration_38216041.htm) – Magnific
- [Vines](https://www.magnific.com/free-vector/ivy-climbing-plant-composition-with-star-shaped-leaves-rows-ripe-leaves-with-eco-blossom-vector-illustration_23582398.htm) – macrovector
- [Pixel rural landscape](https://www.magnific.com/ru/free-vector/pixel-art-rural-landscape-background_49685498.htm) – pikisuperstar
- [Pixel grass](https://www.magnific.com/fr/vecteurs-libre/herbe-texturee-sans-soudure-motif-herbe-naturelle_11930799.htm) – babysofja

If you are the author of any asset and would like to clarify the attribution or have the material removed from the build, please contact me via Issues in this repository.

## Running the game

Download the archive from the Releases section of this repository, unpack it and run the game's executable. A Windows PC is required.
