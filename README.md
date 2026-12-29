# PONG

**English** | [Italiano](README.it.md)

## About this repository

This repository is a fork of [flightcrank/pong](https://github.com/flightcrank/pong), a Pong game written in C with the SDL library by flightcrank (2012, ported to SDL 2 in 2019). The repository has no license file. Compared with the original, this fork (2023) adds a Visual Studio 2022 project and sound through SDL2_mixer, renames the source from `pong.c` to `main.c` and moves the bitmaps into `img`.

| File or folder | Content |
| --- | --- |
| `main.c` | The whole game, 907 lines. It opens a 640×480 window; the player moves the right paddle, the computer the left one, and the first to reach 10 points wins. Title screen, score and game over screen are drawn from the bitmaps. |
| `img` | `title.bmp`, `numbermap.bmp` (the digits of the score) and `gameover.bmp`. |
| `sound` | 5 `.wav` files: the music, played in a loop, and the sounds for the ball hit, the point and the game over. `711657__discofield__stone-crash.wav` is not loaded by the code. |
| `Pong.sln`, `Pong.vcxproj` | Visual Studio project (v143 toolset). The Debug x64 configuration looks for SDL2 2.28.5 and SDL2_mixer 2.6.3 under `C:\SDL` and links `SDL2.lib`, `SDL2main.lib` and `SDL2_mixer.lib`; the other configurations have no SDL settings. |

The `gcc pong.c ...` command in the original text below uses the file name from before the rename: the source is now `main.c` and it also needs SDL2_mixer.

**Change in this fork, 29 December 2026.** `main.c` now includes `<string.h>`, needed for `strcmp`. On the same day `Pong.sln` was built as it is (Debug x64) in a copy of the repository, with MSBuild from Visual Studio 2026 (v143 toolset, MSVC 14.44) and the official development packages of SDL2 2.28.5 and SDL2_mixer 2.6.3 installed under `C:\SDL`: `main.c` compiles without warnings and `Pong.exe` links without errors. The game was not started, and the other three configurations, which have no SDL settings, were not built.

---

This is a recreation of the classic pong video game. Implemented in the C
programming language, using SDL library to display graphics on the screen.

To compile you need to have SDL installed on your system and the header files
available to you operating systems PATH environment variable

	gcc pong.c `sdl2-config --cflags --libs` -o pong

### Update 2019

This has been ported from SDL version 1 to work with SDL version 2. Also added is the ability to run the
executable with the '-f' command line argument to run in fullscreen 
(will stretch the 640 * 480 image your systems native display resolution)

I will take any feature requests like updating the AI or movement animation if there is any demand. Or 
just clone the code and do it yourself. Enjoy!

### Update 2023

Added Visual studio 2022 project for pong in the C programming language with SDL2 2.28.5. 
Added SDL2_mixer-2.6.3 for sounds effects.

## Controls
* space bar to start a game
* arrow keys for movement
* ESC to exit game

## Images
![title screen](http://i.imgur.com/radat.png)

![game play](http://i.imgur.com/CZhqp.png)
