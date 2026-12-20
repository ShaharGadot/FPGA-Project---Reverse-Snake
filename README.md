# Ghost Hunter: a reverse snake game on an FPGA

A snake game in reverse, written in SystemVerilog for a Cyclone V FPGA: the snake starts long, and the goal is to shrink it to zero. Final project of the Electrical Engineering Lab 1a course at the Technion (Spring 2026), done in a team of two.

![Title screen](docs/images/title_screen.jpg)

![Gameplay: the snake shrinks as ghosts explode, then the portal opens](docs/images/gameplay.gif)

| Level 1 | Level 2 | Level 3 |
|---------|---------|---------|
| ![Level 1](docs/images/level1.jpg) | ![Level 2](docs/images/level2.jpg) | ![Level 3](docs/images/level3.jpg) |

## The game

The player moves the head of the snake with the keyboard. The body is a trail of up to 20 ghosts that follow the head's path. Stepping on a trap blows up the last ghost in the trail, and when no ghosts are left, a portal opens to the next level. There are three levels, plus items that add a ghost, slow down time, invert the keys, or blow up two ghosts at once.

## What we built

- A game-flow FSM: opening screen, three levels, victory and failure screens.
- A tile grid that holds every object on the screen: up to 20 moving ghosts, traps and items, with a multi-stage explosion animation.
- Random placement of traps and items using an LFSR, with a check that the chosen tile is free.
- PS/2 keyboard input and 640x480 VGA output, with sound effects and music.

![Block diagram](docs/images/block_diagram.png)

The game-flow FSM:

![Game FSM](docs/images/fsm.png)

## Hardware and tools

- Board: DE10-Standard, Cyclone V FPGA (5CSXFC6D6F31C6)
- Language: SystemVerilog, with Quartus block diagrams for the top level
- Tools: Quartus Prime, Timing Analyzer, SignalTap

## Design process

We tried three ways to move the ghosts before settling on the final one:

1. Continuous motion outside the grid. Each ghost was a free sprite with its own position. We dropped it because it needed more than 20 position pointers moving together, each with its own collision checks.
2. A grid 4 times finer (16x16 pixel tiles), where each ghost covered 2x2 tiles and only its top-left tile was stored. Motion was smoother, but ghosts overlapped when the snake turned, and every "is this tile free?" or collision check had to look at neighboring tiles. This version is still in the repo as `GridMatrixBitMap.sv`.
3. The final design: 32x32 pixel tiles and one ghost per tile, in an 8-bit style. Every check reads a single tile.

The objects grid in the final design:

![Objects grid](docs/images/objects_grid.png)

## Debug and timing

- We debugged on the hardware with SignalTap. One example: the LFSR started from 0 and got stuck there, so the "random" position never changed. In the capture below, `random_X_MSB` and `random_Y_MSB` stay at `00h`:

![SignalTap capture of the stuck LFSR](docs/images/signaltap_lfsr.png)

- A late bug in the explosions: a trap had to wait until the previous explosion ended, and by then a ghost could have moved onto its tile, so clearing the trap deleted the ghost. The fix was to check that the tile still holds a trap before clearing it, and to start an explosion only on a frame where the snake is not moving to a new tile.
- The design runs on a single 31.5 MHz pixel clock from a PLL (640x480 at about 72 Hz). Timing Analyzer reports Fmax of 46.2 MHz, so timing is met with margin.

## Repository layout

| Path | What it is |
|------|------------|
| `RTL/VGA/TOP_GAME.bdf` | Top-level block diagram |
| `RTL/VGA/game_controller.sv` | Game-flow FSM and collision signals |
| `RTL/VGA/GridMatrixBitMap_SIMPLE.sv` | The tile grid: ghosts, traps, items, explosions and drawing |
| `RTL/VGA/GridMatrixBitMap.sv` | The earlier 2x2-tile version (kept for reference) |
| `RTL/VGA/hero_move.sv` | Movement of the snake's head |
| `RTL/VGA/LFSR_random.sv` | LFSR for random placement |
| `RTL/VGA/additional_clks.sv` | Motion and one-second pulses |
| `RTL/VGA/GAME_TIME.bdf` | In-game timer |
| `RTL/KEYBOARDX/` | Keyboard decoding |
| `RTL/AUDIO/` | Sound unit |
| `RTL/*.mif` | Images and fonts for the ROMs |
| `constraints/` | Pin assignments and timing constraints |
| `Lab1Demo.qpf` | Quartus project file |
| `docs/final_report_hebrew.docx` | Final project report (Hebrew) |

## Credits

Shahar Gadot and Raz Carmeli designed and wrote the game together.

![Shahar and Raz at the lab bench](docs/images/team_lab.jpg)

The course staff provided the VGA controller, the PLL, the sound unit, the keyboard interface and a starter project that the game was built on. Some files still carry the lab's header for that reason.
